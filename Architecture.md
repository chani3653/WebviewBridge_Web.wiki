# 🏗 Architecture

## Overview

이 프로젝트는 iOS Native 환경에서 WebView를 활용하여  
Web ↔ Native 간 양방향 통신을 검증하기 위한 브릿지 테스트용 애플리케이션이다.

Web은 개발 서버에서 로드되며,  
Native와의 통신은 WKWebView 기반의 메시지 브릿지를 통해 수행된다.

본 프로젝트는 단순 기능 구현이 아니라,  
브릿지 구조 설계 및 메시지 흐름 검증을 목표로 한다.

---

## System Composition

프로젝트는 3개의 계층으로 구성된다.

| Layer | Description |
|------|-------------|
| Web Layer | React 기반 UI, 브릿지 요청 생성 |
| Bridge Layer | Web ↔ Native 메시지 전달 및 라우팅 |
| Native Layer | iOS 기능 수행 및 UI 제어 |

---

## High-Level Architecture

~~~text
+--------------------------------------------------+
|                  iOS Application                 |
|                                                  |
|  +--------------------------------------------+  |
|  |               Native Layer                 |  |
|  |--------------------------------------------|  |
|  | - TableView (로그 / 상태 확인)                |  |
|  | - Native 기능 실행 (Toast, Storage 등)        |  |
|  +------------------------▲-------------------+  |
|                           |                      |
|                           | Response / Event     |
|                           |                      |
|  +------------------------▼-------------------+  |
|  |               Bridge Layer                 |  |
|  |--------------------------------------------|  |
|  | - WKScriptMessageHandler                   |  |
|  | - Message Parser                           |  |
|  | - Action Router                            |  |
|  +------------------------▲-------------------+  |
|                           |                      |
|                           | Request              |
|                           |                      |
|  +------------------------▼-------------------+  |
|  |                 Web Layer                  |  |
|  |--------------------------------------------|  |
|  | - React UI (Dev Server Load)               |  |
|  | - Bridge Wrapper                           |  |
|  | - Request State Management                 |  |
|  +--------------------------------------------+  |
|                                                  |
+--------------------------------------------------+
~~~

---

## UI Architecture (Split View)

본 애플리케이션은 Web과 Native를 동시에 확인하기 위해  
Split View 구조로 설계되었다.

| 영역 | 역할 |
|------|------|
| WebView | Web UI 렌더링 및 브릿지 요청 생성 |
| Native TableView | 메시지 로그 및 상태 확인 |

이 구조를 통해 다음이 가능하다.

- Web 요청 → Native 처리 흐름을 실시간 확인
- Response / Event 디버깅
- 메시지 구조 검증

---

## Layer Responsibilities

### Web Layer

- 사용자 인터페이스 렌더링
- 브릿지 요청 생성
- Native 응답 처리
- 요청 상태 관리 (pending / resolve)

---

### Bridge Layer

- Web 메시지 수신 (`postMessage`)
- 메시지 파싱 및 검증
- action 기반 라우팅
- response / event 생성

---

### Native Layer

- Native 기능 실행
- iOS API 호출
- 결과 반환
- 로그 기록 (TableView 표시)

---

## Request Flow

| Step | Description |
|------|-------------|
| 1 | Web UI에서 사용자 액션 발생 |
| 2 | Bridge Wrapper에서 request 생성 |
| 3 | `window.webkit.messageHandlers.bridge.postMessage()` 호출 |
| 4 | WKScriptMessageHandler에서 메시지 수신 |
| 5 | Bridge Router에서 action 분기 |
| 6 | Native 기능 실행 |
| 7 | response 메시지 생성 |
| 8 | Web으로 결과 전달 |
| 9 | Web에서 pending 요청 해제 및 UI 갱신 |

---

## Event Flow

| Step | Description |
|------|-------------|
| 1 | Native에서 이벤트 발생 |
| 2 | Bridge Layer에서 event 메시지 생성 |
| 3 | WebView에 JavaScript 실행 |
| 4 | Web에서 이벤트 수신 |
| 5 | 상태 및 UI 갱신 |

---

## Development Environment

| 항목 | 설명 |
|------|------|
| Web Source | Development Server |
| Load 방식 | URL 기반 로드 |
| 목적 | 실시간 테스트 및 디버깅 |

---

## Component Relationship

| Component | Responsibility | Depends On |
|----------|----------------|------------|
| Web UI | 사용자 인터페이스 | Bridge Wrapper |
| Bridge Wrapper | 요청 생성 및 응답 처리 | WebKit |
| WebKit Bridge | Native 전달 | WKWebView |
| Message Handler | 메시지 수신 | Bridge Router |
| Bridge Router | action 분기 처리 | Native Handler |
| Native Handler | 기능 수행 | iOS API |

---

## Design Principles

### Message-Driven Communication
Web과 Native는 메시지 기반으로 통신한다.

### Separation of Concerns
UI, 통신, 기능을 계층별로 분리한다.

### Action-Based Routing
모든 요청은 action 단위로 처리된다.

### Debuggable Structure
Split View 구조로 메시지 흐름을 시각적으로 확인할 수 있다.

### Extensibility
action 추가만으로 기능 확장이 가능하다.

---

## Directory Perspective

~~~text
Project Root
├── Web
│   ├── Pages
│   ├── Components
│   ├── Bridge
│   └── Utils
└── iOS
    ├── ViewController
    ├── Bridge
    ├── Models
    └── NativeActions
~~~

---

## Why This Architecture

- Web과 Native의 결합도를 낮춘다
- 브릿지 로직을 독립적으로 관리한다
- 디버깅과 테스트를 용이하게 한다
- 기능 확장을 최소 수정으로 가능하게 한다

---

## Related Pages

- [[Bridge Design]]
- [[Communication Protocol]]
- [[iOS Implementation]]
- [[Web Implementation]]
- [[Troubleshooting]]