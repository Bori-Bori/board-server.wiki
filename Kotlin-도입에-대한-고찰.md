> 본 문서는 Kotlin 도입에 대한 고찰입니다.

# Kotlin을 고려하게된 이유

기존에 Java로 로직들을 수행하면서 많은 불편한 점을 경험하였습니다. 내용은 다음과 같습니다.

* Null 체크에 대한 인적 자원 소모
* lombok에 의존
* Functional Programming에 대한 불편함

## Null 체크에 대한 인적 자원 소모

기존에 Java에서는 2가지 방법으로 Null 체크를 수행했습니다.

1. Assertion 라이브러리 사용
2. if문 사용

2가지 방법 모두 Null에 대한 로직 분기를 수행하게 됩니다.

이러한 Null Check에 대한 로직을 작성하면 코드가 너무나 보기가 지저분하고, 코드를 파악하는데 어려움을 겪었습니다.

그리하여 Nullable을 제공해주는 Kotlin 도입에 대한 생각을 시작하였습니다.

## lombok에 의존

기존에 Java에서 Lombok을 이용하여 많은 로직을 작성했습니다.

Lombok을 사용하면서 어떠한 라이브러리에 종속된다는 느낌을 많이 받았습니다.

Lombok을 작성하는 것이 여러가지 측면에서 편리하고 좋다고 생각이 들었지만, 다음과 같은 생각이 들었습니다.

> Java라는 구? 언어를 고수하다보니 너무나 많은 라이브러리에 의존하게 된다.

그래서 Kotlin을 이용하는 것이 좋겠다고 판단이 되었습니다.

## Functional Programming

함수형 프로그래밍에 대한 온전한 이해도를 가지지 못하였지만, Kotlin은 Fuctional Programmin에 대한 편리한 기능들을 제공해준다는 것을 알았습니다.

추 후에, kotlin functional programming에 대한 이해도가 높아진다면 본 문서를 업데이트 하겠습니다.