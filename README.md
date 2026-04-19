# OpenSearch 연동 모니터링 환경 구축건

다양한 기술 스택(Spring Boot, Node.js, Python)으로 구성된 배치잡·REST API 앱에  
**커스텀 OpenSearch Appender**를 직접 구현하여 통합 로그 모니터링 환경을 구축한 데모 프로젝트입니다.

> **제약 조건** : 내부망 VM 운영 환경 — 추가 패키지 설치 및 커스텀 서버 설정 불가  
> → 각 런타임의 **표준 라이브러리만** 사용하여 Appender를 직접 구현

---

## 목차

0. [시작 전 — 설정 파일 준비](#0-시작-전--설정-파일-준비)
1. [앱 목록 및 빌드·실행 방법](#1-앱-목록-및-빌드실행-방법)
2. [커스텀 OpenSearch Appender 구성](#2-커스텀-opensearch-appender-구성)
3. [OpenSearch 연동 로깅 항목](#3-opensearch-연동-로깅-항목)
4. [Docker로 OpenSearch + Dashboards 실행](#4-docker로-opensearch--dashboards-실행)
5. [Index 생성 및 앱 로그 모니터링 (curl)](#5-index-생성-및-앱-로그-모니터링-curl)
6. [Dashboards > Discover 활용](#6-dashboards--discover-활용)
7. [Dashboards > Visualize 활용](#7-dashboards--visualize-활용)

---

## 0. 시작 전 — 설정 파일 준비

> **보안 주의** : `application.properties` 와 `.env` 파일은 `.gitignore` 에 등록되어 있습니다.  
> 각 프로젝트의 예시 파일을 복사한 후 필요시 값을 수정하여 사용하세요.

### Spring Boot 프로젝트

```bash
# 각 Spring Boot 프로젝트 디렉터리에서 실행 (예: simple-rest-spring-maven)
cp src/main/resources/application-example.properties src/main/resources/application.properties
```

예시 파일(`application-example.properties`)에는 로컬 테스트에 필요한 모든 설정이 포함되어 있어  
복사 후 바로 실행 가능합니다.

### Node.js / Python / React 프로젝트

```bash
# 각 프로젝트 디렉터리에서 실행 (예: simple-rest-node-express)
cp .env-example .env
```

예시 파일(`.env-example`)에는 로컬 테스트에 필요한 모든 설정이 포함되어 있어  
복사 후 바로 실행 가능합니다.

---

## 1. 앱 목록 및 빌드·실행 방법

### 1-1. 프런트 앱

| 디렉터리 | 기술 스택 | 포트 | 설명 |
|---|---|---|---|
| `simple-page-react-nextjs` | React / Next.js 14 | 3000 | Swagger-UI 유사 CRUD 데모 프런트 |

```bash
cd simple-page-react-nextjs
npm install
npm run dev          # 개발 서버
# npm run build && npm start  # 프로덕션
```

접속 : http://localhost:3000

---

### 1-2. 배치잡 앱

| 디렉터리 | 기술 스택 | 포트 | 빌드 도구 |
|---|---|---|---|
| `simple-jobs-spring-maven`  | Spring Boot 3.5 | - | Maven |
| `simple-jobs-spring-gradle` | Spring Boot 3.5 | - | Gradle |
| `simple-jobs-node-express`  | Node.js / Express | - | npm |
| `simple-jobs-node-fastify`  | Node.js / Fastify | - | npm |
| `simple-jobs-node-nestjs`   | Node.js / NestJS  | - | npm |
| `simple-jobs-python-flask`  | Python / Flask + APScheduler | - | pip |
| `simple-jobs-python-fastapi`| Python / FastAPI + APScheduler | - | pip |

#### Spring Boot (Maven / Gradle)

```bash
# Maven
cd simple-jobs-spring-maven
./mvnw spring-boot:run

# Gradle
cd simple-jobs-spring-gradle
./gradlew bootRun
```

#### Node.js

```bash
# Express
cd simple-jobs-node-express
npm install && npm start

# Fastify
cd simple-jobs-node-fastify
npm install && npm start

# NestJS
cd simple-jobs-node-nestjs
npm install && npm run start:dev
```

> **Node.js v24 주의** : `better-sqlite3` 는 `^12.9.0` 이상 필요 (C++20 요구사항)  
> 오류 발생 시 → `rm -rf node_modules package-lock.json && npm install`

#### Python

```bash
# Flask + APScheduler
cd simple-jobs-python-flask
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
python main.py

# FastAPI + APScheduler
cd simple-jobs-python-fastapi
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python main.py
```

---

### 1-3. REST API 앱

| 디렉터리 | 기술 스택 | 포트 | DB |
|---|---|---|---|
| `simple-rest-spring-maven`  | Spring Boot 3.5 + MyBatis | 9201 | H2 In-Memory |
| `simple-rest-spring-gradle` | Spring Boot 3.5 + MyBatis | 9202 | H2 In-Memory |
| `simple-rest-node-nestjs`   | NestJS + better-sqlite3   | 3201 | SQLite In-Memory |
| `simple-rest-node-express`  | Express + better-sqlite3  | 3202 | SQLite In-Memory |
| `simple-rest-node-fastify`  | Fastify + better-sqlite3  | 3203 | SQLite In-Memory |
| `simple-rest-python-flask`  | Flask + waitress          | 5201 | SQLite In-Memory |
| `simple-rest-python-fastapi`| FastAPI + uvicorn         | 5202 | SQLite In-Memory |

#### Spring Boot (Maven / Gradle)

```bash
# Maven (포트 9201)
cd simple-rest-spring-maven
./mvnw spring-boot:run

# Gradle (포트 9202)
cd simple-rest-spring-gradle
./gradlew bootRun
```

#### Node.js

```bash
# NestJS (포트 3201)
cd simple-rest-node-nestjs
npm install && npm run start:dev

# Express (포트 3202)
cd simple-rest-node-express
npm install && npm start

# Fastify (포트 3203)
cd simple-rest-node-fastify
npm install && npm start
```

#### Python

```bash
# Flask / waitress (포트 5201)
cd simple-rest-python-flask
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python main.py

# FastAPI / uvicorn (포트 5202)
cd simple-rest-python-fastapi
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python main.py
```

---

## 2. 커스텀 OpenSearch Appender 구성

> 공통 설계 원칙 : **추가 의존성 없음** — 각 런타임 내장 라이브러리만 사용  
> `OpenSearchJobAppender` (배치잡용) / `OpenSearchWebAppender` (REST API용) 두 종류로 분리

### 2-1. 구성 파일 위치

| 앱 유형 | 기술 스택 | Appender 파일 |
|---|---|---|
| 배치잡 | Spring Boot | `src/main/java/.../config/OpenSearchJobAppender.java` |
| REST API | Spring Boot | `src/main/java/.../config/OpenSearchWebAppender.java` |
| 배치잡 | Node.js | `src/opensearch-job-appender.js` (또는 `.ts`) |
| REST API | Node.js | `src/opensearch-web-appender.js` (또는 `.ts`) |
| 배치잡 | Python | `opensearch_job_appender.py` |
| REST API | Python | `opensearch_web_appender.py` |

### 2-2. JobAppender vs WebAppender 차이

| 구분 | OpenSearchJobAppender | OpenSearchWebAppender |
|---|---|---|
| 대상 | 배치잡·스케줄러 | HTTP REST API 서비스 |
| HTTP 추적 | 없음 | `trace_id`, `http_method`, `http_path`, `client_ip`, `http_status`, `duration_ms` |
| 필터/미들웨어 | `MdcJobFilter` (스케줄러 스레드 MDC 자동설정) | `MdcWebFilter` (OncePerRequestFilter) |
| 접근 로그 | 없음 | 요청 완료 시 INFO 로그 자동 발행 |

### 2-3. Spring Boot — 설정 방법

**① `OpenSearchJobAppender.java` / `OpenSearchWebAppender.java` 복사**

```
src/main/java/{base-package}/config/ 에 복사 후 패키지 선언만 수정
```

**② `logback-spring.xml` — OPENSEARCH Appender 등록**

```xml
<springProperty scope="context" name="OPENSEARCH_SCHEME" source="opensearch.scheme" defaultValue="https"/>
<springProperty scope="context" name="OPENSEARCH_HOST"   source="opensearch.host"   defaultValue="localhost"/>
<springProperty scope="context" name="OPENSEARCH_PORT"   source="opensearch.port"   defaultValue="9200"/>
<springProperty scope="context" name="OPENSEARCH_USER"   source="opensearch.username" defaultValue=""/>
<springProperty scope="context" name="OPENSEARCH_PASS"   source="opensearch.password" defaultValue=""/>
<springProperty scope="context" name="OPENSEARCH_NAME"   source="spring.application.name" defaultValue="app"/>
<springProperty scope="context" name="OPENSEARCH_ENV"    source="opensearch.env"    defaultValue="local"/>

<!-- 배치잡용 -->
<appender name="OPENSEARCH" class="{package}.config.OpenSearchJobAppender">
    <url>${OPENSEARCH_SCHEME}://${OPENSEARCH_HOST}:${OPENSEARCH_PORT}/_bulk</url>
    <index>logs-${OPENSEARCH_NAME}-%date{yyyy.MM.dd}</index>
    <username>${OPENSEARCH_USER}</username>
    <password>${OPENSEARCH_PASS}</password>
    <app>${OPENSEARCH_NAME}</app>
    <env>${OPENSEARCH_ENV}</env>
</appender>

<!-- REST API용 (위와 동일, class만 OpenSearchWebAppender로 변경) -->

<root level="INFO">
    <appender-ref ref="CONSOLE"/>
    <appender-ref ref="FILE"/>
    <appender-ref ref="OPENSEARCH"/>
</root>
```

**③ `application.properties`**

```properties
spring.application.name=simple-rest-spring-maven
opensearch.env=local
opensearch.scheme=https
opensearch.host=localhost
opensearch.port=9200
opensearch.username=admin
opensearch.password=Demo3543##
opensearch.batch.max-bytes=1000000
opensearch.batch.flush-interval-seconds=1
opensearch.batch.queue-size=8192
```

**④ SSL TrustAll (내부망 자가 서명 인증서 대응)**

```java
// OpenSearchJobAppender.start() 내부 — 별도 keystore 설정 없이 모든 인증서 허용
SSLContext sc = SSLContext.getInstance("TLS");
sc.init(null, new TrustManager[]{ new X509TrustManager() {
    public X509Certificate[] getAcceptedIssuers() { return new X509Certificate[0]; }
    public void checkClientTrusted(X509Certificate[] c, String a) {}
    public void checkServerTrusted(X509Certificate[] c, String a) {}
}}, null);
```

**⑤ MdcJobFilter (배치잡) — 스케줄러 스레드 MDC 자동 설정**

```java
// OpenSearchJobAppender.java 내부 static inner class
@Configuration
public static class MdcJobFilter {
    @Bean
    public TaskScheduler taskScheduler() {
        ThreadPoolTaskScheduler scheduler = new ThreadPoolTaskScheduler();
        scheduler.setTaskDecorator(runnable -> () -> {
            try {
                MDC.put("app",         appName);
                MDC.put("env",         env);
                MDC.put("instance_id", resolveInstanceId());
                runnable.run();
            } finally {
                MDC.clear();
            }
        });
        return scheduler;
    }
}
```

**⑥ MdcWebFilter (REST API) — HTTP 요청 추적**

```java
// OpenSearchWebAppender.java 내부 static inner class
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public static class MdcWebFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(...) {
        String traceId = request.getHeader("X-Request-ID");
        if (traceId == null) traceId = UUID.randomUUID().toString();
        MDC.put("trace_id",    traceId);
        MDC.put("http_method", request.getMethod());
        MDC.put("http_path",   request.getRequestURI());
        MDC.put("client_ip",   resolveClientIp(request));
        long start = System.currentTimeMillis();
        try {
            chain.doFilter(request, response);
        } finally {
            MDC.put("http_status", String.valueOf(response.getStatus()));
            MDC.put("duration_ms", String.valueOf(System.currentTimeMillis() - start));
            ACCESS_LOG.info("{} {} → {}", ...);
            MDC.clear();
        }
    }
}
```

**⑦ 안정성 개선 (OpenSearch 3.6 대응 포함)**

> 아래 세 가지 수정이 `send()` / `toBulkLine()` 에 반영되어 있습니다.

**Fix 1 — 응답 바디 소비 (커넥션 풀 소진 해결)**

`HttpURLConnection`은 응답 바디를 끝까지 읽어야 커넥션이 풀에 반환됩니다.
성공 응답(2xx)도 `getInputStream().readAllBytes()` 로 소비합니다.

```java
int status = conn.getResponseCode();
try (InputStream is = status >= 400 ? conn.getErrorStream() : conn.getInputStream()) {
    if (is != null) {
        String resp = new String(is.readAllBytes(), StandardCharsets.UTF_8);
        if (status >= 400) {
            addWarn("OpenSearch _bulk HTTP " + status + ": " + resp);
        } else if (resp.contains("\"errors\":true")) {
            addWarn("OpenSearch _bulk partial errors: " + resp.substring(0, Math.min(500, resp.length())));
        }
    }
}
conn.disconnect();
```

**Fix 2 — 중복 JSON 필드 제거 (OpenSearch 3.6 거부 해결)**

`MdcJobFilter`가 MDC에 `app` / `env` / `instance_id`를 설정하고,  
`toBulkLine()`도 동일 필드를 직접 추가하면 중복 키가 발생합니다.  
OpenSearch 3.6부터 `Duplicate field` 오류로 문서 자체를 거부하므로, MDC 순회 시 고정 필드를 skip합니다.

```java
private static final Set<String> FIXED_DOC_FIELDS = Set.of("app", "env", "instance_id");

// toBulkLine() 내 MDC 순회
for (Map.Entry<String, String> entry : mdc.entrySet()) {
    String k = entry.getKey();
    if (FIXED_DOC_FIELDS.contains(k)) continue;  // 중복 방지
    ...
}
```

**Fix 3 — `"errors":true` 감지 (Silent Failure 해결)**

`_bulk` API는 문서 거부 시에도 HTTP 200을 반환합니다.  
응답 바디의 `"errors":true`를 확인하여 `addWarn()`으로 경고를 출력합니다. (Fix 1 코드에 포함)

### 2-4. Node.js — 설정 방법

**.env**

```dotenv
OPENSEARCH_SCHEME=https
OPENSEARCH_HOST=localhost
OPENSEARCH_PORT=9200
OPENSEARCH_USERNAME=admin
OPENSEARCH_PASSWORD=Demo3543##
```

**사용 예시 (Express)**

```js
const OpenSearchWebAppender = require('./opensearch-web-appender');

const appender = new OpenSearchWebAppender({
  scheme:   process.env.OPENSEARCH_SCHEME   || 'https',
  host:     process.env.OPENSEARCH_HOST     || 'localhost',
  port:     parseInt(process.env.OPENSEARCH_PORT || '9200'),
  username: process.env.OPENSEARCH_USERNAME || '',
  password: process.env.OPENSEARCH_PASSWORD || '',
  app:      'simple-rest-node-express',
  env:      'local',
});

app.use(appender.middleware());  // 모든 요청 trace_id + access log 자동 처리
```

**SSL (내부망 자가 서명 인증서 대응)**

```js
// _send() 내부 — rejectUnauthorized: false
const opts = { ..., rejectUnauthorized: false };
```

**NestJS — no-arg 생성자로 process.env 직접 참조**

```typescript
// opensearch.web-appender.ts
@Injectable()
export class OpenSearchWebAppender {
  constructor() {
    // NestJS DI: 파라미터 타입이 Object로 추론되어 주입 불가 → process.env 직접 참조
    const scheme   = process.env.OPENSEARCH_SCHEME   ?? 'https';
    const host     = process.env.OPENSEARCH_HOST     ?? 'localhost';
    ...
  }
}
```

**배치 바이트 초과 방지 (선제 체크)**

아이템 추가 후 크기를 확인하면 단일 대용량 문서로 인해 배치가 `maxBatchBytes`를 초과할 수 있습니다.  
아이템 추가 전 미리 크기를 계산하여 초과 시 먼저 플러시합니다.

```js
// _flush() 내부
for (const item of items) {
  const meta = JSON.stringify({ index: { _index: item.index } }) + '\n';
  const doc  = JSON.stringify(item.doc) + '\n';
  // 추가 전 선제 체크 — 현재 bulk + 새 항목이 한계를 초과하면 먼저 전송
  if (bulk && Buffer.byteLength(bulk) + Buffer.byteLength(meta + doc) > this._maxBytes) {
    this._send(bulk, batchItems);
    bulk = '';
    batchItems = [];
  }
  bulk += meta + doc;
  batchItems.push(item);
}
```

### 2-5. Python — 설정 방법

**.env**

```dotenv
OPENSEARCH_SCHEME=https
OPENSEARCH_HOST=localhost
OPENSEARCH_PORT=9200
OPENSEARCH_USERNAME=admin
OPENSEARCH_PASSWORD=Demo3543##
```

**사용 예시 (Flask)**

```python
from opensearch_web_appender import OpenSearchWebAppender
from dotenv import load_dotenv
import os

load_dotenv()
appender = OpenSearchWebAppender(
    scheme   = os.getenv('OPENSEARCH_SCHEME',   'https'),
    host     = os.getenv('OPENSEARCH_HOST',     'localhost'),
    port     = int(os.getenv('OPENSEARCH_PORT', '9200')),
    username = os.getenv('OPENSEARCH_USERNAME', ''),
    password = os.getenv('OPENSEARCH_PASSWORD', ''),
    app      = 'simple-rest-python-flask',
    env      = 'local',
)

@app.before_request
def before():
    appender.before_request(request)

@app.after_request
def after(response):
    return appender.after_request(request, response)
```

**Flask 프로덕션 서버 (waitress)**

```python
# main.py — Flask dev server 경고 제거
from waitress import serve
serve(app, host='0.0.0.0', port=5201)
```

**SSL (내부망 자가 서명 인증서 대응)**

```python
self._ssl_ctx = ssl.create_default_context()
self._ssl_ctx.check_hostname = False
self._ssl_ctx.verify_mode    = ssl.CERT_NONE
```

**재전송 로직 (3회 재시도)**

네트워크 오류 발생 시 최대 3회, 1초 간격으로 재시도합니다.  
모든 재시도 실패 시 경고 메시지를 콘솔에 출력합니다.

```python
_MAX_RETRIES = 3
_RETRY_DELAY = 1  # seconds

def _send(self, body: str):
    data = body.encode('utf-8')
    for attempt in range(1, _MAX_RETRIES + 1):
        try:
            req = urllib.request.Request(self._url, data=data, method='POST')
            ...
            with urllib.request.urlopen(req, context=self._ssl_ctx, timeout=10):
                pass
            return  # 성공 시 즉시 반환
        except Exception as e:
            if attempt < _MAX_RETRIES:
                time.sleep(_RETRY_DELAY)
            else:
                print(f'[OpenSearch] 전송 실패 ({_MAX_RETRIES}회 재시도 후 포기): {e}', flush=True)
```

**종료 시 잔여 로그 플러시 (atexit)**

daemon 스레드는 프로세스 종료 시 강제 중단됩니다.  
`atexit.register(self.stop)`으로 종료 전 큐에 남은 로그를 반드시 전송합니다.

```python
import atexit

# __init__ 내부
self._running = True
self._thread  = threading.Thread(target=self._run, ..., daemon=True)
self._thread.start()
atexit.register(self.stop)  # 프로세스 종료 시 자동 호출

def stop(self):
    self._running = False
    self._flush()  # 큐 잔여분 즉시 전송

def _run(self, interval: int):
    while self._running:  # _running=False 시 루프 종료
        time.sleep(interval)
        self._flush()
```

---

## 3. OpenSearch 연동 로깅 항목

### 3-1. 공통 필드 (모든 앱)

| 필드 | 타입 | 설명 |
|---|---|---|
| `@timestamp` | date | 로그 발생 시각 — **UTC** (`2025-01-15T06:30:00.000Z`) |
| `@timestamp_local` | date | 로그 발생 시각 — **서버 로컬 TZ** |
| `@timestamp_kst` | date | 로그 발생 시각 — **KST (UTC+9)** 한국 통합 모니터링용 |
| `level` | keyword | 로그 레벨 (`INFO`, `WARN`, `ERROR`, ...) |
| `message` | text | 로그 메시지 |
| `logger_name` | keyword | 로거 이름 (클래스명 등) |
| `thread_name` | keyword | 스레드 이름 |
| `app` | keyword | 앱 이름 (`spring.application.name` 또는 `.env APP`) |
| `env` | keyword | 운영 환경 (`local`, `dev`, `staging`, `prod`) |
| `instance_id` | keyword | 호스트명 또는 K8s 파드명 (`HOSTNAME` 환경변수) |
| `stack_trace` | text | 예외 스택 트레이스 (예외 발생 시만) |

### 3-2. REST API 전용 필드 (WebAppender)

| 필드 | 타입 | 설명 |
|---|---|---|
| `trace_id` | keyword | 요청 추적 ID (UUID, `X-Request-ID` 헤더 우선) |
| `http_method` | keyword | HTTP 메서드 (`GET`, `POST`, ...) |
| `http_path` | keyword | 요청 경로 (`/api/items/1`) |
| `client_ip` | keyword | 클라이언트 IP (`X-Forwarded-For` 헤더 우선) |
| `http_status` | integer | HTTP 응답 상태 코드 (`200`, `404`, ...) |
| `duration_ms` | long | 요청 처리 시간 (ms) |

### 3-3. 인덱스 패턴

```
logs-{app-name}-yyyy.MM.dd
```

**예시**

```
logs-simple-rest-spring-maven-2025.01.15
logs-simple-rest-node-express-2025.01.15
logs-simple-jobs-python-flask-2025.01.15
```

> **인덱스 날짜 기준 주의** : 인덱스명의 날짜(`yyyy.MM.dd`)는 **UTC 기준**으로 결정됩니다.  
> KST 기준 자정(UTC 15:00) 전후로는 같은 KST 날짜임에도 서로 다른 인덱스에 로그가 기록될 수 있습니다.  
> 이는 의도된 설계이며, 실제 로그 발생 시각은 `@timestamp_kst` 필드로 정확히 조회할 수 있습니다.

### 3-4. 3개 타임스탬프 설계 배경

글로벌 서비스(한국, 중국, 미국 등 다중 리전) 운영 시 시간대별 혼선 방지를 위한 설계:

| 필드 | 용도 |
|---|---|
| `@timestamp` | OpenSearch 내부 기준 시각, Kibana/Dashboards 기본 정렬 기준 |
| `@timestamp_local` | 서버가 위치한 현지 시간대 — 현지 운영팀 1차 확인용 |
| `@timestamp_kst` | 한국 시간대 — 국내 통합 모니터링 센터 기준 |

---

## 4. Docker로 OpenSearch + Dashboards 실행

### 4-1. 버전별 docker-compose 파일

| 파일 | 버전 |
|---|---|
| `docker-compose-3.6.0.yml` | OpenSearch 3.6.0 + Dashboards 3.6.0 |
| `docker-compose-3.3.0.yml` | OpenSearch 3.3.0 + Dashboards 3.3.0 |

### 4-2. 실행

```bash
# OpenSearch 3.6.0 기준
docker compose -f docker-compose-3.6.0.yml up -d

# 상태 확인
docker compose -f docker-compose-3.6.0.yml ps

# 로그 확인
docker compose -f docker-compose-3.6.0.yml logs -f opensearch360

# 중지
docker compose -f docker-compose-3.6.0.yml down

# 데이터까지 완전 삭제
docker compose -f docker-compose-3.6.0.yml down -v
```

### 4-3. docker-compose 핵심 설정

```yaml
services:
  opensearch360:
    image: opensearchproject/opensearch:3.6.0
    environment:
      - discovery.type=single-node
      - OPENSEARCH_INITIAL_ADMIN_PASSWORD=Demo3543##
    ports:
      - "9200:9200"
    healthcheck:
      test: ["CMD-SHELL", "curl -sk https://localhost:9200/_cluster/health -u admin:Demo3543## | grep -q 'yellow\\|green'"]

  opensearch-dashboards360:
    image: opensearchproject/opensearch-dashboards:3.6.0
    ports:
      - "5601:5601"
    depends_on:
      opensearch360:
        condition: service_healthy  # OpenSearch 정상 기동 후 Dashboards 기동
```

### 4-4. Dashboards 설정 파일 (`opensearch-dashboards-3.6.0.yml`)

```yaml
server.host: "0.0.0.0"
opensearch.hosts: ["https://opensearch360:9200"]
opensearch.ssl.verificationMode: none
opensearch.username: "admin"
opensearch.password: "Demo3543##"
```

### 4-5. 접속 정보

| 서비스 | URL | 계정 |
|---|---|---|
| OpenSearch API | https://localhost:9200 | admin / Demo3543## |
| OpenSearch Dashboards | http://localhost:5601 | admin / Demo3543## |

---

## 5. Index 생성 및 앱 로그 모니터링 (curl)

> 모든 curl 명령은 자가 서명 인증서 무시 옵션 `-k` 사용
>
> **줄바꿈(line continuation) 주의**
> - **macOS / Linux (bash, zsh)** : 줄 끝 `\` 로 명령어를 여러 줄로 나눌 수 있음
> - **Windows CMD** : `\` 대신 `^` 사용
> - **Windows PowerShell** : `\` 대신 `` ` `` (backtick) 사용
> - 줄바꿈 없이 한 줄로 붙여 쓰면 모든 환경에서 동일하게 동작함

### 5-1. 클러스터 상태 확인

```bash
curl -sk https://localhost:9200/_cluster/health \
  -u admin:Demo3543## | python3 -m json.tool
```

### 5-2. 인덱스 목록 조회

```bash
# logs- 로 시작하는 인덱스 전체
curl -sk -u admin:Demo3543## "https://localhost:9200/_cat/indices/logs-*?v"

# simple- 앱 인덱스만 필터
curl -sk -u admin:Demo3543## "https://localhost:9200/_cat/indices/logs-simple-*?v"
```

### 5-3. Index Template 등록 (3개 timestamp → date 타입 매핑)

앱 실행 전에 먼저 등록해야 타임스탬프 필드가 keyword가 아닌 date 타입으로 인식됩니다.

```bash
# 기존 logs-* 인덱스 전체 삭제 (재설정 시)
curl -sk -X DELETE https://localhost:9200/logs-* \
  -u admin:Demo3543##

# Index Template 등록
curl -sk -X PUT https://localhost:9200/_index_template/logs-template \
  -u admin:Demo3543## \
  -H "Content-Type: application/json" \
  -d '{
    "index_patterns": ["logs-*"],
    "template": {
      "mappings": {
        "properties": {
          "@timestamp":       { "type": "date" },
          "@timestamp_local": { "type": "date" },
          "@timestamp_kst":   { "type": "date" },
          "level":       { "type": "keyword" },
          "app":         { "type": "keyword" },
          "env":         { "type": "keyword" },
          "instance_id": { "type": "keyword" },
          "trace_id":    { "type": "keyword" },
          "http_method": { "type": "keyword" },
          "http_path":   { "type": "keyword" },
          "client_ip":   { "type": "keyword" },
          "http_status": { "type": "integer" },
          "duration_ms": { "type": "long" },
          "message":     { "type": "text" },
          "stack_trace": { "type": "text" }
        }
      }
    }
  }' | python3 -m json.tool
```

> **주의** : Template 등록 후 앱을 재시작해야 새 매핑으로 인덱스가 생성됩니다.

### 5-4. 특정 인덱스의 최근 로그 조회

```bash
# 최근 10건 조회 (최신순)
curl -sk "https://localhost:9200/logs-simple-rest-spring-maven-$(date +%Y.%m.%d)/_search" \
  -u admin:Demo3543## \
  -H "Content-Type: application/json" \
  -d '{
    "size": 10,
    "sort": [{ "@timestamp": { "order": "desc" } }],
    "query": { "match_all": {} }
  }' | python3 -m json.tool
```

### 5-5. 조건 검색

```bash
# ERROR 레벨 로그만
curl -sk "https://localhost:9200/logs-*/_search" \
  -u admin:Demo3543## \
  -H "Content-Type: application/json" \
  -d '{
    "size": 20,
    "sort": [{ "@timestamp": { "order": "desc" } }],
    "query": {
      "term": { "level": "ERROR" }
    }
  }' | python3 -m json.tool

# 특정 앱의 특정 시간 범위 조회
curl -sk "https://localhost:9200/logs-*/_search" \
  -u admin:Demo3543## \
  -H "Content-Type: application/json" \
  -d '{
    "size": 50,
    "sort": [{ "@timestamp_kst": { "order": "desc" } }],
    "query": {
      "bool": {
        "must": [
          { "term":  { "app": "simple-rest-spring-maven" } },
          { "range": { "@timestamp_kst": { "gte": "now-1h", "lte": "now" } } }
        ]
      }
    }
  }' | python3 -m json.tool

# HTTP 500 이상 오류 응답 조회
curl -sk "https://localhost:9200/logs-*/_search" \
  -u admin:Demo3543## \
  -H "Content-Type: application/json" \
  -d '{
    "size": 20,
    "sort": [{ "@timestamp": { "order": "desc" } }],
    "query": {
      "range": { "http_status": { "gte": 500 } }
    }
  }' | python3 -m json.tool
```

### 5-6. 인덱스 통계 (앱별 로그 수)

```bash
curl -sk "https://localhost:9200/logs-*/_count" \
  -u admin:Demo3543## \
  -H "Content-Type: application/json" \
  -d '{
    "aggs": {
      "by_app": {
        "terms": { "field": "app", "size": 20 }
      }
    }
  }' | python3 -m json.tool
```

---

## 6. Dashboards > Discover 활용

### 6-1. Index Pattern 생성

1. **Dashboards 접속** → http://localhost:5601 (admin / Demo3543##)
2. 좌측 메뉴 → **Management** → **Dashboards Management**
3. **Index Patterns** → **Create index pattern**
4. Index pattern 입력: `logs-*`
5. Time field: `@timestamp` 선택
6. **Create index pattern** 클릭

### 6-2. Discover 기본 사용

1. 좌측 메뉴 → **Discover**
2. 우측 상단 시간 범위 선택 (예: `Last 15 minutes`, `Today`)
3. 검색창에 KQL(Kibana Query Language) 입력

**자주 사용하는 KQL 검색 예시**

```
# ERROR 레벨 전체
level: "ERROR"

# 특정 앱 로그
app: "simple-rest-spring-maven"

# HTTP 500 이상 오류
http_status >= 500

# 특정 trace_id 전체 요청 흐름 추적
trace_id: "550e8400-e29b-41d4-a716-446655440000"

# 특정 경로의 느린 요청 (500ms 이상)
http_path: "/api/items" and duration_ms >= 500

# 한국 시간 기준 특정 시간대 (KST 필드 활용)
@timestamp_kst >= "2025-01-15T09:00:00+09:00" and @timestamp_kst <= "2025-01-15T18:00:00+09:00"

# stack_trace 포함된 로그 (예외 발생)
_exists_: stack_trace
```

### 6-3. 필드 필터 활용

- 좌측 **Fields** 패널에서 원하는 필드 클릭 → **Add** 버튼으로 테이블 컬럼 추가
- 권장 컬럼 구성:

| 컬럼 | 설명 |
|---|---|
| `@timestamp_kst` | KST 기준 시각 |
| `app` | 앱 이름 |
| `level` | 로그 레벨 |
| `http_method` + `http_path` | 요청 정보 |
| `http_status` | 응답 코드 |
| `duration_ms` | 처리 시간 |
| `trace_id` | 추적 ID |
| `message` | 로그 메시지 |

### 6-4. 저장된 검색(Saved Search) 생성

1. Discover에서 원하는 검색 조건과 컬럼 설정 후
2. 우측 상단 **Save** 버튼 → 이름 입력 → 저장
3. 이후 **Open** 버튼으로 재사용 가능

---

## 7. Dashboards > Visualize 활용

### 7-1. Visualization 생성 진입

1. 좌측 메뉴 → **Visualize** → **Create visualization**
2. 시각화 유형 선택 후 `logs-*` 인덱스 패턴 선택

---

### 7-2. 주요 시각화 예시

#### ① 앱별 로그 건수 — Pie Chart

**목적** : 전체 로그 중 앱별 비중 파악

| 설정 | 값 |
|---|---|
| Visualization type | Pie |
| Metrics > Slice size | Count |
| Buckets > Split slices | Terms / `app` / Size: 10 |

---

#### ② 시간대별 로그 추이 — Area / Bar Chart

**목적** : 시간에 따른 로그 발생량 변화 추이

| 설정 | 값 |
|---|---|
| Visualization type | Area 또는 Vertical Bar |
| Metrics > Y-axis | Count |
| Buckets > X-axis | Date Histogram / `@timestamp` / Auto interval |
| Split series | Terms / `level` |

---

#### ③ HTTP 상태 코드별 분포 — Horizontal Bar

**목적** : 2xx / 4xx / 5xx 응답 비율 파악

| 설정 | 값 |
|---|---|
| Visualization type | Horizontal Bar |
| Metrics > Y-axis | Count |
| Buckets > Y-axis | Terms / `http_status` / Size: 10 |

---

#### ④ 평균 응답 시간 — Metric / Line Chart

**목적** : 앱별 또는 시간대별 평균 처리 속도 추이

| 설정 | 값 |
|---|---|
| Visualization type | Metric 또는 Line |
| Metrics > Y-axis | Average / `duration_ms` |
| Buckets > X-axis (Line) | Date Histogram / `@timestamp` |
| Split series (선택) | Terms / `app` |

---

#### ⑤ 느린 요청 Top N — Data Table

**목적** : 처리 시간이 긴 요청 목록 확인

| 설정 | 값 |
|---|---|
| Visualization type | Data Table |
| Metrics | Max `duration_ms`, Count |
| Buckets > Split rows | Terms / `http_path` / Size: 20 / Order by: Max duration_ms desc |

필터 추가 (Filters 패널):
```
duration_ms >= 200
```

---

#### ⑥ ERROR 로그 시간 추이 — Line Chart

**목적** : 에러 발생 패턴 및 시간대별 집중도 확인

| 설정 | 값 |
|---|---|
| Visualization type | Line |
| Metrics > Y-axis | Count |
| Buckets > X-axis | Date Histogram / `@timestamp` / interval: 1m |
| Filters | `level: "ERROR"` |
| Split series | Terms / `app` |

---

### 7-3. Dashboard 구성

1. 좌측 메뉴 → **Dashboard** → **Create dashboard**
2. **Add** 버튼으로 위에서 생성한 Visualization 추가
3. 드래그로 배치 조정
4. 우측 상단 **Save** → 대시보드 이름 저장

**권장 대시보드 구성 예시**

```
┌────────────────────────┬────────────────────────┐
│  앱별 로그 건수 (Pie)   │  로그 레벨 추이 (Area)  │
├────────────────────────┼────────────────────────┤
│  HTTP 상태코드 분포     │  평균 응답시간 추이     │
├────────────────────────┴────────────────────────┤
│  느린 요청 Top 20 (Data Table)                   │
└─────────────────────────────────────────────────┘
```

---

## 참고

### 의존성 요약

| 기술 스택 | 추가 의존성 | 비고 |
|---|---|---|
| Spring Boot | 없음 | logback-classic (spring-boot-starter-web에 포함) + JDK HttpURLConnection |
| Node.js | 없음 | Node.js 내장 `https`, `http`, `crypto`, `os` 모듈 |
| Python | 없음 | 표준 라이브러리 `urllib`, `ssl`, `threading`, `queue` |

### 포트 요약

| 서비스 | 포트 |
|---|---|
| OpenSearch | 9200 |
| Dashboards | 5601 |
| Spring Boot Maven REST | 9201 |
| Spring Boot Gradle REST | 9202 |
| NestJS REST | 3201 |
| Express REST | 3202 |
| Fastify REST | 3203 |
| Python Flask REST | 5201 |
| Python FastAPI REST | 5202 |
| React Next.js 프런트 | 3000 |
