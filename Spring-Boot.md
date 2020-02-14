(2020.01.22 updates by ji-water) * (eclipse, java v.1.8.0, maven, sts 4.5.0, spring boot 2.2.4)

----

# spring boot project 만들기
## eclipse (maven)
1. eclipse IDE install
2. eclipse marketplace > STS 4.5.0.RELEASE install
    > spring legacy project 생성하려면 add on 추가 설치 필요 (boot project는 skip가능)
3. file > new > other > spring starter project > maven 
4. project dependencies > 필요한 depedency 선택
    > lombok, spring web, jdbc, mysql driver, thymeleaf ...

## eclipse (gradle>
1. eclipse IDE install
2. eclipse marketplace > STS 4.5.0. RELEASE install
3. gradle 설치 (gradle releases > v.4.10.3 complete)
4. gradle 환경설정 (https://lee-mandu.tistory.com/337?category=715433)
*5. lombok 설치 (https://projectlombok.org/download > https://countryxide.tistory.com/16)
 
## IntelliJ
1. 


----
# spring boot - mysql 연동하기
## jdbc
### 1. pom.xml
 - jdbc

```java
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-data-jdbc</artifactId>
</dependency>
```
 - mysql

```java
<dependency>
	<groupId>mysql</groupId>
	<artifactId>mysql-connector-java</artifactId>
	<scope>runtime</scope>
</dependency>
```

### 2. application.properties
```java
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.url=jdbc:mysql://localhost:3306/****?serverTimezone=UTC&characterEncoding=UTF-8
spring.datasource.username=****
spring.datasource.password=****
```

### 3. controller
```java
@Autowired
private DataSource dataSource;
@Autowired
JdbcTemplate jdbcTemplate;

try(Connection conn = dataSource.getConnection()){
    //select
    String q0 = "select * from table;";
    PreparedStatement pstml = (PreparedStatement) conn.prepareStatement(q0);
    ResultSet rs = pstml.executeQuery(q0);
    //insert
    ...
    pstml2.executeUpdate();
}
```
    
## mybatis


---
# spring boot view

 자바 웹 서비스의 경우 REST API 서버로만 사용하고, View쪽을 따로 개발하는 경우가 많다.

 API로 개발하게되면 ajax 통신이 가능하고 client side를 고려하지 않은 데이터 통신 가능하다.

```
* ajax (Asynchronous Javascript And Xml) : 전체 페이지를 새로고침하지 않고 일부 데이터만 load
** https://steemit.com/kr-dev/@igna84/spring-boot-responseentity
** http://millky.com/@origoni/post/1144
```
## JSP
### pom.xml
```java
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
	<groupId>javax.servlet</groupId>
	<artifactId>jstl</artifactId>
</dependency>
<dependency>
	<groupId>org.apache.tomcat.embed</groupId>
	<artifactId>tomcat-embed-jasper</artifactId>
	<scope>provided</scope>
</dependency>
```
### templates
src/main/webapp/WEB-INF/jsp/.jsp확장자
```html
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
...
<h1>Hello! ${name}</h1>
```

## Velocity
### pom.xml
```java
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-velocity</artifactId>
</dependency>
```
### templates
src/main/resources/templates/.vm 확장자
```html
<h1>Hello! ${name}</h1>
```

## Thymeleaf
### pom.xml
```java
<dependency>
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
```

### templates
src/main/resources/templates/.html 확장자
```html
<html xmlns:th="http://www.thymeleaf.org">
...
<h1>Hello! <span th:text="${name}">${name}</span></h1>
```

----