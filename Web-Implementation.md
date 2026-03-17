# 🌐 Web Implementation

## Overview

Web 측에서는 React 기반 UI를 사용하여 사용자 인터페이스를 구성하고,  
Bridge Wrapper를 통해 Native와 통신한다.

모든 Native 호출은 브릿지 메시지(request)를 통해 이루어지며,  
응답(response)은 비동기적으로 처리된다.

---

## Bridge Communication

Web에서는 다음 API를 통해 Native로 메시지를 전달한다.

~~~js
window.webkit.messageHandlers.bridge.postMessage(message)
~~~

이 API는 iOS WKWebView 환경에서만 동작한다.

---

## Bridge Wrapper

Web에서는 브릿지 호출을 추상화한 Wrapper를 사용한다.

### Example

~~~js
const sendToNative = (message) => {
  window.webkit?.messageHandlers?.bridge?.postMessage(message);
};
~~~

---

## Request Structure

Web에서 생성하는 메시지는 다음 구조를 가진다.

~~~js
{
  kind: "request",
  id: "req-123",
  action: "native.ui.toast",
  payload: {}
}
~~~

---

## Unique ID Generation

각 request는 고유한 id를 가진다.

~~~js
const uid = () => `req-${Date.now()}-${Math.random().toString(16).slice(2)}`;
~~~

---

## Request Sending Flow

~~~text
1. 사용자 액션 발생
2. request 객체 생성
3. id 생성
4. pending 상태 저장
5. postMessage 호출
~~~

---

## Pending State Management

Web에서는 비동기 응답 처리를 위해 pending 상태를 관리한다.

~~~js
const pendingRequests = {};

function sendRequest(action, payload) {
  return new Promise((resolve, reject) => {
    const id = uid();

    pendingRequests[id] = { resolve, reject };

    sendToNative({
      kind: "request",
      id,
      action,
      payload,
    });
  });
}
~~~

---

## Response Handling

Native에서 전달된 response는 id를 기준으로 매칭된다.

~~~js
window.handleNativeResponse = (response) => {
  const { id, success, payload, error } = response;

  const pending = pendingRequests[id];
  if (!pending) return;

  if (success) {
    pending.resolve(payload);
  } else {
    pending.reject(error);
  }

  delete pendingRequests[id];
};
~~~

---

## Event Handling

Native에서 전달된 event는 별도로 처리된다.

~~~js
window.handleNativeEvent = (event) => {
  const { action, payload } = event;

  switch (action) {
    case "native.storage.updated":
      // 상태 업데이트
      break;
  }
};
~~~

---

## Example Usage

### Toast 호출

~~~js
sendRequest("native.ui.toast", {
  message: "Hello from Web",
});
~~~

---

## UI Integration

React 컴포넌트에서 브릿지를 직접 호출할 수 있다.

~~~jsx
<button
  onClick={() => {
    sendRequest("native.ui.toast", {
      message: "HELLO FROM WEB",
    });
  }}
>
  Test
</button>
~~~

---

## Environment Handling

브라우저 환경에서는 bridge가 존재하지 않을 수 있다.

~~~js
if (window.webkit?.messageHandlers?.bridge) {
  sendToNative(message);
} else {
  console.log("Bridge not available");
}
~~~

---

## Error Handling

에러는 Promise 기반으로 처리된다.

~~~js
sendRequest("native.unknown.action")
  .then((res) => {
    console.log("success", res);
  })
  .catch((err) => {
    console.error("error", err);
  });
~~~

---

## Debug Strategy

브릿지 호출 전후로 로그를 남긴다.

~~~js
console.log("before postMessage");
sendToNative(message);
console.log("after postMessage");
~~~

---

## Key Points

- 모든 Native 호출은 메시지 기반으로 수행된다
- request / response는 id로 매칭된다
- Promise 기반 비동기 처리 구조를 사용한다
- event는 별도 흐름으로 처리된다
- 브릿지 호출은 환경에 따라 분기 처리해야 한다

---

## Related Pages

- [[Architecture]]
- [[Bridge Design]]
- [[Communication Protocol]]
- [[iOS Implementation]]
- [[Troubleshooting]]