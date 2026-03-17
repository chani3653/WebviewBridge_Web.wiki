# 🐞 Troubleshooting

## Overview

이 문서는 WebView 브릿지 구현 과정에서 발생한 주요 문제들과  
그 원인 및 해결 방법을 정리한 것이다.

각 문제는 실제 개발 중 발생한 사례를 기반으로 작성되었다.

---

## Issue 1. Web → Native 호출이 동작하지 않음

### Symptom

- Web에서 `postMessage` 호출 시 아무 반응 없음
- Native의 `WKScriptMessageHandler`가 호출되지 않음

### Cause

- `window.webkit.messageHandlers.bridge`가 존재하지 않음
- iOS에서 message handler 등록 누락 또는 이름 불일치

### Check Point

~~~js
window.webkit?.messageHandlers?.bridge?.postMessage(...)
~~~

~~~swift
userContentController.add(self, name: "bridge")
~~~

### Solution

- iOS에서 message handler 등록 확인
- Web과 Native에서 동일한 handler 이름 사용

---

## Issue 2. didReceive가 호출되지 않음

### Symptom

- Web에서 메시지 전송 로그는 보이지만 Native에서 수신되지 않음

### Cause

- WKUserContentController에 handler가 정상 등록되지 않음
- WebView 초기화 시점 문제

### Solution

- WKWebView 생성 전에 handler 등록
- WebView configuration 확인

---

## Issue 3. Web → Native → Web 응답이 돌아오지 않음

### Symptom

- request는 정상 전달되지만 response가 Web에서 처리되지 않음

### Cause

- response 전달 시 JavaScript 실행 실패
- response 구조 불일치

### Example Problem

~~~json
{
  "kind": "response",
  "id": "req-123"
}
~~~

(필수 필드 누락)

### Solution

- response 구조 검증
- `evaluateJavaScript` 실행 여부 확인

---

## Issue 4. request / response 매칭 실패

### Symptom

- Web에서 요청 후 응답이 도착해도 처리되지 않음

### Cause

- request id 불일치
- pendingRequests에서 id 누락

### Solution

~~~text
request.id === response.id
~~~

- request 생성 시 id 저장
- response 처리 시 동일 id로 매칭

---

## Issue 5. 메시지 구조 오류

### Symptom

- Native에서 메시지 파싱 실패
- action이 undefined

### Cause

- JSON 구조 불일치
- 필드 누락

### Solution

- 메시지 구조 표준화
- 필수 필드 검증 로직 추가

---

## Issue 6. 비동기 처리 문제

### Symptom

- 요청 순서와 응답 순서가 다름
- UI 업데이트 타이밍 문제 발생

### Cause

- 브릿지 통신은 비동기 기반

### Solution

- Promise 기반 처리
- pending 상태 관리

---

## Issue 7. Web 개발 환경에서 브릿지 미동작

### Symptom

- 브라우저에서는 정상 동작하지 않음

### Cause

- `window.webkit` 객체는 iOS 환경에서만 존재

### Solution

~~~js
if (window.webkit?.messageHandlers?.bridge) {
  // iOS
} else {
  // Web fallback
}
~~~

---

## Issue 8. 로그 추적 어려움

### Symptom

- 메시지 흐름 파악이 어려움

### Cause

- 통신 과정이 분산되어 있음

### Solution

- Native TableView에 로그 출력
- request / response 흐름 시각화

---

## Debug Strategy

브릿지 디버깅은 다음 순서로 진행한다.

~~~text
1. Web에서 메시지 생성 확인
2. postMessage 호출 여부 확인
3. Native 수신 여부 확인
4. Router 분기 확인
5. Native 실행 확인
6. response 생성 확인
7. Web 전달 확인
8. UI 반영 확인
~~~

---

## Key Learnings

이번 프로젝트를 통해 얻은 핵심 교훈은 다음과 같다.

- 브릿지 통신은 반드시 메시지 구조가 중요하다
- id 기반 매칭은 비동기 처리의 핵심이다
- 디버깅을 위한 로그 구조가 매우 중요하다
- Web과 Native의 책임 분리가 필수적이다

---

## Improvement Points

향후 개선 방향은 다음과 같다.

- 타입 안전성 강화 (TypeScript / Swift Model)
- 메시지 스키마 정의
- 자동화된 에러 처리 시스템
- 브릿지 추상화 레이어 개선

---

## Related Pages

- [[Architecture]]
- [[Bridge Design]]
- [[Communication Protocol]]
- [[iOS Implementation]]
- [[Web Implementation]]