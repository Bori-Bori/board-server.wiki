Welcome to the board-server wiki!

# 🌼 서비스 전체 Architecture


<div style="text-align : center;">
<img width="818" alt="image" src="https://user-images.githubusercontent.com/79268661/204082477-54a5e87c-3fcc-44ad-9bfb-54d978da9938.png">
</div>

## 🔎 Book Server
외부 API와 통신하며 책에 대한 정보를 수집하는 서버입니다.


### 📒 Stack & Version

* Framework : Spring Boot (2.7.5)

* Language : Java 17(open jdk 17)

* Web Server : Netty

* Web Library : WebFlux (Reactive Spring Web)

* Database : Cassandra
  * tool : Docker

* Build : Gradle (7.5.1)

* Deploy : Microsoft Azure VM
  * 1core, 1Ram (Swap Memory 8G), 30G HDD

### 📝 DB ERD

### 🔗 Reference

* [✅ Book Server Repository](https://github.com/Bori-Bori/book-server)

## 🔎 Auth Server
사용자의 Auth 통신 및  사용자 정보를 총괄적으로 관리하는 Server 입니다.

### 📒 Stack Version

* Framework : Spring Boot (2.7.5)

* Language : Java 17 (open jdk 17)

* Web Server : Netty

* Web Library : WebFlux (Reactive Spring Web)

* Database : Cassandra
  * tool : Docker

* Event Queue : Kafka
  * tool : Docker
  * topics : profile, notification

* Build : Gradle (7.5.1)

* Deploy : Amazon Web Service EC2
  * 1core, 1Ram (Swap Memory 8G), 30G HDD


### 📝 DB ERD

### 🔗 Reference

* [✅ Auth Server Repository](https://github.com/Bori-Bori/auth-server)

## 🔎 Board Server
전반적인 Bori-Bori 서비스를 제공해주는 게시판 서버입니다.

### 📒 Stack Version

* Framework : Spring Boot (2.7.5)

* Language : Java 17 (open jdk 17)

* Web Server : Tomcat

* Web Library :spring web mvc (Spring Web)

* Database : Redis, MySQL
  * Redis : latest
  * MySQL : 8.0
    * Engine : InnoDB

* Event Queue : Kafka
  * tool : Docker
  * topics : profile, notification

* Build : Gradle (7.5.1)

* Deploy : Amazon Web Service EC2
  * 1core, 1Ram (Swap Memory 8G), 30G HDD

### 📝 DB ERD

### 🔗 Reference
* [✅ Board Server Repository](https://github.com/Bori-Bori/board-server)

