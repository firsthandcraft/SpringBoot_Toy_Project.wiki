# JPA
스프링 부트는 JPA(Java Persistence API)를 사용하여 데이터베이스를 관리한다. 

ORM(Object Relational Mapping)은 데이터베이스의 테이블을 자바 클래스로 만들어 관리할 수있다. 
스프링 부트는 JPA를 ORM(Object-Relational Mapping) 기술의 표준으로 사용한다.


## 01. 설치
build.gradle에 
```
dependencies {
	...
	implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
        runtimeOnly 'mysql:mysql-connector-java:8.0.32'
	...
}
```
* implementation이란?
build.gradle 파일에서 작성한 implementation은 필요한 라이브러리 설치를 위해 가장 일반적으로 사용하는 설정이다. implementation은 해당 라이브러리가 변경되더라도 이 라이브러리와 연관된 모든 모듈을 컴파일하지 않고 변경된 내용과 관련이 있는 모듈만 컴파일하므로 프로젝트를 리빌드(rebuild)하는 속도가 빠르다.

application.properties혹은 yml에 
```
일단 mysql연결
#database
spring:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver 
    #spring.datasource.driverClassName: 데이터베이스에 접속할 때 사용하는 드라이버 클래스명이다.
    url: jdbc:mysql://localhost:3306/BoardDb?serverTimezone=Asia/Seoul&characterEncoding=UTF-8
    #spring.datasource.url: 데이터베이스에 접속하기 위한 경로이다.
    username: root
    password: 12345678 
    thymeleaf:
      cache: false

jpa:
  properties:
    hibernate:
      format_sql: true
  open-in-view: false
  show-sql: true
  hibernate:
    ddl-auto: update
#spring.jpa.hibernate.ddl-auto: 엔티티를 기준으로 데이터의 테이블을 생성하는 규칙을 설정한다.



```
* spring.jpa.hibernate.ddl-auto의 규칙
spring.jpa.hibernate.ddl-auto를 update외에 설정값
- none: 엔티티가 변경되더라도 데이터베이스를 변경하지 않는다.
- update: 엔티티의 변경된 부분만 데이터베이스에 적용한다.
- validate: 엔티티와 테이블 간에 차이점이 있는지 검사만 한다.
- create: 스프링 부트 서버를 시작할 때 테이블을 모두 삭제한 후 다시 생성한다.
- create-drop: create와 동일하지만 스프링 부트 서버를 종료할 때에도 테이블을 모두 삭제한다.
개발 환경에서는 보통 update 모드를 사용하고, 운영 환경에서는 none 또는 validate를 주로 사용한다.


## 02. 엔티티사용하기

- 가로줄을 행(row), 로, 세로줄을 열(column)을 모두 컬럼
- 기본키는 (primary key)

BoardEntity라는 파일임
```java
package com.example.demo.entity;

import com.example.demo.dto.BoardDTO;
import jakarta.persistence.*;
import lombok.Getter;
import lombok.Setter;

@Entity // 엔티티로 만들기 위해 Question 클래스에 @Entity 애너테이션을 적용
@Getter
@Setter
//Getter, Setter 메서드를 자동으로 생성하기 위해 롬복(Lombok)의 @Getter와 @Setter 애너테이션을 적용했다.
//원래는 엔티티를 만들 때 Setter 메서드는 사용하지 않는다
//일반적으로 엔티티를 만들 때에는 Setter 메서드를 사용하지 않기를 권한다. 왜냐하면 엔티티는 데이터베이스와 바로 연결되므로 데이터를 자유롭게 변경할 수 있는 Setter 메서드를 허용하는 것이 안전하지 않다고 판단.
@Table(name = "board_table")
public class BoardEntity extends BaseEntity{
//BaseEntity를 쓰고 상속도 가능함
    @Id
//@Id 애너테이션
// id 속성을 기본키로 지정

    @GeneratedValue(strategy = GenerationType.IDENTITY)
//@GeneratedValue 애너테이션
//strategy = GenerationType.IDENTITY는 고유한 번호를 생성하는 방법을 지정하는 부분
//GenerationType.IDENTITY는 해당 속성만 별도로 번호가 차례대로 늘어나도록 할 때 사용한다.
    private Long id;

    @Column(length = 20, nullable = false)
//@Column 애너테이션

    private String boardWriter;

    @Column// 크기 255, null 가능
    private String boardPass;

     @Column(columnDefinition = "TEXT")
//columnDefinition = "TEXT"는 말 그대로 ‘텍스트’를 열 데이터로 넣을 수 있음을 의미하고, 글자 수를 제한할 수 없는 경우에 사용
    private String boardTitle;

    @Column(length = 500)
//length는 열의 길이를 설정할 때 사용하고(여기서는 열의 길이를 200으로 정했다.)
    private String BoardContents;

    @Column
    private int boardHits;

    public  static  BoardEntity toSaveEntity(BoardDTO boardDTO){
        BoardEntity boardEntity = new BoardEntity();
        boardEntity.setBoardWriter(boardDTO.getBoardWriter());
        boardEntity.setBoardPass(boardDTO.getBoardPass());
        boardEntity.setBoardTitle(boardDTO.getBoardTitle());
        boardEntity.setBoardContents(boardDTO.getBoardContents());
        boardEntity.setBoardHits(0);
        return boardEntity;
    }

    public static BoardEntity toUpdateEntity(BoardDTO boardDTO) {

        BoardEntity boardEntity = new BoardEntity();
        boardEntity.setId(boardDTO.getId());
        boardEntity.setBoardWriter(boardDTO.getBoardWriter());
        boardEntity.setBoardPass(boardDTO.getBoardPass());
        boardEntity.setBoardTitle(boardDTO.getBoardTitle());
        boardEntity.setBoardContents(boardDTO.getBoardContents());
        boardEntity.setBoardHits(boardDTO.getBoardHits());
        return boardEntity;
    }
}

```

BaseEntity
```java
package com.example.demo.entity;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.Setter;
import org.hibernate.annotations.CreationTimestamp;
import org.hibernate.annotations.UpdateTimestamp;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;

import java.time.LocalDateTime;

@MappedSuperclass //매핑정보만 상속받는 Superclass라는 의미
@EntityListeners(AuditingEntityListener.class)
//@EntityListeners 엔티티의 변화를 감지하고 데이블의 데이터를 조작하는 일
@Getter
public class BaseEntity {
    @CreationTimestamp //생성시 시간을 만들어줌
    @Column(updatable = false) //수정시 관여안함
    private LocalDateTime createdTime;

    @UpdateTimestamp
    @Column(insertable = false) // 입력시 관여안함
    private LocalDateTime updatedTime;

}

```

그외 + 에너테이션
//@ManyToOne 
 답변은 Many(많은 것)가 되고 질문은 One(하나)이 된다. 즉, @ManyToOne 애너테이션을 사용하면 N:1 관계를 나타낼 수 있다.
@ManyToOne은 부모 자식 관계를 갖는 구조에서 사용한다. 여기서 부모는 Question, 자식은 Answer라고 할 수 있다.

```java
package com.mysite.sbb; 

import java.time.LocalDateTime; 

import jakarta.persistence.Column; 
import jakarta.persistence.Entity; 
import jakarta.persistence.GeneratedValue; 
import jakarta.persistence.GenerationType; 
import jakarta.persistence.Id; 
import jakarta.persistence.ManyToOne;
import lombok.Getter; 
import lombok.Setter; 

@Getter 
@Setter 
@Entity 
public class Answer { 
    @Id 
    @GeneratedValue(strategy = GenerationType.IDENTITY) 
    private Integer id;

    @Column(columnDefinition = "TEXT") 
    private String content; 

    private LocalDateTime createDate; 

    @ManyToOne 
    private Question question; 
}

```

@OneToMany
```java
package com.mysite.sbb; 

import java.time.LocalDateTime; 
import java.util.List; 

import jakarta.persistence.CascadeType; 
import jakarta.persistence.Column; 
import jakarta.persistence.Entity; 
import jakarta.persistence.GeneratedValue; 
import jakarta.persistence.GenerationType; 
import jakarta.persistence.Id; 
import jakarta.persistence.OneToMany; 

import lombok.Getter; 
import lombok.Setter; 

@Getter 
@Setter 
@Entity 
public class Question { 
    @Id 
    @GeneratedValue(strategy = GenerationType.IDENTITY) 
    private Integer id; 

    @Column(length = 200) 
    private String subject; 

    @Column(columnDefinition = "TEXT") 
    private String content; 

    private LocalDateTime createDate; 

    @OneToMany(mappedBy = "question", cascade = CascadeType.REMOVE) 
//cascade = CascadeType.REMOVE 질문을 삭제하면 그에 달린 답변들도 모두 삭제되도록
https://www.baeldung.com/jpa-cascade-types
// @OneToMany 애너테이션에 사용된 mappedBy는 참조 엔티티의 속성명을 정의한다
//Answer 엔티티에서 Question 엔티티를 참조한 속성인 question을 mappedBy에 전달해야 한다.
    private List<Answer> answerList; 
}

```

## 03. 레포지토리 
엔티티만으로는 테이블의 데이터를 저장, 조회, 수정, 삭제 등을 할 수 없다.
데이터를 관리하려면 데이터베이스와 연동하는 JPA 리포지터리가 반드시 필요하다.

java - Interface 제작하기 
```java
package com.mysite.sbb;

import org.springframework.data.jpa.repository.JpaRepository;

public interface QuestionRepository extends JpaRepository<Question, Integer> {
//JpaRepository는 JPA가 제공하는 인터페이스 중 하나로 CRUD 작업을 처리하는 메서드들을 이미 내장

}

```

### 03-01) JUnit 설치하기
