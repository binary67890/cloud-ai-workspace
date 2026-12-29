# cloud-ai-workspace

AWS에서 가상 서버를 구축하고 Nginx로 웹 페이지를 제공한 뒤, 서버에서 Python으로 AI API를 호출하는 실습이다. 1단계에서는 계획과 기록 양식을 준비한다.

## 기술 환경

| 항목 | 기준 |
| --- | --- |
| 리전 | AWS 서울(ap-northeast-2) |
| 서버 | EC2 t3.micro, Ubuntu 24.04 LTS |
| 저장소 | EBS 8 GiB gp3 |
| 웹 서버 | Nginx |
| API 클라이언트 | Python 표준 라이브러리 |
| AI API | 네이토(NAITO) 우선 검토, 이용 조건이 맞지 않으면 Gemini 사용 |

## 문서 구조

- [협업 지침](AGENTS.md)에서 작업 범위와 보안·비용 원칙을 확인한다.
- [미션 계획](docs/mission-plan.md)에 따라 단계별 완료 기준을 확인한다.
- [실습 기록](docs/run-log.md)에 실제 수행 내용과 결과를 남긴다.
- [자원 정리표](docs/cleanup-checklist.md)에 생성부터 정리 후 조회까지 기록한다.
- [문제 해결 기록](docs/troubleshooting.md)에 오류와 해결 과정을 남긴다.
