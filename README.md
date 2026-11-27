# 기능 요구사항 체크리스트

## 1. 네트워크 구성

- [x] VPC 1개 생성
- [x] Public Subnet 1개 생성
- [x] Internet Gateway를 VPC에 연결
- [x] Public Subnet의 Route Table에 `0.0.0.0/0 → Internet Gateway` 경로 설정
- [x] Public Subnet의 인스턴스에서 인터넷으로 아웃바운드 통신 확인
  - 예: `curl https://example.com` 성공

## 2. EC2 및 웹 서버 배포

- [x] Public Subnet에 EC2 인스턴스 1대 생성
- [x] SSH로 EC2 인스턴스에 접속
- [x] Nginx 등의 웹 서버 설치 및 실행
- [x] EC2 내부에서 `curl http://localhost` 요청 시 HTTP 200 응답 확인

## 3. 접근 제어: Security Group

- [x] 인바운드는 필요한 포트만 허용
- [x] HTTP 80번 포트는 `0.0.0.0/0`에서 접근 허용
- [x] SSH 22번 포트는 개인 IP 또는 지정된 IP 대역에서만 접근 허용
- [x] `0.0.0.0/0`에 전체 포트 `0–65535`를 허용하는 규칙을 만들지 않음

## 4. 권한 관리: IAM 최소 권한

- [x] 실습용 IAM 사용자 또는 역할 1개 사용
- [x] EC2, VPC, Security Group 구성에 필요한 범위로 권한 제한
- [x] 실습과 무관한 서비스 권한은 부여하지 않음
- [x] `AdministratorAccess`를 부여하지 않음

## 5. 외부 접속 검증

- [x] 다음 두 방법 중 **하나**를 선택해 외부 접속 확인
  - **A:** 브라우저에서 `http://<퍼블릭IP>` 접속 시 페이지가 정상 표시됨
  - **B:** `GET http://<퍼블릭IP>/health` 호출 시 HTTP 200과 고정 응답 확인
- [x] 선택한 방식 A 또는 B를 `README.md`에 명시

## 6. 운영 안정성: 리소스 정리

- [x] 실습 종료 후 생성한 리소스 정리
- [x] 체크리스트에 종료·삭제 완료 근거 기록
- [x] 최소한 다음 리소스의 정리 완료 여부 확인
  - [x] EC2
  - [x] EBS 볼륨
  - [x] Elastic IP
  - [x] Internet Gateway
  - [x] VPC

# 제출 기록

## 외부 접속 검증

- 검증 방식: A. 브라우저 접속
- 접속 URL: http://13.209.26.246
- 결과: 웹 페이지 정상 표시
- 스크린샷: ![브라우저에서 EC2 웹 서버에 접속한 결과](docs/external-access.png)
