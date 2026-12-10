# 김서현 · Seohyun Kim

**Backend Developer**

"이유 없는 코드는 없다" — 설계의 근거를 설명할 수 있는 코드와 명확한 문서화를 지향합니다.

<br/>

## Tech Stack

**Backend**&nbsp;
<img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white"/>
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white"/>
<img src="https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white"/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white"/>

**Infra**&nbsp;
<img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white"/>

<br/>

## Projects

### Humix — AI 허밍 작곡 서비스
**Main API Server Owner** · Spring Boot · MariaDB · AWS EC2 · Docker

사용자의 허밍을 AI로 완성곡화하는 서비스의 메인 API 서버를 맡아, 비즈니스 로직과 AI 워커 간 데이터 흐름을 설계했습니다.

- **AI 워커 분리**: 고부하 AI 모델 구동 환경을 메인 서버에서 분리해 비동기 Job Queue 기반 마이크로서비스로 구축
- **비동기 파이프라인**: S3 업로드 → Job 등록 → SSE 실시간 진행률 전송 → Webhook 콜백으로 상태 동기화
- **비용 최적화**: GPU 상시 구동 대신 RunPod Serverless 채택, ARM64(t4g.small) 인스턴스에 서비스를 컨테이너로 격리 운영해 **월 운영비 2만원 이하** 유지

[Repository →](https://github.com/Humix-Project/humix-backend)

### WagleWagle — 실시간 축제 혼잡도 모니터링
**PM · Backend** · 2026.04 – 2026.05 · Spring Boot · Redis · Uber H3 · NCP

총학생회와 협업해 실제 축제에서 운영한 실시간 혼잡도 서비스입니다. 축제 기간 누적 약 4,000명이 이용했고, 운영 중 서버 중단은 없었습니다.

- **Redis 집계 구조 개선**: 카운터 증감 대신 방문자별 위치 키에 TTL을 걸어 네트워크 단절에도 오차가 쌓이지 않게 하고, `KEYS`를 `SCAN`으로 바꿔 Redis 블로킹 위험 제거
- **H3 공간 집계**: 좌표를 육각형 그리드로 사전 집계해 프론트엔드 전송량 **약 52~76% 절감**
- **네트워크 분리 설계**: NCP VPC에서 DB/스토리지는 Private Subnet, API·Redis는 Public Subnet에 배치

[Repository →](https://github.com/wagle-project/wagle-server)

### API Wiki — API 선택 가이드 플랫폼
**Tech Lead & DevOps** · 2026.01 – 2026.02 · Spring Boot · MySQL · AWS EC2 · GitHub Actions

개발자들의 실사용 경험을 기반으로 API 선택을 돕는 커뮤니티 위키입니다. 테크 리더로서 설계부터 배포까지 조율했습니다.

- **배포 안정성 확보**: `nohup` 기반 쉘 스크립트를 Systemd로 전환해 비정상 종료 시 자동 복구
- **N+1 쿼리 개선**: PR 리뷰 중 리스트 순회 시 발생하는 N+1 쿼리를 발견, IN 절 배치 조회 방식을 코드와 함께 제안
- **조회수 버그 해결**: `@Transactional` 오버라이딩과 JPA Dirty Checking으로 상세 조회 시 조회수 미증가 문제 해결

[Repository →](https://github.com/umc-apiwiki/APIWIKI_BE_v1)

<br/>

<details>
<summary><b>Early Project — Customer Tracking System (Java Swing)</b></summary>
<br/>

프레임워크 없이 순수 Java로 구현하며 MVC 패턴과 Client-Server 구조의 필요성을 직접 도출한 프로젝트입니다.

- `MainControl`(Router), `View`, `Domain`으로 역할을 분리해 코드 복잡도 해결
- 데이터 중앙 관리를 위해 로컬 환경 내 가상 서버(`Server.java`) 구현

[Repository →](https://github.com/seohyun27/customer-tracking) · [Demo Video →](https://youtu.be/kMNQep4sots)

</details>

<br/>

## Writing

- [CS Deep Dive Reports](https://github.com/seohyun27/cs-deep-dive-archive) — 운영체제·컴퓨터구조 심화 보고서 (OS, Cache, Memory 등)
- [UMC Study Notes](https://github.com/seohyun27/umc-study-note) — 스터디 핵심 개념 정리 및 멘토링 자료

<br/>

## Contact

- Email: [canna7610@gmail.com](mailto:canna7610@gmail.com)
