# SSU:tudy – Project Details

본 문서는 팀 프로젝트 SSU:tudy의 기획 배경, 기능 구성, 역할 분담, 기술적 선택, 한계 및 배운 점을 정리한 상세 문서입니다.

---

## 1. Project Background

### 문제 인식
- 전공 교재 가격이 높아 학기 초마다 경제적 부담이 큼
- 기존 중고 거래 플랫폼(에브리타임, 당근마켓)은
  - 전공 교재에 특화되어 있지 않음
  - 게시글 형식이 통일되어 있지 않아 검색이 불편
- 교재를 공부하다 생기는 질문을 해결할 수 있는 공간이 분리되어 있음

### 기획 목표
- 전공 교재 거래에 특화된 모바일 앱
- 거래 + 질문 + 학습 기록을 하나의 서비스 흐름으로 통합
- 대학생 사용자를 고려한 UI/UX 설계

---

## 2. Overall System Design

### Application Structure
- Android Application (Java)
- Firebase 기반 Backend
  - 사용자 정보
  - 게시글 / 채팅 데이터
  - 판매글 데이터 관리

### 데이터 흐름 개요
1. 사용자 로그인 / 회원가입
2. Firebase Realtime Database에서 사용자 정보 관리
3. 판매글/게시글/채팅 데이터 실시간 조회 및 갱신
4. UI는 데이터 상태 변화에 따라 동기화

---

## 3. Core Features

### 3.1 Login / User Management
- Firebase Realtime Database를 활용한 사용자 정보 저장
- 로그인 및 회원가입 기능 구현
- 사용자 프로필 정보 관리


### 3.2 Used Book Trading
- 전공 교재 판매글 등록
- 판매 중 / 판매 완료 상태 관리
- 교재 정보 기반 목록 UI 구성
- 판매자와 구매자 간 채팅 연결


### 3.3 Chat
- Firebase Realtime Database 기반 실시간 채팅
- 사용자 간 메시지 송수신 구조 구현
- 거래 맥락에 맞는 채팅 UI 구성


### 3.4 Board (Q&A)
- 질문/답변 형태의 게시판
- 게시글 업로드 및 조회
- 태그 기반 검색 기능 기획 및 구현 시도
- 교재/과목 단위로 질문을 묶는 구조 설계


### 3.5 Study Support (Planning / Partial Implementation)
- To-do 리스트
- 학습 시간 기록
- 공부 시간 시각화(그래프, 캘린더 형태 기획)
- 사용자 프로필과 학습 기록 연계

---

## 4. Challenges & Limitations

- Firebase Storage 이미지 업로드 기능
  - 무료 요금제 제한으로 인해 완성도에 제약 발생
- 태그 기반 추천 알고리즘
  - 기획 대비 구현 난이도가 높아 일부 기능 미완
- 학부 수업 일정상
  - 상용 서비스 수준까지 고도화하지는 못함

---

## 5. What I Learned

- UI는 단순한 화면 배치가 아니라 **데이터 구조와 함께 설계되어야 함**
- 실시간 데이터 기반 기능(채팅/게시판)의 구조적 복잡성
- Firebase를 활용한 빠른 프로토타이핑 경험
- 팀 프로젝트에서 역할 분담과 통합의 중요성
- 서비스 구현 시 기술 외적인 제약(비용, 정책)의 현실성