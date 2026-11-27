# AWS 리소스 정리 체크리스트

- 리전: 서울 `ap-northeast-2`
- 확인일: 2026-11-27
- 대상: 과제용 `B3-1` 리소스. 기존 기본 VPC는 유지.

## 필수 정리

- [x] EC2 인스턴스 `i-0cd25f5c0db0943f9`: 종료됨 확인
- [x] EBS 볼륨: 서울 리전 대시보드에서 볼륨 0개 확인
- [x] Elastic IP: 서울 리전에서 할당된 주소 0개 확인
- [x] Internet Gateway `igw-024ef97636b9d1464`: 삭제 성공 확인
- [x] VPC `vpc-0c1e168c5bab73d3d`: 삭제 성공 확인

## 관련 네트워크 구성 정리

- [x] 서브넷 `subnet-01068cd7b358ee5f2`: 삭제 성공 확인
- [x] 라우팅 테이블 `rtb-073d5e5aaa2359857`: 삭제 성공 확인
- [x] 보안 그룹 `sg-0bdbc0231c10b9fac`: 삭제 성공 확인
- [x] NAT Gateway: 서울 리전 목록 0개 확인
- [x] ELB/ALB: 실습 중 생성하지 않음 (사용자 확인)
- [x] RDS: 실습 중 생성하지 않음 (사용자 확인)

## 정리 완료 근거

- AWS VPC 콘솔에서 `B3-1` VPC와 보안 그룹, Internet Gateway, 서브넷, 라우팅 테이블 4개를 함께 삭제했다는 성공 메시지 확인.
- 서울 리전에서 기본 VPC 1개는 유지됨을 확인.
- 키 페어 `B3-1`과 IAM 사용자 `B3-1-user`는 승인된 삭제 대상이 아니므로 유지.

## 선택 사항

- Billing 화면 ![리소스 목록 또는 Billing 화면 스크린샷 저장](billing-screenshot.png)
