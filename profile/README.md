<img width="100%" alt="FinSight 대표 이미지" src="https://github.com/user-attachments/assets/91e4b49b-8c51-46a8-bb9e-a6cc63818a48" />

# FinSight

**매장 영상과 매출 데이터로 소상공인의 운영 안정성을 보여주는 서비스**

FinSight는 매장 운영자가 올린 영상과 매출 CSV를 모아 방문객·매출 지표와 100점 만점의 운영 안정성 점수를 계산합니다. 매장 운영자는 대시보드에서 운영 상태를 확인하고, 금융기관은 점수와 근거가 담긴 리포트를 보조지표로 참고할 수 있습니다.

국민대학교 소프트웨어 아키텍처 수업의 팀 프로젝트로 개발했습니다.

[서비스 바로가기](https://kmu-finsight.vercel.app) · [서버 저장소](https://github.com/KMU-SYNC-FinSight/FinSight-server) · [클라이언트 저장소](https://github.com/KMU-SYNC-FinSight/FinSight-client)

> [!NOTE]
> 현재 영상 분석은 실제 AI 서버 대신 **고정된 목업 결과**를 사용합니다. 어떤 영상을 올려도 같은 방문객 지표가 나옵니다. FastAPI 분석 서버와 연동하는 클라이언트는 구현되어 있으며, 같은 인터페이스를 사용해 교체할 수 있습니다.

## 주요 기능

| 기능 | 설명 |
|---|---|
| 로그인 | 이메일 회원가입·로그인, 카카오 로그인 |
| 매장 관리 | 매장 등록과 조회, 본인 매장만 접근 가능 |
| 매출 업로드 | 일자별·시간대별 CSV 지원, 잘못된 행은 건너뛰고 건수 안내 |
| 영상 업로드 | 접수 즉시 응답하고 분석은 백그라운드에서 처리, 진행 상태 조회 |
| 대시보드 | 운영 점수, 방문객·매출 지표, 시간대별 매출과 방문객 비교 |
| 리포트 | 등급 요약과 항목별 근거 제공 |

## 시스템 구성

```mermaid
flowchart LR
    client["React PWA<br/>Vercel"]
    subgraph ec2["AWS EC2"]
        nginx["Nginx<br/>HTTPS"] --> api["Spring Boot API<br/>Docker"]
    end
    db[("PostgreSQL<br/>Supabase")]
    storage[("Amazon S3<br/>또는 서버 볼륨")]
    kakao["Kakao OAuth"]
    ai["FastAPI 분석 서버"]

    client -->|"REST API + JWT"| nginx
    api -->|"JDBC"| db
    api -->|"CSV·영상 원본"| storage
    api --> kakao
    api -.->|"현재는 목업으로 대체"| ai
```

클라이언트는 REST API로만 서버와 통신하고, DB에는 서버만 접근합니다. API 명세가 유지되는 한 한쪽의 내부 구현이 바뀌어도 다른 쪽에 미치는 영향이 작습니다.

## 아키텍처: 모듈러 모놀리스

### 왜 모듈러 모놀리스인가

MSA는 서비스별 배포 환경과 통신, 모니터링 인프라를 따로 갖춰야 해서 수업 프로젝트 규모에서는 이점보다 운영 부담이 더 크다고 판단했습니다. 그래서 하나의 애플리케이션으로 배포하되 내부를 여덟 개의 업무 모듈로 나누어, 서비스가 성장하면 필요한 모듈부터 분리할 수 있게 했습니다.

| 얻은 것 | 감수한 것 |
|---|---|
| 배포와 운영이 단순함 | 모듈별로 따로 배포하거나 확장할 수 없음 |
| 모듈 경계가 명확해 변경 범위를 파악하기 쉬움 | 한 모듈의 장애나 부하가 전체에 영향을 줄 수 있음 |
| 향후 MSA 전환의 출발점이 됨 | 전환하려면 모듈별 데이터 분리, 외부 메시지 브로커 등이 추가로 필요함 |

### 모듈 구조

화살표는 의존 방향입니다. 모든 모듈이 사용하는 공용 모듈 `global`은 생략했습니다.

```mermaid
flowchart TD
    dashboard["dashboard<br/>대시보드"]
    report["report<br/>리포트"]
    score["score<br/>운영 점수"]
    sales["sales<br/>매출"]
    visitor["visitor<br/>방문객 분석"]
    upload["upload<br/>업로드"]
    store["store<br/>매장"]
    user["user<br/>회원·인증"]

    dashboard --> score
    dashboard --> sales
    dashboard --> visitor
    dashboard --> store
    report --> score
    report --> store
    score --> sales
    score --> visitor
    sales --> upload
    sales --> store
    visitor --> upload
    upload --> store
```

- 다른 모듈은 **공개 API와 이벤트**로만 사용합니다. 각 모듈의 `internal` 패키지는 외부에서 참조할 수 없습니다.
- 모듈마다 `package-info.java`에 의존할 수 있는 모듈을 선언합니다.
- `ModularityTests`가 순환 의존, `internal` 참조, 선언하지 않은 의존을 검사합니다. 이 테스트는 PR마다 CI에서 실행됩니다.

## 핵심 설계 결정

### 1. 업로드 접수와 점수 계산을 분리했습니다

긴 영상 분석이 끝날 때까지 사용자를 기다리게 하지 않도록, 파일이 저장되면 바로 응답하고 이후 작업은 이벤트로 이어갑니다.

```mermaid
sequenceDiagram
    actor U as 사용자
    participant UP as upload
    participant V as visitor
    participant S as score

    U->>UP: 영상 업로드
    UP-->>U: 업로드 ID 응답
    UP->>V: VideoUploadedEvent
    Note over V: 영상 분석 후 방문 지표 저장
    V->>S: VisitorDataChangedEvent
    Note over S: 점수 다시 계산
    U->>UP: 처리 상태 조회
    U->>S: 대시보드에서 점수 계산 시각 확인
```

업로드가 끝나도 잠시 이전 점수가 보일 수 있습니다. 그래서 세 시점을 각각 다른 값으로 구분합니다.

| 시점 | 구분하는 값 |
|---|---|
| 파일 접수 | 업로드 ID |
| 영상 분석 | 처리 상태 (`UPLOADED` → `PROCESSING` → `COMPLETED` / `FAILED`) |
| 점수 갱신 | 점수 계산 시각 (`scoreCalculatedAt`) |

화면은 점수가 아니라 계산 시각이 바뀌었는지 확인하므로, 총점이 그대로여도 갱신을 알 수 있습니다.

### 2. 실패한 작업을 추적하고 복구합니다

- 모듈 간 이벤트의 발행 기록을 DB에 남깁니다. 미완료 이벤트는 5분마다 확인해, 발행된 지 15분에서 24시간 사이인 것만 다시 처리합니다.
- 이벤트가 다시 처리되어도 같은 영상의 분석이 두 번 시작되지 않도록, 상태가 `UPLOADED`일 때만 분석을 시작합니다.
- `PROCESSING` 상태로 30분, `UPLOADED` 상태로 60분이 지난 업로드는 실패로 정리합니다.

### 3. 느린 분석이 다른 기능을 막지 않게 했습니다

- 영상 분석은 전용 스레드 풀에서 DB 트랜잭션 밖에서 실행합니다.
- 분석 대기 영상은 서버 전체 20건, 매장당 2건으로 제한합니다.
- 업로드 요청은 사용자별로 한 번에 10건까지 허용하고, 이후 분당 5건씩 충전합니다.

## 운영 안정성 점수

| 항목 | 배점 | 계산 기준 |
|---|---:|---|
| 방문 수요 안정성 | 25 | 평균 재실 인원의 변동이 작을수록 높음 |
| 매출 추세 | 25 | 기간 앞 절반과 뒤 절반의 평균 매출 비교 |
| 매출 효율 | 20 | 방문객당 매출 (기준값 20,000원) |
| 영업 지속성 | 15 | 매출 기록이 있는 일수 (기준 14일) |
| 일별 변동성 | 15 | 일별 매출의 변동이 작을수록 높음 |

| 매우 안정 | 안정 | 주의 | 위험 |
|:---:|:---:|:---:|:---:|
| 85점 이상 | 70점 이상 | 55점 이상 | 55점 미만 |

영업 지속성을 제외한 항목은 계산할 데이터가 부족하면 배점의 60%를 부여합니다. 배점과 기준값은 프로토타입 단계에서 정한 값이며, 실제 금융 심사 기준이 아닌 보조지표입니다.

## 기술 스택

| 구분 | 기술 |
|---|---|
| 서버 | Java 17, Spring Boot 3.5, Spring Modulith 1.4, Spring Data JPA, Spring Security |
| 클라이언트 | React 19, TypeScript, Vite, TanStack Query, Zustand, Tailwind CSS v4, PWA |
| 데이터·저장소 | PostgreSQL 17, Amazon S3, Caffeine |
| 인증·제한 | JWT, Kakao OAuth, Bucket4j |
| 테스트 | JUnit 5, Testcontainers, Spring Modulith Test |
| 배포 | Docker, GitHub Actions, GHCR, AWS EC2, Nginx, Vercel |

서버는 `main`에 반영되면 테스트, 이미지 빌드, EC2 배포가 자동으로 이어집니다. 새 컨테이너가 제때 응답하지 않으면 이전 이미지로 되돌립니다.

## 로컬에서 실행하기

Java 17, Node.js, Docker가 필요합니다.

### 서버

```bash
git clone https://github.com/KMU-SYNC-FinSight/FinSight-server.git
cd FinSight-server
cp .env.example .env
docker compose up -d
```

`.env`에서 아래 값을 채웁니다. DB 값은 예시 그대로 사용하면 됩니다.

```dotenv
JWT_SECRET=32자_이상의_임의_문자열로_바꿔주세요
JWT_EXPIRATION=3600000
FILE_UPLOAD_DIR=./uploads
FILE_STORAGE_TYPE=local
```

카카오 로그인을 사용하려면 `KAKAO_CLIENT_ID`와 `KAKAO_CLIENT_SECRET`도 필요합니다. Spring Boot는 `.env`를 자동으로 읽지 않으므로 환경 변수로 불러온 뒤 실행합니다.

```bash
set -a; source .env; set +a
./gradlew bootRun
```

API 문서는 http://localhost:8080/swagger-ui.html 에서 확인할 수 있습니다. 전체 테스트는 Docker를 켠 상태에서 `./gradlew check`로 실행합니다.

### 클라이언트

```bash
git clone https://github.com/KMU-SYNC-FinSight/FinSight-client.git
cd FinSight-client
cp .env.example .env
npm install
npm run dev
```

http://localhost:5173 에서 접속합니다.

### 매출 CSV 형식

첫 줄의 헤더로 형식을 구분합니다.

```csv
date,salesAmount,transactionCount
2026-12-01,480000,40
```

```csv
date,hour,salesAmount,transactionCount
2026-12-01,12,480000,40
```

## 알려진 한계와 향후 계획

- **관측 범위 표시:** 대시보드의 시간대별 방문객당 매출은 매출과 방문 기록이 모두 있는 시간대만 계산하지만, 점수의 매출 효율은 전체 매출과 전체 방문객 수를 사용합니다. 두 값이 다를 수 있어 관측 기간과 결측 정보를 화면에 표시할 계획입니다.
- **영상 분석 연동:** 목업을 YOLO 기반 분석 서버로 교체하고, 방문 데이터 수동 입력을 추가할 계획입니다.
- **서버 확장:** 현재 재처리 작업과 업로드 제한은 서버 한 대를 전제로 합니다. 서버를 늘리려면 주기 작업의 중복 실행을 막고 제한 정보를 공유해야 합니다.

## 팀

| 이름 | GitHub | 주요 작업 |
|---|---|---|
| 이서준 | [@xeoxxn](https://github.com/xeoxxn) | 모듈러 모놀리스 구조 전환, 카카오 로그인, 업로드 제한, 클라이언트 화면, CI·자동 배포 |
| 이준혁 | [@jjunh33](https://github.com/jjunh33) | 시간대별 지표, 이벤트 재처리, 중복 분석 방지, 목업 분석 데이터, 모듈 통합 테스트 |

<details>
<summary><b>프로젝트 소개 이미지 전체 보기</b></summary>

<img width="100%" alt="FinSight 소개 이미지" src="https://github.com/user-attachments/assets/8b32ead2-dc9e-4008-a6b2-445602fb00c9" />
<img width="100%" alt="FinSight 소개 이미지" src="https://github.com/user-attachments/assets/0354e4dc-f73b-4433-98df-d4ae0853bf41" />
<img width="100%" alt="FinSight 소개 이미지" src="https://github.com/user-attachments/assets/45565afa-f1f8-42e7-a342-d0133e30ea6b" />
<img width="100%" alt="FinSight 소개 이미지" src="https://github.com/user-attachments/assets/a6e3dd4e-5414-43e3-9b2e-7a2f14bc07f1" />
<img width="100%" alt="FinSight 소개 이미지" src="https://github.com/user-attachments/assets/b150c782-3cc0-4993-b28c-79f728a2398a" />
<img width="100%" alt="FinSight 소개 이미지" src="https://github.com/user-attachments/assets/87f353a2-9bd7-4e34-96c1-09463d8dc9b4" />
<img width="100%" alt="FinSight 소개 이미지" src="https://github.com/user-attachments/assets/5be93637-a0ea-4405-95b8-1e214262aa36" />
<img width="100%" alt="FinSight 소개 이미지" src="https://github.com/user-attachments/assets/a15786f3-f310-4edc-8bc0-d0300580ac8d" />
<img width="100%" alt="FinSight 소개 이미지" src="https://github.com/user-attachments/assets/8d989e59-3a2b-485b-8b82-d9b8b1579611" />
<img width="100%" alt="FinSight 소개 이미지" src="https://github.com/user-attachments/assets/dd0ae44f-db92-47e0-afd4-ef59f3044b26" />
<img width="100%" alt="FinSight 소개 이미지" src="https://github.com/user-attachments/assets/73353813-c78c-4045-94d0-7c95f15a7c8e" />
<img width="100%" alt="FinSight 소개 이미지" src="https://github.com/user-attachments/assets/da6e49a2-d148-4903-a570-e0c18bb4e880" />
<img width="100%" alt="FinSight 소개 이미지" src="https://github.com/user-attachments/assets/de4a9ed6-5234-4229-81aa-8fbec5525ecb" />
<img width="100%" alt="FinSight 소개 이미지" src="https://github.com/user-attachments/assets/6f4397c2-cadf-4c89-be94-1c05aeca697c" />
<img width="100%" alt="FinSight 소개 이미지" src="https://github.com/user-attachments/assets/1f913c71-91c3-4baf-9caf-8442b922fc01" />
<img width="100%" alt="FinSight 소개 이미지" src="https://github.com/user-attachments/assets/2db1ea0d-76e7-42a8-9b8f-9af83741413b" />
<img width="100%" alt="FinSight 소개 이미지" src="https://github.com/user-attachments/assets/491f4360-b54b-426c-b219-5f2357267b89" />
<img width="100%" alt="FinSight 소개 이미지" src="https://github.com/user-attachments/assets/487ef88f-3825-4529-9df9-5f55e381b523" />
<img width="100%" alt="FinSight 소개 이미지" src="https://github.com/user-attachments/assets/c8d89220-ddb0-465d-866f-dfc61f7c1379" />

</details>
