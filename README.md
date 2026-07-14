# 코드 길라잡이 (codemap)

> 낯선 Spring Boot(MSA) 레포를 넣으면, **그래프 위에서 코드를 탐색하고 + 수준·관심사에 맞게 학습 방향을 잡아주는** 도구.
> 목적어가 "코드"가 아니라 **"학습자"**.

기존 도구(DeepWiki 등)는 코드를 이해시켜준다. 코드 길라잡이는 **학습자를 데리고 간다** — 무엇을, 어느 깊이로, 어떤 순서로 볼지 사람 기준으로 안내한다.

## 관통 원칙

**판정·감지·정렬은 정적 분석(규칙)으로, 설명·서술은 LLM으로.**
LLM은 필수가 아니라 선택 레이어다. 핵심 가치는 정적 분석만으로 나온다.

## 공통 코어

> "시작점 → 그래프를 따라 관련 노드를 정렬해서 훑는다."

흐름 추적도, 키워드 방향 제시도 결국 이 하나의 엔진이다. 시작점만 다르게 준다.

- 흐름 추적 → 시작점 = 엔드포인트 / 클릭한 노드
- 키워드 방향 → 시작점 = 키워드 감지 지점의 최상위 호출자

## 스택

| 레이어 | 기술 |
| --- | --- |
| 분석 | Java + JavaParser (Symbol Solver) |
| 그래프 | JSON / 인메모리 (규모 시 Neo4j) |
| 캐시 | Redis |
| API | Spring Boot |
| 프론트 | React + React Flow / Cytoscape.js |

## 구조

```
codemap/
├─ backend/          # Spring Boot + JavaParser 정적 분석 API
│  └─ src/main/java/com/codemap/
└─ (frontend/)       # React (추후 추가)
```

## 개발 (backend)

```bash
cd backend
./gradlew bootRun        # http://localhost:8080
curl http://localhost:8080/health
```

## 라이선스

[MIT](./LICENSE)
