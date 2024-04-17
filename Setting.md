## Setting 
---
## 0.spring-initializr로 설정하기 
[spring-initializr](https://start.spring.io/)
* java 17 , springboot 3.1.10 , Dependencies에 Lombok, SpringWeb, Thymeleaf 추가

<img width="800" alt="스크린샷 2024-04-17 오후 1 44 05" src="https://github.com/firsthandcraft/SpringBoot_Toy_Project/assets/97497153/42515f46-9f16-42d1-9262-bf2fd81e23ae">

## 1.압축을 풀어놓은 폴더에서 build.gradle 파일 선택 후 open 클릭
* Open as Project 클릭 후 다른 창이 출력되면 Trust Project 클릭 하면 작업창이 열림

<img width="652" alt="스크린샷 2024-04-17 오후 1 45 12" src="https://github.com/firsthandcraft/SpringBoot_Toy_Project/assets/97497153/b9756143-657b-4ec1-b776-faea9b9c32c2">

## 2. 실행하기

### 2-1. 예외)  git 으로 가져왔을 경우

- build 폴더와 , .gradle 폴더가 없다. 
* 폴더의 오른쪽 버튼 open Modul settings - Project -language level 바꾸기
<img width="1026" alt="스크린샷 2024-04-17 오후 2 35 45" src="https://github.com/firsthandcraft/SpringBoot_Toy_Project/assets/97497153/091303a9-2783-40cc-b692-7b9659bc7b1b">

#### 2-1-1) gradle파일 run 하면 .gradle 생김
* 내 프로젝트를 Gradle 프로젝트로 인식시키기 (Import Gradle Project) 


#### 2-1-2) build - BuildProject 하면 build폴더 생김
<img width="386" alt="스크린샷 2024-04-17 오후 2 51 12" src="https://github.com/firsthandcraft/SpringBoot_Toy_Project/assets/97497153/a3cd1f22-cb90-486b-8635-59816c972c81">

#### 2-1-3) build폴더 안생길때 gradle 창으로 확인후 다시 build - BuildProject 하면 build폴더 생김
<img width="468" alt="스크린샷 2024-04-17 오후 3 25 16" src="https://github.com/firsthandcraft/SpringBoot_Toy_Project/assets/97497153/222179ee-37f3-4ed7-ba3b-ab37b0e4edcc">

### 2-2. run
왼쪽 상단창에 Edit-Configurations... - addnew -springboot -

<img width="429" alt="스크린샷 2024-04-17 오후 1 46 13" src="https://github.com/firsthandcraft/SpringBoot_Toy_Project/assets/97497153/7b0a412c-f211-4b38-a50e-6bfa4d4b634d">

NAME 입력하고 , build and run에서 -cp는 build 폴더 있음 저절로 나옴 , choose springboot class 에는 처음 MemberApplication의 경로를 해야함

<img width="800" alt="스크린샷 2024-04-17 오후 1 37 49" src="https://github.com/firsthandcraft/SpringBoot_Toy_Project/assets/97497153/e98d1b8b-8716-43d6-8d4d-1b8a345932e2">

* 참고 open moduls settings 내용

<img width="1016" alt="스크린샷 2024-04-17 오후 2 15 11" src="https://github.com/firsthandcraft/SpringBoot_Toy_Project/assets/97497153/922e4300-c7c9-4b8f-b441-5ff4b67df266">

### 2-3 port 변경
applicationproperties 에서 server.port=8083으로