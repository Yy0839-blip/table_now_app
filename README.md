# Table Now

Flutter 기반 테이블 예약 앱 프로젝트입니다.

## Overview

앱의 진입 화면을 구성하고, 테마 설정과 앱 초기화를 연결하는 구조를 갖추고 있습니다. 프로젝트에는 Firebase 초기화와 로컬 저장소 초기화 코드가 포함되어 있습니다.

## Tech Stack

- Flutter / Dart
- Firebase Core
- Riverpod — 테마 상태 관리
- GetStorage — 로컬 저장소 초기화

## Project Structure

- `lib/main.dart` — 앱 시작점 및 테마 설정
- `lib/view/` — 화면 구성
- `lib/vm/` — 상태 관리 관련 코드
- `lib/theme/` — 테마 관련 코드
- `lib/core/`, `lib/custom/` — 공통 구성 요소

## Run Locally

Flutter SDK가 설치된 환경에서:

```bash
flutter pub get
flutter run
```

Firebase 설정이 필요한 환경에서는 프로젝트의 Firebase 설정을 확인한 후 실행하세요. 설정 파일이나 인증 정보를 공개 저장소에 추가하지 마세요.

## Status

프로젝트 코드 및 실행 환경을 확인하면서 보완할 수 있는 학습·개발 프로젝트입니다. 기능 완성도와 실제 예약 연동 여부는 별도 검증이 필요합니다.
