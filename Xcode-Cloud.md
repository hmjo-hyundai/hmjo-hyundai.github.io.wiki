# Extend Your Xcode Cloud Workflows (WWDC24)

##  @ [Xcode Cloud](https://developer.apple.com/kr/xcode-cloud/) ?
	•	Apple이 직접 제공하는 CI/CD 서비스
	•	Git 저장소에 커밋, PR 등을 트리거로 빌드/테스트/배포 자동화 가능
	•	App Store Connect와 완전 통합
	•	macOS 및 Xcode 최신 버전 지원
	•	iOS, macOS, watchOS, tvOS 앱 모두 지원


## 워크플로우 구성 요소 자세히 보기

### 1. Environment (환경 설정)
	•	빌드 환경을 구성하는 기본 요소
	•	Xcode 및 macOS 버전 지정 가능
	•	환경 변수(예: BUILD_CONFIGURATION=Debug)를 추가해 조건별 빌드 분기 가능

  environment:
    xcode-version: 15.3
    macos-version: 13
    environment-variables:
      BUILD_CONFIGURATION: Release


### 2. Start Conditions (시작 조건)
	•	어떤 조건에서 워크플로우를 실행할지를 정의
	•	Git 기반 이벤트: branch push, PR, tag 등
	•	예약 트리거도 가능: cron 형식으로 스케줄 설정

  start-condition:
    branch: main
    schedule:
      - day: monday
        time: "18:00"



### 3. Build Actions (빌드 작업)
	•	실행할 빌드 단계 정의
	•	테스트 수행, 아카이브 생성 등

  actions:
    - type: test
    - type: archive



### 4. Post Actions (후속 작업)
	•	빌드가 성공한 후 실행할 작업 정의
	•	예: TestFlight 배포, 사용자 정의 shell script 실행, Slack 알림 등

  post-actions:
    - type: deploy
      destination: testflight
    - type: script
      script: ./upload-symbols.sh



## 확장 기능 설명

### Custom Scripts (사용자 정의 스크립트)
	•	빌드 전/후로 Shell Script 실행 가능
	•	API 키 삽입, Info.plist 수정, dSYM 업로드 등 자동화 처리 가능

#!/bin/bash
export SENTRY_AUTH_TOKEN=xxx
./upload-symbols.sh

### Webhooks
	•	워크플로우 상태(시작, 성공, 실패 등)를 외부 서비스로 전송
	•	Slack, Discord, Jenkins, GitHub Actions 연동 시 유용

{
  "event": "workflowCompleted",
  "status": "success",
  "workflow": "Build and Deploy"
}

### App Store Connect API
	•	App Store Connect의 배포/메타데이터 관리 기능 자동화
	•	TestFlight 빌드 배포, External tester 초대, Beta 정보 변경 가능


## 최적화 전략

### 병렬 테스트 실행
	•	여러 시뮬레이터에서 테스트를 병렬로 수행 → 빌드 시간 단축

### 조건부 실행
	•	특정 브랜치에서만 빌드, 주말에는 실행 안 함 등의 조건

### 팀 내 공유
	•	동일 워크플로우를 여러 팀원이 공유 및 재사용


## 예제 워크플로우 YAML

name: Production Deploy
trigger:
  branch: main
  schedule:
    - weekday: monday
      time: "18:00"
actions:
  - type: test
  - type: build
  - type: archive
  - type: script
    script: ./upload-symbols.sh
  - type: deploy
    destination: testflight


## 다른 CI/CD와의 비교

| 항목  | Xcode Cloud  | Bitrise  |  GitHub Actions | 
| ---  | ---          |---       |---              |
| Apple 통합 | App Store Connect 완전 통합 | 별도 설정 필요 | X |
| 비용 | Apple 계정 포함 | 사용량 기반 유료 | 무료 플랜 제한 있음 |
| 커스터마이징 | 스크립트/웹훅 가능 | 매우 유연함 | 매우 유연함 |
| 사용 편의성 | GUI 설정 쉬움 | 중간 | 중간~고급 |



## 참고 자료
	•	WWDC24 세션 영상
	•	Xcode Cloud 공식 문서
	•	WWDCNotes 요약



## 중요한 가격...
![image](https://github.com/user-attachments/assets/370882e7-4af0-4d21-8fbe-376ef34d78fc)

![image](https://github.com/user-attachments/assets/5cb49a02-8e01-4aa5-9aa4-12dd8f0ab244)


## 다른 후기들

Xcode Cloud + Firebase 사용 가능함.
스냅샷 테스트 가능!
GUI 환경이라 좋음
슬랙 웹훅 지원 (특별한 장점은 아님)