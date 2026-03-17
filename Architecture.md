# 🏗 Architecture

## 📊 System Structure

(이미지 추가)

## 🔄 Flow

Web → Native → Web 구조로 동작합니다.

1. Web에서 메시지 전송
2. WKWebView에서 수신
3. Native 로직 처리
4. 결과를 Web으로 반환

## 📦 Components

- Web (React)
- WKWebView
- Native Bridge Handler