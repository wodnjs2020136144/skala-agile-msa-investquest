# InvestQuest

증권사를 처음 쓰는 사람이 가상 투자금을 나눠 보고 투자 성향을 확인하는 서비스입니다. 설문을 대신하지 않고, 행동으로 설문을 보완합니다.

SKALA Agile · MSA 팀 프로젝트 · 6인 팀 · 2026.08 (2일, 스프린트 2회)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/architecture-dark.png">
  <img src="docs/architecture.png" alt="Vue 화면이 API Gateway를 거쳐 회원, 종목, 모의 투자, 리워드, 성향 분석 서비스로 가고, 투자 완료와 리워드를 Kafka로 전달하는 구조">
</picture>

## 방향을 바꾼 이유

처음에는 행동 데이터가 설문을 대신한다고 보았습니다. 연구 원문을 확인하니 설문이 행동 측정보다 일관된 결과를 냈습니다. 그래서 팀은 방향을 '설문 대체'에서 '설문 보완'으로 바꿨습니다.

## 실행

화면은 목 데이터로 백엔드 없이 실행됩니다.

```bash
cd vue-frontend
npm ci
npm run dev      # http://localhost:3000
```

전체 서비스를 띄우려면 과정에서 받은 인증 서버와 API Gateway 이미지가 필요합니다. 두 이미지는 저장소에 없습니다. 방법은 [개발 안내](docs/개발-안내.md)에 있습니다.

## 시험

```bash
cd recommend-service
pip install -r requirements.txt pytest
python -m pytest     # 성향 분석 6개
```

## 한계

- 검증하기로 한 지표 다섯 가지는 재지 못했습니다.
- 종목 이름은 실제지만 가격과 결과는 가상입니다. 공식 투자자 성향 진단이 아닙니다.

과정에서 제공한 예제 코드에서 출발했습니다. 원본 고지는 [`NOTICE.md`](NOTICE.md)에 있습니다.
