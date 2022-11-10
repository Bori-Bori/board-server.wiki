> 본 문서는 Spring Security 도입에 대한 고찰을 기록한 글입니다.

# 기대 기능

본 서비스에서 "사용자 인증에 대한 부분"과 "API 보안"에 대한 부분은

JWT를 이용하기로 했습니다.

# Spring Security를 고민한 이유

Spring Security를 고민한 이유는 다음과 같습니다.

1. Security Context를 이용

2. Filter에서 Spring Bean을 사용

3. Spring Security에서 제공해주는 Url 매핑을 사용

4. 기타 제공 기능들을 사용하기 위해서

> Spring Security와 비교하여 고민한 기술은 Spring Web 자체에서 직접 구현을 고민했습니다. 하지만 직접 구현하면, 이미 존재하는 최적화되어있는 로직들을 쓰지 못한다고 판단되었습니다. 그리하여 여러가지 측면에서 인적 자원이 더 투자된다고 판단이 되었습니다.

## Security Context를 이용

사용자의 여러가지 Request를 받으면서 "인증" 및 "인가" 부분은 사용자의 Request의 본질적인 수요가 아니라고 판단이 되었습니다.

그래서 모든 요청에 "횡단"으로 Filter를 추가하여 "인증" 및 "인가"에 대한 처리를 수행해야한다고 판단이 되었습니다.

횡단으로 구현할 시, Filter를 통과하고 Controller에 도착할 때 사용자에 대한 정보가 필요합니다.

이를 제공해주는 것이 Security Context라는 것을 학습하였습니다.

그리하여 Controller에 진입 시, Security Context의 정보를 얻어서 Controller는 해당 요청을 제외한 내용은 생각하지 않아도 개발하도록 구현하는 것이 좋다고 판단되었습니다.

## Filter에서 Spring Bean을 이용

[링크](https://velog.io/@jkijki12/Spring-Security-%EC%95%84%EB%8A%94%EC%B2%99%ED%95%98%EA%B8%B0)에서 학습한 바와 같이 Filter 단은 앞단에 존재하여 Spring 에 진입하지 않습니다. 그리하여 Bean에 대한 정보를 얻을 수 없습니다. 이러한 점을 보완하기 위해서 Spring Security는 Bean 정보를 얻을 수 있도록 많은 내용들이 구현되어 있습니다. 이를 이용하기 위해서 Spring Security를 사용하였습니다.

## Spring Security에서 제공해주는 Url 매핑을 사용

횡단으로 요청에 대한 Filter를 태우기 때문에, 특정 Url은 Anonymous 권한으로 진입하도록 처리를 하여야 합니다.

그러기 위해서는 Filter 구현부에 특정 Url을 나열해주어야 합니다. 이렇게할 경우 무수히 많은 Url을 추가되게 됩니다. 그리고 반복문이나 HashTable을 구현하여야 합니다. 이러한 작업을 하는 것은 개발자로써 인적 자원낭비가 된다고 판단되었습니다. 

그리고 Url의 Method에 따른 로직 분기를 처리해주어야 합니다. 이렇게할 경우 더더욱 고통스러운 구현이 된다고 판단되었습니다.

그리하여 Spring Security를 도입해야겠다고 판단하였습니다.

## 기타 제공 기능들을 이용하기 위해서
Spring Security는 방대한 기능을 추상화시켜놓고 자유롭게 커스텀하도록 만들어져있다는 것을 알았습니다.

그리하여 방대한 기능들을 본 서비스에 맞게 자유롭게 커스텀하여 사용할 수 있겠다는 판단이 되었습니다.



