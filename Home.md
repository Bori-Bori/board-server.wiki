Welcome to the board-server wiki!

# 🌼 서비스 전체 Architecture


<div style="text-align : center;">
<img width="818" alt="image" src="https://user-images.githubusercontent.com/79268661/204082477-54a5e87c-3fcc-44ad-9bfb-54d978da9938.png">
</div>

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
<img width="920" alt="image" src="https://user-images.githubusercontent.com/79268661/205021519-ff866564-af24-436f-b670-7b24c22c978b.png">

### 프로젝트를 진행하며 고찰한 내용

|고찰 내용|링크|
|:-----:|:-----:|
|Kafka 도입에 대한 고찰|[✅ 링크](https://github.com/Bori-Bori/board-server/wiki/Kafka-%EB%8F%84%EC%9E%85%EC%97%90-%EB%8C%80%ED%95%9C-%EA%B3%A0%EC%B0%B0)|
|Redis 도입에 대한 고찰|[✅ 링크](https://github.com/Bori-Bori/board-server/wiki/Redis-%EB%8F%84%EC%9E%85%EC%97%90-%EB%8C%80%ED%95%9C-%EA%B3%A0%EC%B0%B0)|
|Kotlin 도입에 대한 고찰|[✅ 링크](https://github.com/Bori-Bori/board-server/wiki/Kotlin-%EB%8F%84%EC%9E%85%EC%97%90-%EB%8C%80%ED%95%9C-%EA%B3%A0%EC%B0%B0)|
|Spring Security 도입에 대한 고찰|[✅ 링크](https://github.com/Bori-Bori/board-server/wiki/Spring-Security%EC%97%90-%EB%8F%84%EC%9E%85%EC%97%90-%EB%8C%80%ED%95%9C-%EA%B3%A0%EC%B0%B0)|
|쿠버네티스 도입에 대한 고찰|[✅ 링크](https://github.com/Bori-Bori/board-server/wiki/%EC%BF%A0%EB%B2%84%EB%84%A4%ED%8B%B0%EC%8A%A4-%EB%8F%84%EC%9E%85%EC%97%90-%EB%8C%80%ED%95%9C-%EA%B3%A0%EC%B0%B0)|

### 🔗 Reference
* [✅ Board Server Repository](https://github.com/Bori-Bori/board-server)

* [✅ Book Server Repository](https://github.com/Bori-Bori/book-server)

외부 API와 통신하며 책에 대한 정보를 수집하는 Server 입니다.

* [✅ Auth Server Repository](https://github.com/Bori-Bori/auth-server)

사용자의 Auth 통신 및  사용자 정보를 총괄적으로 관리하는 Server 입니다.

* [✅ BoriBori Wiki](https://simyeon-workspace.notion.site/Bori-Bori-881dcdee1688425bb8c887d637cac598)

* [✅ API 명세서](https://simyeon-workspace.notion.site/API-eb991d72d50d4f5c8069334874fc6442)

