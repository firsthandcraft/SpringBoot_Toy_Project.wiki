# MYSQL 연결

1. mysql 에서 Connection쓰기 

<img width="600" alt="스크린샷 2024-04-18 오후 4 01 14" src="https://github.com/firsthandcraft/SpringBoot_Toy_Project/assets/97497153/eb634d04-b176-437d-9cb1-7a09a0e81de1">

만든 connection 들어가서 코드 실행
```
CREATE SCHEMA `new_schema` ; #스키마 이름쓰기 
#control + enter 는 실행
use 스키마 이름;
```
<img width="640" alt="스크린샷 2024-04-18 오후 4 03 00" src="https://github.com/firsthandcraft/SpringBoot_Toy_Project/assets/97497153/f6596882-5f92-493f-87d6-e83f73899300">

2. springboot 에서 build.gradle에서 
```
dependencies {
	runtimeOnly 'mysql:mysql-connector-java:8.0.32'  # mysql 연결하기 
}
```

3. application.yml 에서 
```
#database연동
spring:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://localhost:3306/스키마이름?serverTimezone=Asia/Seoul&characterEncoding=UTF-8
    username: root # 아이디
    password: 12345678 #비번
    thymeleaf:
      cache: false
```