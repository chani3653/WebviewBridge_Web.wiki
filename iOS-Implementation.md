# 🍎 iOS Implementation

## Overview

iOS 측에서는 WKWebView를 기반으로 Web을 로드하고,  
WKScriptMessageHandler를 통해 Web ↔ Native 간 브릿지 통신을 처리한다.

브릿지 계층은 메시지 수신, 파싱, 라우팅, 응답 반환까지 담당한다.

---

## WKWebView Configuration

WKWebView는 메시지 핸들러를 등록하여 Web과 통신한다.

~~~swift
let contentController = WKUserContentController()
contentController.add(self, name: "bridge")

let config = WKWebViewConfiguration()
config.userContentController = contentController

let webView = WKWebView(frame: .zero, configuration: config)
~~~

---

## Message Handler

Web에서 전달된 메시지는 WKScriptMessageHandler를 통해 수신된다.

~~~swift
extension ViewController: WKScriptMessageHandler {
    func userContentController(_ userContentController: WKUserContentController,
                               didReceive message: WKScriptMessage) {

        guard message.name == "bridge" else { return }

        // 메시지 파싱
        guard let body = message.body as? [String: Any] else { return }

        handleBridgeMessage(body)
    }
}
~~~

---

## Message Parsing

수신된 메시지는 JSON 형태로 파싱된다.

~~~swift
func handleBridgeMessage(_ message: [String: Any]) {
    guard let kind = message["kind"] as? String else { return }
    guard let action = message["action"] as? String else { return }

    let payload = message["payload"] as? [String: Any]

    routeAction(kind: kind, action: action, payload: payload)
}
~~~

---

## Action Routing

action 값에 따라 Native 기능으로 분기한다.

~~~swift
func routeAction(kind: String, action: String, payload: [String: Any]?) {
    switch action {
    case "native.ui.toast":
        showToast(payload)
    case "native.storage.set":
        setStorage(payload)
    default:
        sendErrorResponse(action: action)
    }
}
~~~

---

## Native Action Example

### Toast

~~~swift
func showToast(_ payload: [String: Any]?) {
    let message = payload?["message"] as? String ?? ""

    DispatchQueue.main.async {
        // Toast UI 표시
    }

    sendSuccessResponse()
}
~~~

---

## Response Handling

Native에서 처리 결과를 Web으로 전달한다.

~~~swift
func sendResponse(id: String, success: Bool, payload: [String: Any]? = nil) {
    let response: [String: Any] = [
        "kind": "response",
        "id": id,
        "success": success,
        "payload": payload ?? [:]
    ]

    if let jsonData = try? JSONSerialization.data(withJSONObject: response),
       let jsonString = String(data: jsonData, encoding: .utf8) {

        let script = "window.handleNativeResponse(\(jsonString))"
        webView.evaluateJavaScript(script, completionHandler: nil)
    }
}
~~~

---

## Event Sending

Native에서 Web으로 이벤트를 전달할 수 있다.

~~~swift
func sendEvent(action: String, payload: [String: Any]? = nil) {
    let event: [String: Any] = [
        "kind": "event",
        "action": action,
        "payload": payload ?? [:]
    ]

    if let jsonData = try? JSONSerialization.data(withJSONObject: event),
       let jsonString = String(data: jsonData, encoding: .utf8) {

        let script = "window.handleNativeEvent(\(jsonString))"
        webView.evaluateJavaScript(script, completionHandler: nil)
    }
}
~~~

---

## Split View UI

앱은 WebView와 Native TableView를 동시에 표시하는 구조로 구성된다.

| Component | Role |
|----------|------|
| WebView | Web UI 및 브릿지 요청 |
| TableView | 메시지 로그 출력 |

---

## Logging Strategy

모든 브릿지 메시지는 로그로 기록된다.

~~~swift
func logMessage(_ message: String) {
    logs.append(message)
    tableView.reloadData()
}
~~~

이를 통해 다음을 확인할 수 있다.

- request 수신 여부
- action 분기 결과
- response 반환 여부

---

## Error Handling

지원되지 않는 action은 에러로 처리한다.

~~~swift
func sendErrorResponse(action: String) {
    sendResponse(id: "", success: false, payload: [
        "error": "unsupported action: \(action)"
    ])
}
~~~

---

## Thread Considerations

UI 작업은 반드시 main thread에서 수행한다.

~~~swift
DispatchQueue.main.async {
    // UI 업데이트
}
~~~

---

## Security Considerations

- Web에서 전달된 데이터는 반드시 검증한다
- payload 타입 체크 수행
- 위험한 JavaScript 실행 방지

---

## Key Points

- WKScriptMessageHandler를 통해 메시지 수신
- action 기반으로 Native 기능 분기
- evaluateJavaScript를 통해 Web으로 응답 전달
- Split UI로 디버깅 환경 구성

---

## Related Pages

- [[Architecture]]
- [[Bridge Design]]
- [[Communication Protocol]]
- [[Web Implementation]]
- [[Troubleshooting]]