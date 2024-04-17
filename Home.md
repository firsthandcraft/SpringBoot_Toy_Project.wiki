# 스프링 부트 미니 프로젝트
## 설치법과 공부 내용에 관하여

#### 실행 환경 
* MacBook Pro 14 (m2) Ventura13.5 (Mysql 관련 설치문제로 인해 기입) 
* MySQL 8.0
<img width="200" alt="스크린샷 2024-04-17 오후 1 25 54" src="https://github.com/firsthandcraft/SpringBoot_Toy_Project/assets/97497153/4694c828-c9c8-4e86-b986-8b4fa10ece55">

* IntelliJ
<img width="200" alt="스크린샷 2024-04-17 오후 1 26 53" src="https://github.com/firsthandcraft/SpringBoot_Toy_Project/assets/97497153/500ae599-8a49-450e-a51f-0c5ab10e0e29">

IntelliJ  로 시작하기
---
### Git Clone




설치
1. https://start.spring.io/


기획
---
- 중고거래 사이트 이용자에게 각종 중고물품의 관련 정보를 업로드 하고

  중개 플랫폼을 활용함으로써 원하는 물품을 거래할 수 있게 구현 
- 링크 주소 참고 : [___ProtoType___](https://ovenapp.io/view/13BY4Qal4SIcxWWFthfgSUuKNDYQFX8W/02wYI)

프로젝트 주요 기능
---
- 회원가입 및 로그인
- 아이디 중복 체크, 비밀번호 암호화, 회원정보 탈퇴 등 회원가입 및 로그인 관련된 기타 기능 추가
- 구매자 및 판매자 매칭
- 물품 카테고리에 따른 검색 기능 개발
- 판매자 물품에 대한 주소를 등록 후 근처 구매자에게 추천 해주도록 시스템 개발
- 판매자 후기 점수에 따라 추천
- 구매자/판매자 거래내역 구축
- VIP 판매 물품의 공지 안내 시스템 구축
- 구매자/판매자 채팅 시스템 구축

사용 기술
---
- Spring Boot, Maven, Mybatis, Mysql, Redis, Java8

기술적인 집중 요소
---
- 객체지향의 기본 원리와 spring의 IOC/DI , AOP, ASP 활용과  의미 있는 코드 작성
- 라이브러리 및 기능 추가 시 이유있는 선택과 사용 목적 고려

USECASE
---
- 판매자
  - 판매자는 중고상품 판매를 위해 물건을 등록, 수정, 삭제 할 수 있다.
- 구매자
  - 구매자는 중고상품조회 및 상품구매를 위해 회원가입, 회원수정, 회원탈퇴를 할 수 있다.
  - 구매자는 어떤 중고상품을 구매할지 보기 위해 (거리순, 가격, 인기순) 등의 옵션으로 상품목록를 카테고리별로 볼 수 있다.
  - 구매자는 카테고리별로 중고상품 비교를 위해 중고상품 목록을 볼 수 있다.
- 관리자
  - 관리자는 회원관리를 위해 구매자/판매자의 상태를 관리 할 수있다. 
  
ERD
---
![UsedMarket_24_20200730_39_51](https://user-images.githubusercontent.com/61732452/88840524-98ed7100-d217-11ea-9b76-8043edc17326.png)