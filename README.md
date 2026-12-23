# 김선재

2026학년도 2학기에 만든 프로젝트를 정리했습니다.

## 대표 프로젝트: 강의실 예약 관리 시스템

학생·교직원이 강의실을 1시간 단위로 신청하면 담당자가 승인하고, 누구나 로그인 없이 이용 현황을 볼 수 있는 웹서비스입니다.

![공개 대시보드](images/dashboard.jpg)

- **코드:** https://github.com/sjlys0205/26_02_webPractice_Final
- **배포:** http://s.jedutools.io:43241
- **보고서:** [report.pdf](https://github.com/sjlys0205/26_02_webPractice_Final/blob/main/docs/report.pdf)

### 주요 기능

- 날짜별 강의실 × 교시 공개 대시보드
- 예약 신청·수정·취소, 담당자 승인·거절, 겹치는 신청 자동 거절
- 스터디룸·세미나실 체크인, 미체크인 시 예약부도 자동 처리
- 이용규칙 위반 기록과 누적 제재
- 학생·교직원·담당자·관리자 역할별 권한

![겹치는 신청 자동 거절](images/auto-reject.jpg)

### 사용 기술

Node.js 24, Express 5, SQLite(`node:sqlite`), JWT, Vue 3, JCloud(Ubuntu, systemd)

### 역할과 기여

개인 프로젝트입니다.

- 문제 정의, 예약·체크인·제재 정책 결정
- Claude Code에 요구사항을 지시하고, 작성된 코드 초안을 검토·수정
- 자동화 테스트 71개로 검증 (서버 2개의 동시 승인 테스트 포함)
- JCloud 배포와 운영, 배포 서버에서 역할별 시나리오 확인

### 실행 방법

Node.js 24가 필요합니다.

```sh
git clone https://github.com/sjlys0205/26_02_webPractice_Final.git
cd 26_02_webPractice_Final
npm ci
npm start    # http://127.0.0.1:3000
npm test
```

## 다른 프로젝트

| 프로젝트 | 내용 | 기술 |
|---|---|---|
| TCP 사물함 관리 시스템 (비공개, 2인 팀) | 서버 담당. fork 기반 다중 접속, 레코드 잠금, 동시 사용 제어 구현 | C, Linux, 소켓 |
| [신청 승인 서비스](https://github.com/sjlys0205/26_02_homework_transaction) | 제공된 시작 코드에 신청·승인·승인 취소·자동 승급 규칙과 트랜잭션을 구현 | Node.js, Express, SQLite |
| [스터디 Q&A 게시판](https://github.com/sjlys0205/26_02_homework_login) | 제공된 시작 코드에 JWT 로그인과 작성자 권한 검사를 구현 | Vue 3, Express |
| [게시판 검색·페이지네이션 개선](https://github.com/sjlys0205/26_02_webPractice02) | 정렬·검색 입력 오류, 오래된 응답, URL 상태 복원 문제 수정 | Express, JavaScript |
| [아이템 REST API](https://github.com/sjlys0205/26_02_webPractice01) | CRUD API 8개, 공통 응답 형식과 예외 처리 | Java, Spring Boot |
| [Docker 실습](https://github.com/sjlys0205/26_02_webPractice03-Docker) | Nginx 이미지 빌드와 버전별 컨테이너 비교 | Docker |
