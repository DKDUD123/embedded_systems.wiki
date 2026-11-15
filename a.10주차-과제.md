
# 🕸️ 임베디드 시스템 네트워크와 웹 제어 심화 가이드 (Embedded System & Web Control)

이 리포지토리는 Raspberry Pi 기반의 임베디드 시스템에서 센서 데이터(DHT22)를 안정적으로 수집하고, Flask 웹 서버와 REST API를 통해 원격으로 모니터링하며, 안전한 명령 큐(Queue)와 워커 스레드를 통해 하드웨어(LED)를 제어하는 전체 시스템의 아키텍처와 구현 소스를 담고 있습니다.

---

## 📑 목차 (Table of Contents)
1. [학습 목표 및 운영 구성](#-학습-목표-및-운영-구성)
2. [시스템 아키텍처 및 역할 분담](#-시스템-아키텍처-및-역할-분담)
3. [웹 프레임워크의 역할과 백엔드 비교](#-웹-프레임워크의-역할과-백엔드-비교)
4. [네트워크 기초: IP, 포트, URL 및 상태 확인 명령어](#-네트워크-기초-ip-포트-url-및-상태-확인-명령어)
5. [HTTP 프로토콜 및 REST API 설계 원칙](#-http-프로토콜-및-rest-api-설계-원칙)
6. [Flask 백엔드 서버 및 공유 상태(Lock) 구현](#-flask-백엔드-서버-및-공유-상태lock-구현)

---

## 🎯 학습 목표 및 운영 구성

### 학습 목표
1. **네트워크 기본기 이해**: 클라이언트와 서버의 개념, IP 주소와 포트, URL 구조, HTTP 요청/응답 사이클을 명확히 이해합니다.
2. **Flask REST API 구현**: Python Flask 프레임워크를 활용해 센서 데이터 조회 및 장치 제어용 REST API와 HTML 대시보드를 구축합니다.
3. **동시성과 안정성 확보**: 다중 스레드 환경에서 발생할 수 있는 경쟁 상태(Race Condition)를 방지하기 위해 `threading.Lock`과 명령 큐(Queue)를 활용합니다.
4. **보안 및 장애 대응**: 입력값 검증(Validation), 예외 처리, 디버그 모드 차단 등 운영 환경에 적합한 보안 및 복구 전략을 수립합니다.

### 운영 구성
- **1차시 (기초 및 API)**: 시스템 구조, 네트워크 주소 체계, HTTP 프로토콜, Flask와 REST API 기본 구현
- **2차시 (대시보드 및 제어)**: 브라우저 폴링, 비동기 처리(`async/await`), 명령 큐, 장애 복구 및 보안 점검
- **준비물**: Raspberry Pi, SQLite DB, DHT22 센서, LED(GPIO 17), 동일 Wi-Fi 네트워크 내의 PC/노트북

---

## 🖥️ 시스템 아키텍처 및 역할 분담

임베디드 웹 제어 시스템은 센서 데이터 수집부터 네트워크 통신, 브라우저 렌더링까지 유기적인 파이프라인으로 구성됩니다.

<img width="876" height="412" alt="image" src="https://github.com/user-attachments/assets/147d68f3-f578-4c62-8d01-21ed10fc7713" />

- **센서 (DHT22)**: 주변 환경의 온도와 습도 데이터를 실시간으로 측정합니다.
- **Raspberry Pi (백엔드)**: 
  - 백그라운드 스레드를 통해 센서 데이터를 주기적으로 수집합니다.
  - `threading.Lock`을 이용해 공유 상태 객체(`system_state`)를 안전하게 보호합니다.
  - 수집된 데이터를 SQLite DB에 영구 저장하고, 제어 명령은 큐(Queue)를 통해 순차 처리합니다.
- **네트워크 및 통신**: Wi-Fi 또는 LAN 환경을 통해 Flask 웹 서버가 REST API를 제공하며, 브라우저는 JSON 형태로 데이터를 주고받습니다.
- **클라이언트 (PC, 스마트폰 브라우저)**: HTML/CSS/JS로 구성된 대시보드를 통해 2초 간격으로 상태를 폴링(Polling)하고, 사용자의 버튼 입력에 따라 POST 명령을 전송합니다.

---

## 🛠️ 웹 프레임워크의 역할과 백엔드 비교

### 웹 프레임워크 부재 시의 문제점
- 개발자가 직접 TCP 소켓을 열고 비동기/멀티스레딩을 구현해야 합니다.
- HTTP 요청 헤더 파싱, URL 라우팅, 보안 취약점 방어 코드를 전부 수작업으로 작성해야 하므로 버그 발생률이 높고 성능 저하 및 서버 다운 위험이 큽니다.

### 웹 프레임워크 도입 장점
- 라우팅, HTTP 요청/응답 자동 처리, 정적 파일 서빙, 기본 예외 처리를 프레임워크가 담당합니다.
- 개발자는 비즈니스 로직(센서 제어, API 구현)에만 집중할 수 있어 빠르고 안정적인 개발이 가능합니다.

### 주요 백엔드 웹 프레임워크 비교
| 프레임워크 | 언어 | 특징 및 주 사용처 |
| :--- | :--- | :--- |
| **Flask** | Python | 가볍고 심플하며, IoT와 소규모 임베디드 API에 최적화 |
| **FastAPI** | Python | 비동기 기본 지원, 고성능 REST API 및 AI 모델 서빙에 적합 |
| **Django** | Python | 인증, DB ORM, 관리자 페이지가 포함된 올인원 풀스택 프레임워크 |
| **Express.js** | JavaScript | Node.js 기반의 가볍고 유연한 웹 서버 구축 가능 |
| **Spring Boot** | Java | 대규모 트래픽 처리와 복잡한 엔터프라이즈 비즈니스 표준 |

---

## 🌐 네트워크 기초: IP, 포트, URL 및 상태 확인 명령어

<img width="852" height="465" alt="image" src="https://github.com/user-attachments/assets/b5ed6d80-dec2-4631-8d7b-6ea96c6d311e" />

- **IP 주소**: 네트워크 상에서 장치를 식별하는 주소 (예: `192.168.0.25` - 건물 주소에 비유)
- **포트 (Port)**: 장치 내부에서 동작하는 특정 서비스나 프로세스를 식별하는 번호 (예: `5000` - 건물 내 방 번호에 비유)
- **특수 주소**:
  - `localhost` (`127.0.0.1`): 자기 자신을 가리키는 루프백 주소
  - `0.0.0.0`: 모든 네트워크 인터페이스에서 외부 접속 수신을 허용
- **URL 구성 요소**: `스킴(http://)://호스트·포트(192.168.0.25:5000)/경로·쿼리(/api/readings?limit=20)`


### Raspberry Pi 네트워크 진단 명령어
| 명령어 | 목적 | 설명 |
| :--- | :--- | :--- |
| `hostname -I` | IP 주소 확인 | 현재 할당된 무선/유선 IP 주소 조회 |
| `ip addr show wlan0` | 무선 인터페이스 상세 조회 | wlan0 네트워크 설정 세부 정보 확인 |
| `ss -ltnp \| grep 5000` | 포트 대기 상태 확인 | 5000번 포트가 LISTEN 상태인지 확인 |
| `ping 192.168.0.25` | 네트워크 연결 테스트 | 대상 서버와의 통신 지연 및 응답 여부 확인 |
| `curl http://192.168.0.25:5000/api/status` | HTTP API 요청 테스트 | CLI 환경에서 REST API 응답 수신 확인 |

---

## ⚡ HTTP 프로토콜 및 REST API 설계 원칙

<img width="872" height="475" alt="image" src="https://github.com/user-attachments/assets/c465aabc-a380-41d2-ba64-a0e3eac1bb79" />



### HTTP 요청-응답 기본 흐름
1. 클라이언트(브라우저, curl 등)가 HTTP 요청(예: `GET /api/status`)을 전송합니다.
2. Flask 서버가 요청을 수신, URL 라우팅을 거쳐 핸들러 함수를 실행합니다.
3. 센서 데이터를 읽어오거나(Lock 보호) DB를 조회한 후, JSON 응답과 HTTP 상태 코드를 클라이언트에 반환합니다.

### 주요 HTTP 상태 코드
- **2xx (성공)**: `200 OK`(요청 성공), `202 Accepted`(비동기 요청 접수 완료)
- **4xx (클라이언트 오류)**: `400 Bad Request`(잘못된 요청 구문/값), `404 Not Found`(존재하지 않는 경로), `409 Conflict`(모드 충돌)
- **5xx (서버 오류)**: `500 Internal Server Error`(서버 내부 예외), `503 Service Unavailable`(센서 미준비 또는 큐 포화)

<img width="868" height="475" alt="image" src="https://github.com/user-attachments/assets/024a9333-e88f-4d6a-911d-0b69439cebdd" />

### REST API 설계 3원칙
1. **명사 중심의 리소스 이름**: `/api/status`, `/api/readings`, `/api/led` 등 명사형 URI 사용
2. **일관된 JSON 계약**: 필드 이름, 타입, 단위, `null` 허용 여부를 엄격히 유지
3. **명확한 메서드 매핑**: 조회는 `GET`, 생성 및 상태 변경은 `POST` 사용 (GET으로 상태 변경 금지)

---

## 🐍 Flask 백엔드 서버 및 공유 상태(Lock) 구현

### 1. 최소 웹 서버 예제 (`app.py`)
```python
from flask import Flask, jsonify

app = Flask(__name__)

@app.get("/health")
def health():
    return jsonify(status="ok", service="embedded-web"), 200

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000, debug=False)
```

### 2. Lock을 이용한 공유 상태 관리 API
다중 스레드 환경에서 센서 값과 장치 상태의 동시 접근을 막기 위해 `threading.Lock`을 사용합니다.
```python
from threading import Lock
from flask import Flask, jsonify

app = Flask(__name__)
state_lock = Lock()

system_state = {
    "temperature": None,
    "humidity": None,
    "sensor_status": "INIT",
    "led_state": "off",
    "updated_at": None
}

@app.get("/api/status")
def api_status():
    with state_lock:
        snapshot = system_state.copy()
    return jsonify(snapshot), 200
```


---

## 🗂️ SQLite 데이터 연동 및 조회 API 구현

SQLite 데이터베이스에 저장된 센서 이력 데이터를 조회하여 JSON 배열 형태로 반환하는 엔드포인트 구현 예시입니다. 

```python
import sqlite3
from flask import request, jsonify

@app.get("/api/readings")
def api_readings():
    # 쿼리 파라미터로 limit을 받되, 최대 100건으로 제한하여 서버 부하 방지
    limit = min(request.args.get("limit", 20, type=int), 100)
    
    with sqlite3.connect("sensors.db") as conn:
        conn.row_factory = sqlite3.Row  # 컬럼명으로 접근 가능하도록 설정
        rows = conn.execute(
            "SELECT timestamp, temperature, humidity, status FROM readings ORDER BY timestamp DESC LIMIT ?",
            (limit,)
        ).fetchall()
        
    return jsonify([dict(row) for row in rows]), 200
```

- **파라미터화된 SQL 쿼리**를 사용하여 SQL 인젝션 공격을 원천 차단합니다.
- 각 요청마다 독립적인 DB 커넥션을 생성하여 동시성 문제를 최소화합니다.

---

## 🖥️ 웹 페이지 구성 (HTML, CSS, JavaScript)과 폴링 메커니즘

### 1. 역할 분담
- **HTML**: 대시보드의 뼈대 구조 정의 (온도/습도 수치 표시 영역, LED 제어 버튼 등)
- **CSS**: 시각적 스타일링 및 반응형 디자인 적용
- **JavaScript (`fetch`, `async/await`)**: 2초 간격으로 서버의 상태 API를 호출하여 화면을 동적으로 갱신

### 2. JavaScript 비동기 폴링 및 UI 갱신 예시 (`dashboard.js`)
```javascript
async function refreshStatus() {
  try {
    const response = await fetch("/api/status", { cache: "no-store" });
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const data = await response.json();

    // DOM 요소 갱신 (데이터가 없으면 '--' 표시)
    document.querySelector("#temperature").textContent = data.temperature ?? "--";
    document.querySelector("#humidity").textContent = data.humidity ?? "--";
    document.querySelector("#sensor-status").textContent = data.sensor_status;
    document.querySelector("#led-state").textContent = data.led_state;
    document.querySelector("#updated-at").textContent = data.updated_at ?? "--";
  } catch (error) {
    console.error("연결 오류 발생: " + error.message);
  }
}

// 중복 실행 방지를 위한 순차적 폴링 (조회 완료 후 2초 대기)
async function poll() {
  await refreshStatus();
  window.setTimeout(poll, 2000);
}

// 페이지 로드 시 폴링 시작
poll();
```

---

## ⚡ POST 명령의 안전한 검증과 큐(Queue) 처리 아키텍처

<img width="855" height="475" alt="image" src="https://github.com/user-attachments/assets/e46eb37f-3cfe-4054-ba52-a0d8a838b48f" />


사용자가 브라우저에서 보낸 제어 명령(예: LED 켜기)은 곧바로 하드웨어에 반영되지 않고, 안전한 단계를 거칩니다.

1. **엄격한 입력 검증 (Validation)**:
   - 요청 본문(JSON)에서 `state` 값을 파싱합니다.
   - 허용된 화이트리스트 값(`"on"`, `"off"`)인지 검사하고, 잘못된 값(`"blink"` 등)은 즉시 **HTTP 400 Bad Request**를 반환합니다.
2. **명령 대기열 (Command Queue)**:
   - 검증된 명령은 `command_queue`에 삽입되어 순차 처리를 기다립니다.
   - 서버는 요청 접수 즉시 **HTTP 202 Accepted** 응답을 반환하여 클라이언트 응답성을 높입니다.
3. **단일 장치 워커 (Device Worker Thread)**:
   - 별도의 백그라운드 워커 스레드가 큐에서 명령을 하나씩 꺼내어 GPIO(LED)를 제어합니다.
   - **경쟁 상태(Race Condition) 방지**: Flask 요청 스레드와 자동 제어 루프가 동시에 GPIO를 조작하는 것을 막고, 오직 단일 워커만 하드웨어를 제어합니다.

### JavaScript를 통한 POST 명령 전송 예시
```javascript
async function setLed(state) {
  const response = await fetch("/api/led", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ state })
  });
  const result = await response.json();
  if (!response.ok) throw new Error(result.error ?? "요청 실패");
  
  console.log("명령 접수 완료: " + state);
  await refreshStatus(); // 즉시 상태 갱신
}
```

---

## 🛡️ 시스템 보안 및 운영 원칙

| 보안 및 안정성 항목 | 구현 내용 및 방어 전략 |
| :--- | :--- |
| **디버그 모드 비활성화** | 운영 환경에서는 반드시 `debug=False`로 설정하여 임의 코드 실행 취약점 방지 |
| **SQL 인젝션 방어** | 문자열 포맷팅을 지우고 파라미터화된 쿼리(`?` 홀더)만 사용 |
| **입력값 화이트리스트** | 허용된 값 외의 입력은 400 에러로 철저히 거절 |
| **최소 권한 및 네트워크 경계** | 외부 공인망 노출을 금지하고, 내부 사설 LAN 환경에서만 접근 허용 |
| **관찰 가능성 (Logging)** | `before_request`, `after_request` 훅을 이용해 모든 요청의 메서드, 경로, 처리 시간, 상태 코드를 구조화하여 로깅 |

---

## 🔍 IoT 시스템 3각 교차 검증 (System Verification)

시스템의 무결성을 보장하기 위해 다음 3가지 영역이 항상 일치하는지 교차 검증합니다.

1. **화면 증거 (UI)**: 
   - 웹 대시보드에 표시되는 온도, 습도, LED 상태 및 갱신 시각이 정확한지 육안 및 DOM 상태로 확인합니다.
2. **API 증거 (Network)**: 
   - `curl` 명령어 등을 활용해 HTTP 상태 코드(`200 OK`, `202 Accepted` 등)와 JSON 응답 페이로드가 계약에 부합하는지 검증합니다.
   - *예시*: `curl -s http://192.168.0.25:5000/api/status`
3. **장치 증거 (Hardware & Log)**: 
   - 라즈베리파이의 명령 큐 처리 로그와 실제 물리적 LED의 불빛 상태가 완벽하게 동기화되었는지 최종 확인합니다.

---

## 📝 AI 코드 검증 핵심 체크리스트 요약

| 검증 항목 | 점검 기준 및 필수 사항 |
| :--- | :--- |
| **입력 검증** | JSON 필드 누락 여부, 데이터 타입, 허용 값(화이트리스트), `limit` 범위 상한(1~100) 검증 |
| **동시성 처리** | 공유 상태는 `threading.Lock`, DB는 커넥션 분리, GPIO 제어는 Queue와 워커 스레드로 직렬화 |
| **보안 및 예외** | `debug=False`, 비밀키 하드코딩 금지, 명확한 HTTP 에러 상태 코드(4xx, 5xx) 및 에러 메시지 반환 |
