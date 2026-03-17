# 🔌 Bridge Design

## Overview

Bridge Layer는 Web과 Native 간의 통신을 담당하는 핵심 계층이다.

Web과 Native는 직접적으로 결합되지 않으며,  
모든 상호작용은 메시지 기반으로 이루어진다.

이 구조를 통해 다음을 달성한다.

- 플랫폼 간 결합도 감소
- 확장 가능한 구조
- 일관된 메시지 처리 방식
- 디버깅 용이성 확보

---

## Communication Model

브릿지는 다음 세 가지 메시지 타입을 기반으로 동작한다.

| Type | Description |
|------|-------------|
| request | Web → Native 기능 요청 |
| response | Native → Web 응답 |
| event | Native → Web 비동기 이벤트 |

---

## Message Structure

모든 메시지는 동일한 기본 구조를 가진다.

~~~json
{
  "kind": "request",
  "id": "req-123",
  "action": "native.ui.toast",
  "payload": {}
}
~~~

---

## Message Fields

| Field | Description |
|------|-------------|
| kind | 메시지 타입 (request / response / event) |
| id | 요청 식별자 (request-response 매칭용) |
| action | 실행할 기능 |
| payload | 전달 데이터 |

---

## Action Naming Convention

action은 다음 규칙을 따른다.

~~~text
<target>.<domain>.<action>
~~~

### Example

~~~text
native.ui.toast
native.storage.set
native.device.haptic
~~~

이 규칙을 통해 다음을 확보한다.

- 가독성 향상
- 기능 그룹화
- 확장 용이성

---

## Request Flow (Detailed)

~~~text
[Web]
  ↓ (request 생성)
Bridge Wrapper
  ↓
window.webkit.messageHandlers.bridge.postMessage
  ↓
[iOS]
WKScriptMessageHandler
  ↓
Message Parser
  ↓
Action Router
  ↓
Native Handler
  ↓
Response 생성
  ↓
evaluateJavaScript
  ↓
[Web]
Response 처리
~~~

---

## Response Structure

~~~json
{
  "kind": "response",
  "id": "req-123",
  "success": true,
  "payload": {}
}
~~~

---

## Response Fields

| Field | Description |
|------|-------------|
| kind | response |
| id | request와 동일한 ID |
| success | 성공 여부 |
| payload | 결과 데이터 |
| error | (optional) 에러 메시지 |

---

## Event Structure

~~~json
{
  "kind": "event",
  "action": "native.storage.updated",
  "payload": {}
}
~~~

---

## Event Characteristics

- 비동기적으로 전달됨
- 특정 요청과 연결되지 않음
- UI 상태 동기화에 사용됨

---

## Web Bridge Layer

Web에서는 Bridge Wrapper를 통해 Native와 통신한다.

### Responsibilities

- 메시지 생성
- request id 생성
- pending 상태 관리
- response resolve/reject 처리

---

## Native Bridge Layer

Native에서는 메시지를 수신하고 처리한다.

### Responsibilities

- 메시지 파싱
- action 기반 분기
- Native 기능 실행
- response 생성
- Web으로 전달

---

## Request State Management

Web에서는 요청 상태를 관리한다.

~~~text
pendingRequests = {
  "req-123": { resolve, reject }
}
~~~

동작 방식

1. request 생성 시 pending 저장
2. response 수신 시 resolve 호출
3. pending 제거

---

## Error Handling

다음과 같은 경우 에러를 반환한다.

| Case | Description |
|------|-------------|
| invalid action | 지원하지 않는 action |
| malformed message | 메시지 구조 오류 |
| execution failure | Native 실행 실패 |

---

## Extensibility

새로운 기능 추가는 다음 단계로 이루어진다.

1. action 정의
2. Native Handler 구현
3. Router에 등록

기존 구조 변경 없이 확장이 가능하다.

---

## Why This Design

이 브릿지 구조는 다음을 목표로 설계되었다.

- Web과 Native의 강한 결합 방지
- 메시지 기반 통신 표준화
- 기능 단위 확장 용이성 확보
- 디버깅 및 테스트 효율 향상

---

## Related Pages

- [[Architecture]]
- [[Communication Protocol]]
- [[iOS Implementation]]
- [[Web Implementation]]
- [[Troubleshooting]]