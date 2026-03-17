# 📘 Overview

## 🎯 Purpose

이 프로젝트는 iOS Native와 WebView 간의 양방향 통신 구조를 구현하기 위해 제작되었습니다.

## ❗ Problem

- WebView에서 Native 기능 접근 어려움
- Native ↔ Web 데이터 동기화 문제
- 일관된 메시지 구조 부재

## 💡 Solution

- Message 기반 브릿지 설계
- Request / Response 구조 정의
- Event 기반 통신 지원

## 🧩 Key Features

- Native → Web 메시지 전달
- Web → Native 기능 호출
- Storage Sync
- UI Control (Toast 등)