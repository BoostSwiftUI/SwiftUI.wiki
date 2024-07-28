



![Uploading 1.png…]()









![스크린샷 2024-07-28 오후 3.50.36.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/09bd721b-b42f-4994-9bdb-2b6bc46321dc/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-07-28_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_3.50.36.png)

# 🤔 SwiftUI는 우리의 코드에서 어떤걸 볼까 ?

### **Identity**

- SwiftUI가 여러번의 업데이트 동안 **요소(element)**가 동일한것인지 다른것인지 **인식(recognize)**하는 방법

### **Lifetime**

- SwiftUI가 뷰와 데이터의 **존재(existence)**를 시간에 따라 추적하는 방법

### **Dependencies**

- SwiftUI가 인터페이스를 업데이트해야하는 **시기(when)**와 이유**(why)**를 이해하는 방법

이 세 가지 개념을 통해 SwiftUI는 **변경해야할 사항(what needs to change)**, **시기(when)**, **방법(how)** 을 **결정**할 수 있어 결과적으로 동적인 사용자 인터페이스가 화면에 표시

# **Identity**

![스크린샷 2024-07-28 오후 4.36.39.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/67ffdc49-c6d9-457d-baff-941e9bd75807/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-07-28_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_4.36.39.png)

이 2개의 강아지 발바닥 뷰는 서로 **다른 뷰(Different Views)** ? 

아니면 단지 위치와 배경색만 바뀐 하나의 **뷰(Same View)** ? 

이러한 구별은 인터페이스가 한 State에서 다른 State로 전환되는 방식이 달라지기 때문에 매우 중요

만약 서로 **다른 뷰(Different Views)**라면? fade in/out 과 같은 **독립적인 방식으로 전환**

하지만 사실은 서로 **같은 뷰(Same View)**라면 ? 동일한 뷰이기 때문에 현위치에서 다른 위치로 화면을 가로질러 이동하는 방식으로 전환

**SwiftUI는 View Identity에 따라 한 State에서 다른 State로 인터페이스가 전환되는 방식이 달라지게 되는데
이것이 View Identity의 핵심(key concept)** 

![스크린샷 2024-07-28 오후 5.00.51.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/b80932e1-94d4-4243-ab04-8c6435e84091/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-07-28_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_5.00.51.png)

![스크린샷 2024-07-28 오후 5.00.57.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/b3e2e0b0-911d-4802-9069-c147c3c0e6dc/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-07-28_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_5.00.57.png)

# Type of Identity

- **Explicit Identity**
    - 사용자 정의 또는 데이터 기반 identity를 사용
- **Structural Identity**
    - view hierarchy 에서 타입 및 위치에 따라 뷰를 구분

# **Explicit Identity**

**Explicit Identity** 의 한가지 예시는 `UIKit`과 `AppKit`에서 사용중인 **Pointer identity**

`UIView` 와 `NSView` 는 `Reference Type` 인 `Class` 이기 때문에 각각 메모리에 할당에 대한 고유한 포인터가 있음

포인터를 사용하여 개별 뷰를 참조할 수 있으며 여려 뷰가 동일한 포인터를 공유하는 경우 실제로 같은 뷰임을 보장

![스크린샷 2024-07-28 오후 5.06.10.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/d141165f-59c7-4eb1-ab39-3f42a9898a84/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-07-28_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_5.06.10.png)

하지만 `SwiftUI` 의 `View` 는`Value Type` 인 `Struct` 이기 때문에 고유한 포인터가 없음

`SwiftUI` 가 `UIKit` 과 동작하는 방식이 다른 이유

**SwiftUI에서 View 를 Value Type으로 표현하는 이유**

- Not allocated, no pointers
- Efficient memory representation
- Supports small, single-purpose components

![스크린샷 2024-07-28 오후 5.15.36.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/0841b551-05b7-4f68-9e93-5c0f98dc07ce/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-07-28_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_5.15.36.png)

대신 SwiftUI는 다른 형태의 **Explicit Identity** 를 사용 

아래의 예시에서 사용된 `dogTagID` 매개변수는 Explicit Identity의 형태 중 하나로 List에서 View를 명시적으로 식별하는데 사용 

List가 변경되면 해당 `ID`를 사용하여 무엇이 바뀐지를 파악하고 올바른 애니메이션을 생성

![스크린샷 2024-07-28 오후 5.19.01.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/52b6f9ef-4e56-4b47-b0af-0e93459eeecc/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-07-28_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_5.19.01.png)

`HeaderView`의 **`.id(_ :)` modifier**을 사용해서 **custom identifier** 설정도 가능

여기서 주목해야 할 것은 모든 뷰를 명시적으로 식별할 필요가 없고 `HeaderView` 처럼 다른곳에서 참조해야 하는 뷰만 식별하면 된다는 것

![스크린샷 2024-07-28 오후 5.29.45.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/2df22da1-c5bc-4774-972b-dbaddf034e1c/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-07-28_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_5.29.45.png)

다른곳에서 참조해야하는 `HeaderView` 는 **Explicit Identity가 필요**

![스크린샷 2024-07-28 오후 5.31.38.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/1735ea61-60cc-44ed-91e7-19c8a45dd273/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-07-28_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_5.31.38.png)

다른곳에서 참조할 필요가 없는 `ScrollViewReader` `ScrollView` `Text` `Button` 은 **Explicit Identity가 필요 없음**

![스크린샷 2024-07-28 오후 5.32.12.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/68765887-3837-460f-a1c2-57da385f6793/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-07-28_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_5.32.12.png)

명시적이지 않았다고 해서 그것이 뷰의 identity가 없다는 것을 의미하는 것은 아님

**모든 뷰는 explicit identity** 아니더라도 **identity가 존재**

여기서 등장하는 것이 바로 **Structural Identity** 

SwiftUI는 view hierarchy를 사용하여 뷰에 대한 암시적 ID(**implicit Identity**)를 생성하기 때문에 사용자가 아이디를 생성할 필요가 없음

![스크린샷 2024-07-28 오후 5.35.45.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/f2a804f7-b3d1-4924-bf8e-dfaf64590bda/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-07-28_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_5.35.45.png)


# 참고

https://developer.apple.com/videos/play/wwdc2021/10022