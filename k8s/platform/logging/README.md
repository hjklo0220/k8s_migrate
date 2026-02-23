# Logging Stack (ELK)

Elasticsearch + Kibana + Fluent Bit 기반 중앙 로그 관리 시스템.

## 구성 요소

| 컴포넌트 | 역할 | K8s 리소스 | 상태 |
|-----------|------|------------|------|
| Elasticsearch | 로그 저장/검색 | StatefulSet | 완료 |
| Kibana | 로그 시각화 | Deployment | 예정 |
| Fluent Bit | 로그 수집 | DaemonSet | 예정 |

## 디렉토리 구조

```
logging/
├── base/                          # 환경 공통 매니페스트
│   ├── kustomization.yaml
│   ├── namespace.yaml
│   └── elasticsearch/
│       ├── statefulset.yaml       # StatefulSet (이미지, 볼륨, 프로브)
│       ├── service.yaml           # ClusterIP (클러스터 내부 접근)
│       └── service-headless.yaml  # Headless (StatefulSet Pod 디스커버리)
└── overlays/
    ├── local/                     # kind 로컬 개발
    ├── dev/                       # AWS EKS dev
    └── production/                # AWS EKS production
```

## 환경별 배포

```bash
# 로컬 (kind)
kubectl apply -k overlays/local

# dev (AWS EKS)
kubectl apply -k overlays/dev

# production (AWS EKS)
kubectl apply -k overlays/production
```

## Elasticsearch 상세

### 버전
- Elasticsearch 8.15.3

### base vs local overlay 차이

| 설정 | base | local overlay |
|------|------|---------------|
| discovery.type | 미설정 (멀티노드) | single-node |
| xpack.security | 미설정 (기본 활성화) | false |
| disk.threshold | 미설정 (기본 활성화) | false |
| PVC 크기 | 10Gi | 5Gi |
| Service 타입 | ClusterIP | NodePort (30920) |

### 로컬 접근

```bash
# Elasticsearch API
curl http://localhost:9200

# 클러스터 상태 확인
curl 'http://localhost:9200/_cluster/health?pretty'
```

### 트러블슈팅 기록

#### 문제: 인덱스 생성 후 문서 삽입 시 `unavailable_shards_exception`

**증상**: `primary shard is not active` 에러, 클러스터 상태 red

**원인**:
1. **디스크 watermark** — kind는 호스트(Mac)의 디스크를 공유한다. 호스트 디스크 사용률이 91%로 Elasticsearch 기본 임계값(low: 85%, high: 90%, flood_stage: 95%)을 초과하여 샤드 할당을 거부했다.
2. **replica 할당 불가** — 기본 `number_of_replicas: 1`인데 single-node 환경이라 replica를 배치할 노드가 없어 클러스터 상태가 yellow로 전환된다.

**해결**:
- local overlay에 `cluster.routing.allocation.disk.threshold_enabled: false` 환경변수 추가
- 인덱스 생성 시 `number_of_replicas: 0` 지정 (single-node에서는 replica 의미 없음)

**교훈**:
- kind 환경에서는 디스크 watermark를 반드시 비활성화해야 한다
- 이 설정은 로컬 전용이며, dev/production에서는 watermark를 유지해야 한다
- base 매니페스트에는 환경 특수 설정(security 비활성화 등)을 넣지 않는다 — overlay에서 관리

#### 문제: 검색 시 방금 넣은 문서가 조회되지 않음

**원인**: Elasticsearch의 refresh 간격은 기본 1초. 문서 삽입 직후에는 검색 인덱스에 반영되지 않는다.

**해결**: 정상 동작. 즉시 조회가 필요하면 `POST /{index}/_refresh`를 호출하거나 `?refresh=true` 파라미터를 사용한다.
