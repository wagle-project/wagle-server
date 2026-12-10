# WagleWagle Server

야외 축제장의 실시간 혼잡도를 육각형 지도로 보여주는 위치 기반 서비스 '와글와글'의 백엔드 서버입니다.
영남대학교 총학생회와 협업해 실제 축제에서 운영했습니다.

| 항목 | 내용 |
|---|---|
| 기간 | 2026.04 ~ 2026.05 |
| 운영 | 영남대학교 축제 기간 실서비스 (총학생회 협업) |
| 결과 | 축제 기간 누적 이용자 약 4,000명, 운영 중 서버 중단 없음, 학생회 재운영 요청 |
| 시연 영상 | [YouTube에서 보기](https://youtu.be/j6J_T8HSyFU) |

<br/>

## Team

| 이름 | 역할 |
|---|---|
| 김서현 | PM · 백엔드 설계·구현, NCP 인프라 설계, DB·Redis 구축·운영, 학생회 요구사항 협의 |
| (팀원) | CI/CD 파이프라인, 모니터링(Prometheus · Grafana) |
| (팀원) | 프론트엔드(React), 정적 이미지 서빙(Vercel) |

<br/>

## Tech Stack

| 구분 | 기술 |
|---|---|
| Backend | Java 21, Spring Boot 3.4.2, Spring Data JPA |
| Database | MySQL 8.0 |
| Cache | Redis (TTL · SCAN 기반 실시간 위치 저장) |
| Spatial Index | Uber H3 (서버) · h3-js (클라이언트) |
| Infra | NCP (VPC, Public/Private Subnet), Docker, Nginx |
| CI/CD · Monitoring | GitHub Actions, Docker Hub, Prometheus, Grafana |

<br/>

## Architecture

![인프라 아키텍처 다이어그램](./docs/infra/infra-architecture.png)

- **네트워크 분리**: MySQL은 Private Subnet에 두어 외부 접근을 차단하고, Nginx · Spring Boot · Redis는 Public Subnet에 Docker로 배치했습니다. NAT Gateway 같은 추가 비용 없이 핵심 자산인 DB를 보호하는 구조입니다.
- **개인정보 최소 수집**: 사용자에게는 UUID만 발급하고, DB에는 UUID와 위치 정보 이용 동의 여부만 저장합니다. 위치는 Redis에만 TTL을 걸어 저장해 앱을 끄면 자동으로 사라집니다.

<br/>

## Key Technical Decisions

### 1. Redis 집계 구조: 정합성 오차와 블로킹 위험 제거
- **문제**: 처음에는 방문자가 구역을 옮길 때마다 이전 구역 카운터를 줄이고 새 구역을 늘렸습니다. 야외 축제라 네트워크가 자주 끊기는데, 감소 호출이 한 번만 누락돼도 오차가 영구히 쌓이는 구조였습니다.
- **해결**: 카운터를 없애고 방문자별 위치 키에 TTL을 걸어 저장만 하도록 바꿨습니다. 앱을 끈 방문자는 TTL 만료와 함께 집계에서 자동으로 빠집니다.
- **후속 대응**: 학생회 요청으로 TTL을 30초에서 2분으로 늘리면서 상주 키가 약 4배가 되자, 기존 `KEYS` 전수 조회가 싱글 스레드인 Redis를 블로킹할 위험이 생겼습니다. `SCAN`(1회 1,000개)으로 나눠 조회하도록 바꿨습니다.

### 2. H3 공간 인덱싱과 해상도 트레이드오프
- **문제**: 방문자 좌표를 그대로 보내면 응답이 사용자 수만큼 커지고, 클라이언트도 점을 하나하나 그려야 했습니다.
- **해결**: 서버에서 좌표를 H3 육각형 셀로 변환·집계해 셀 인덱스, 인원, 혼잡도 단계만 전송하고, 셀을 지도 다각형으로 병합하는 연산은 클라이언트(h3-js)에 맡겼습니다.
- **결과**: 실제 응답 형식으로 시뮬레이션한 결과, 4,000명 기준 응답 크기를 약 `387KB`에서 `93~187KB`로 <b>약 52~76% 줄였습니다.</b>
- **해상도 선택**: 해상도 14는 휴대폰 화면에서 칸이 너무 작았고, 해상도 11은 응답이 약 6KB까지 줄지만 부스 단위 구분이 불가능했습니다. 셀 하나가 약 44㎡인 해상도 13을 채택했습니다.

### 3. 동시접속 2,000명 기준 대비
- 출시 직전 학생회가 축제 기간 서버 안정성을 요청해, 예상 동시 접속자 2,000명을 설계 기준으로 정했습니다.
- 서버를 한 단계 증설하고, 셀 병합 연산을 클라이언트로 넘기고, 위치 갱신 주기를 10초에서 30초로 늘려 요청 수를 줄였습니다.

### 4. 운영 데이터 기반 혼잡도 기준 재설계
- 실제 축제에서는 대부분의 사용자가 정보를 확인한 뒤 바로 앱을 꺼서, 초기 기준(셀당 6 / 16 / 31명 이상)으로는 지도에 혼잡도가 거의 드러나지 않았습니다.
- 앱을 켠 사용자를 전체 방문자의 표본으로 보고, 상대적인 밀집 차이가 보이도록 셀당 1 / 2 / 3명 이상의 3단계로 기준을 조정했습니다.

<br/>

## Project Structure

도메인형 디렉토리 구조를 사용합니다.

```text
com.waglewagle.server
├── global          # 전역 설정 (Config, Error, Util)
├── domain
│   ├── festival    # 축제 정보
│   ├── member      # 사용자 인증
│   ├── map         # 지도 오버레이, 타임테이블
│   └── location    # 실시간 위치 저장 및 H3 집계 (Core)
└── WagleServerApplication.java
```

<br/>

## Getting Started (Local)

```bash
git clone https://github.com/wagle-project/wagle-server.git
cd wagle-server
# application.yml에 MySQL, Redis 접속 정보 설정 후 실행
./gradlew bootRun
```

<br/>

## Documentation

- [기술 컨벤션](./docs/convention.md)
- [ERD](./docs/erd.md)
