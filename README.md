# SSU:tudy

대학생을 위한 중고 전공서적 거래 + 학습 보조 Android 앱 팀 프로젝트입니다.

전공 교재 거래, 질문 게시판, 채팅, To-do/학습 기록 기능을 하나의 앱 안에서 제공하는 것을 목표로 했고, 저는 팀에서 **Firebase 기반 데이터 흐름과 서버 연동**을 중심으로 담당했습니다.

## Overview

| Item | Description |
| --- | --- |
| Project | SSU:tudy |
| Type | Android application |
| Course | 사용자 인터페이스 및 실습 |
| Team | 3 members |
| My Role | Firebase Realtime Database, login/user data flow, board/chat data handling |
| Status | Course project / completed prototype |

## Problem

대학생이 전공 교재를 중고로 거래할 때 기존 플랫폼은 전공/과목 맥락이 약하고, 교재 관련 질문이나 학습 기록은 별도 서비스로 흩어지는 문제가 있습니다.

SSU:tudy는 다음 흐름을 하나의 모바일 앱으로 묶는 것을 목표로 했습니다.

- 전공 교재 판매글 등록과 탐색
- 판매자/구매자 간 채팅
- 교재나 수업 관련 질문 게시판
- To-do와 학습 시간 기록
- 사용자 프로필과 활동 기록

## My Role

UI 수업 프로젝트였지만, 저는 팀 내에서 화면 자체보다 **데이터 구조와 Firebase 연동**을 주로 담당했습니다.

구현/시도한 내용:

- Firebase Authentication 기반 로그인 흐름
- Firebase Realtime Database 기반 사용자 정보 저장/조회
- 게시판 글 업로드와 조회 데이터 흐름
- 댓글/답변 데이터 구조 설계
- 거래 채팅 데이터 송수신 구조 구현
- 판매글/사용자 정보와 화면 상태 연결
- U-SAINT 기반 시간표 연동 및 크롤링 기능 시도
- Firebase Storage 이미지 업로드 검토

## Features

| Feature | Description |
| --- | --- |
| Login / Signup | Firebase 기반 사용자 인증과 사용자 정보 저장 |
| Used Book Trading | 전공 교재 판매글 등록, 판매 목록, 상세 정보 화면 |
| Chat | 교재 거래 맥락의 사용자 간 실시간 메시지 송수신 |
| Board / Q&A | 질문글, 답변, 태그 기반 탐색 흐름 |
| Study Support | To-do list, 학습 시간 기록, 캘린더/프로필 연계 |
| Profile | 작성글, 판매 목록, 학습 기록, 관심 태그 관리 |

## Data Flow

```text
Android UI
  -> Firebase Authentication
  -> Firebase Realtime Database
      -> UserInfo
      -> BookInfo
      -> PostInfo / comments
      -> Message
      -> TimeInfo
  -> UI state update
```

Firebase를 사용하면서 화면 이벤트와 데이터 변경이 어떻게 연결되는지, 실시간 데이터 기반 기능에서 데이터 구조가 UI 복잡도에 어떤 영향을 주는지 경험했습니다.

## Repository Structure

```text
user-interface-practice/
├── docs/
│   ├── DETAILS.md
│   └── screenshots/
├── src/
│   ├── app/
│   │   ├── google-services.json.example
│   │   └── src/main/
│   │       ├── java/com/example/ssuwap/
│   │       │   ├── data/
│   │       │   ├── ui/
│   │       │   └── nono/
│   │       └── res/
│   ├── build.gradle.kts
│   └── settings.gradle.kts
└── README.md
```

## Tech Stack

| Category | Stack |
| --- | --- |
| Language | Java |
| Platform | Android |
| Backend / Data | Firebase Authentication, Firebase Realtime Database |
| Storage | Firebase Storage |
| UI | Android XML Layout, ViewBinding, Material Components |
| Libraries | Glide, CameraX, ML Kit Barcode Scanning, MPAndroidChart |
| Build | Gradle Kotlin DSL |

## Screens

프로젝트 화면은 [docs/screenshots](docs/screenshots)에서 확인할 수 있습니다.

주요 화면:

- Login / Signup
- Book main / selling list / book detail / upload
- Chat
- Board / answer
- To-do list
- Profile

## Security Note

실제 Firebase 설정 파일인 `google-services.json`은 공개 레포에 포함하지 않습니다.

로컬에서 실행하려면 Firebase Console에서 Android 앱을 등록한 뒤, 발급받은 `google-services.json`을 `src/app/google-services.json` 위치에 추가해야 합니다. 레포에는 구조 확인용 `google-services.json.example`만 포함했습니다.

## What I Learned

- UI는 화면 배치뿐 아니라 데이터 구조와 함께 설계해야 함
- Firebase Realtime Database는 빠른 프로토타이핑에는 유리하지만, 데이터 경로 설계가 중요함
- 채팅/게시판처럼 상태가 공유되는 기능은 읽기/쓰기 경로를 명확히 나누어야 함
- 이미지 업로드, Storage 정책, 요금제 같은 외부 제약도 구현 범위에 영향을 줌
- 팀 프로젝트에서는 역할 분담뿐 아니라 기능 통합 방식이 중요함

## Documents

- [Project Details](docs/DETAILS.md)
- [Screenshots](docs/screenshots)
