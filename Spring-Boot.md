(2020.01.22 updates) * (eclipse, java v.1.8.0, maven, sts 4.5.0, spring boot 2.2.4)

----

# spring boot project 만들기
## eclipse 
1. eclipse IDE install
2. eclipse marketplace > STS 4.5.0.RELEASE install
    > spring legacy project 생성하려면 add on 추가 설치 필요 (boot project는 skip가능)
3. file > new > other > spring starter project > maven 
4. project dependencies > 필요한 depedency 선택
    > lombok, spring web, jdbc, mysql driver, thymeleaf ...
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
