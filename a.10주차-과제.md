
# 🕸️ 네트워크와 웹 제어 개요 (Embedded System & Web Control)

이 리포지토리는 Raspberry Pi 기반의 임베디드 시스템에서 센서 데이터를 수집하고, Flask 웹 서버와 REST API를 통해 원격으로 모니터링 및 제어하는 시스템의 학습 내용을 담고 있습니다.

---

## 🎯 학습 목표
1. 클라이언트, 서버, IP, 포트, HTTP 요청/응답 구조 이해
2. Flask를 활용한 REST API와 웹 대시보드 구현
3. 원격 명령 검증, Queue 처리, 실패 및 보안 점검

---

## 🖥️ 시스템 아키텍처 및 역할 분담
- **센서 (DHT22)**: 온도, 습도 데이터 수집
- **Raspberry Pi**: 센서 데이터 수집(스레드), 공유 상태 및 Lock 관리, 데이터 저장 (Queue → SQLite DB)
- **LED (GPIO) 제어**: 신호 처리 및 워커 스레드
- **통신**: Wi-Fi/LAN을 통한 Flask 웹 서버와 REST API 제공
- **클라이언트 (PC/스마트폰 브라우저)**: HTTP GET 요청 → JSON 응답 기반 모니터링

---

## 🛠️ 주요 기술 스택 및 개념
- **Backend Framework**: Flask (Python)
- **Database**: SQLite
- **Concurrency**: `threading.Lock`, Queue 기반 직렬 처리
- **Frontend**: HTML5, CSS3, JavaScript (`fetch`, `async/await`, 폴링)
- **Protocol**: HTTP (GET, POST), REST API, JSON

---

## 📡 API 설계 및 주요 엔드포인트

| 메서드 | 경로 (Endpoint) | 설명 | 응답 예시 / 비고 |
| :--- | :--- | :--- | :--- |
| `GET` | `/health` | 서버 상태 확인 | `{"status": "ok", "service": "embedded-web"}` |
| `GET` | `/api/status` | 현재 센서 및 LED 상태 조회 | `{"temperature": 24.6, "humidity": 51.2, "led_state": "ON"}` |
| `GET` | `/api/readings` | 최근 SQLite 저장 데이터 조회 | 쿼리 파라미터 `limit` (최대 100건) 지원 |
| `POST` | `/api/led` | LED 상태 변경 요청 (제어) | 본문 `{"state": "on"}` 또는 `{"state": "off"}` |

---

## 🐍 Flask 백엔드 핵심 코드 예시

### 1. 최소 웹 서버 및 상태 확인
```python
from flask import Flask, jsonify

app = Flask(__name__)

@app.get("/health")
def health():
    return jsonify(status="ok", service="embedded-web"), 200

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000, debug=False)
```

### 2. Lock을 이용한 공유 상태 보호 API
```python
from threading import Lock
from flask import jsonify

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

## 🌐 프론트엔드 비동기 폴링 및 제어 (JavaScript)

```javascript
async function refreshStatus() {
  try {
    const response = await fetch("/api/status", { cache: "no-store" });
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    const data = await response.json();

    document.querySelector("#temperature").textContent = data.temperature ?? "--";
    document.querySelector("#humidity").textContent = data.humidity ?? "--";
    document.querySelector("#sensor-status").textContent = data.sensor_status;
  } catch (error) {
    console.error("연결 오류: " + error.message);
  }
}

// 2초마다 폴링 수행
async function poll() {
  await refreshStatus();
  window.setTimeout(poll, 2000);
}
poll();
```

---

## 🛡️ 시스템 안정성 및 보안 원칙

1. **입력 검증 (Validation)**: 화이트리스트 기반(`on`, `off`)으로 잘못된 요청은 `400 Bad Request` 처리.
2. **동시성 관리 (Concurrency)**: 여러 스레드의 동시 접근을 막기 위해 `Lock`과 단일 워커 큐(Queue) 구조 적용으로 경쟁 상태(Race Condition) 방지.
3. **보안 설정**:
   - `debug=False` 유지 (운영 환경)
   - 파라미터화된 SQL 쿼리로 SQL 인젝션 방지
   - 내부 LAN 전용 서비스 운영 (최소 권한 원칙)
4. **장애 복구 (Fault Tolerance)**: 네트워크 끊김이나 일시적 오류 발생 시 브라우저 폴링의 자동 재시도 메커니즘을 통해 빠른 복구 유도.

---

## 🔍 3각 교차 검증 (IoT System Verification)
- **화면 증거 (UI)**: 대시보드 상의 수치, 단위, 갱신 시각 일치 여부 확인
- **API 증거 (Network)**: `curl` 등을 이용한 HTTP 상태 코드(`200 OK`, `202 Accepted` 등) 및 JSON 응답 검증
- **장치 증거 (Hardware)**: 물리적 LED 동작과 큐 처리 로그 일치 여부 확인
```