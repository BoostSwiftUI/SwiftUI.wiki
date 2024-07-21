https://junbok97.tistory.com/366

# 요약

- SwiftUI는 View와 View의 State관리가 중요
- SwiftUI는 `@State` 를 통해 **Single Source of Truth(SOT)**를 나타낼수 있음
- SwiftUI는 `@State` 로 선언된 상태 프로퍼티의 저장소를 관리
- `@Binding` 을 통해 **Single Source of Truth(SOT)**에 접근 가능
- `@Binding` 을 할때는 @State 로 선언된 상태 프로퍼티의 이름에 prefix로 $표시를 추가해 사용
- SwiftUI는 **State프로퍼티**가 변하면 **State프로퍼티**가 포함된 View 계층구조의 일부 View들을 업데이트

# SwiftUI가 가장 중요하게 생각하는 것

- **Single Source of Truth(SOT)** 에 의한 상태(State) 관리
- UIKit에서는 데이터가 여기저기서 주고 받아지고, 그렇게 받아진 데이터를 여기저기서 수정. 결국에는 어떤게 진짜인지 헷갈리고 복사된 데이터 값들이 다 다르다 보니 버그에 취약해지기 때문에 개발자가 신경써야할 게 많았음. SwiftUI에선 그런 고민들을 시스템에서 다 처리해주자 !

# State, Binding은 Value Type을 위한 프로퍼티 래퍼

- 지난 글을 통해 배운 `@State`, `@Binding` 이 두가지의 프로퍼티 래퍼는 `Value Type`을 위한 것
- `struct`, `enum`, `Int`, `Bool` 등

# 그렇다면 Reference Type의 프로퍼티 래퍼는 ??

- `@StateObject`, `@ObservedObject`, `@EnvironmentObject`
- `@EnvironmentObject` 는 후반부에서 계속
- Single Source Of Truth
    - Value : `@State`
    - Reference : `@StateObject`
- Reference of SOT
    - Value : `@Binding`
    - Reference : `@ObservedObject`

# `protocol ObservableObject`

<img width="465" alt="1" src="https://github.com/user-attachments/assets/0675ed14-b3b4-4e93-b963-d3c5ce4910e8"> <br>
<img width="312" alt="2" src="https://github.com/user-attachments/assets/692dfe65-179f-495c-8f46-1a9be109cec2"> <br>
<img width="780" alt="3" src="https://github.com/user-attachments/assets/58e514e7-705c-4e32-95ea-c55af8759bdc"> <br>


- 프로퍼티 래퍼 `@StateObject`, `@ObservedObject` 를 사용하려면 class에선 `protocol ObservableObject` 을 채택해주어야 함
- `protocol ObservableObject` 은 `AnyObject` 를 채택 중 즉 class Type만 사용가능하다
- class에 `ObservableObject` 을 채택하고 class 내에서 관찰할 프로퍼티에 `@Published` 를 사용

<img width="392" alt="4" src="https://github.com/user-attachments/assets/6703df5e-8a5e-4a11-ac5e-99021130bab2">

- `@Published` 프로퍼티에서 변화가 생기면 값을 방출하여 SwiftUI가 뷰를 다시 그림
    - 값을 어디로 방출?
    - `protocol ObservableObject` 의 `objectWillCahnge`로

```swift
class ReadingListStore: ObservableObject {
    @Published var listName: String = "Book List"
}
```

# `@ObservedObject`

<img width="479" alt="5" src="https://github.com/user-attachments/assets/99dec74f-7604-4075-a5c0-abb183896004">


- `ObservableObject` class 를 관찰하려는 View에서 `@observedobject` 를 붙혀 사용
- `@observedobject` 는 뷰 내부에서 직접 초기화가 가능
- 하지만 `@observedobject` 는 인스턴스를 소유하고 있지 않고 있기 때문에 문제가 발생
    
<img width="753" alt="6" src="https://github.com/user-attachments/assets/db45881f-e5f1-4ba5-a92d-5dbdbaaa6b33">


    
- ReadingListViewer의 body가 호출될때마다 ReadingList() 로 인해  ReadingList.store의 Repeated heap allocation 문제 발생
- 이때 사용하는것이 `@StateObject`
- [[StateObject lets SwiftUI instantiate your ObservableObjects at the right time,](https://developer.apple.com/videos/play/wwdc2020/10040/?time=1606)](https://developer.apple.com/videos/play/wwdc2020/10040/?time=1606) [[so you don't incur unnecessary heap allocations, and you don't lose data.](https://developer.apple.com/videos/play/wwdc2020/10040/?time=1610)](https://developer.apple.com/videos/play/wwdc2020/10040/?time=1610)
    
    ![스크린샷 2024-07-21 오후 10.34.42.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/d37d007b-f3d5-48e2-a447-435fb94083fb/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-07-21_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.34.42.png)
    

# `@StateObject`

![스크린샷 2024-07-21 오후 11.02.02.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/eae021b8-4015-442d-91c3-0c83c958a3af/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-07-21_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.02.02.png)

```swift
struct ReadingList: View {
    @StateObject private var store = ReadingListStore()
    
    var body: some View {
        ReadingItem(store: store)
    }
}

struct ReadingItem: View {
    @ObservedObject var store: ReadingListStore
    
    var body: some View {
    }
}
```

# 그림으로 쉽게 이해하기

![스크린샷 2024-07-21 오후 10.29.10.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/933d781d-e463-4cca-b8f2-6a51fc703c54/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-07-21_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.29.10.png)

![스크린샷 2024-07-21 오후 10.29.21.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/a80ce3c1-5b09-4803-9dd6-31fa5f28518e/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-07-21_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.29.21.png)

![스크린샷 2024-07-21 오후 10.32.23.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/19e43c30-a4e2-4471-bc13-32d5fcec69eb/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-07-21_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_10.32.23.png)

![스크린샷 2024-07-21 오후 11.02.40.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/f783ce59-6f85-44fa-be02-0addcdc4c0ea/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-07-21_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.02.40.png)

[[Note that the lifetime of a view](https://developer.apple.com/videos/play/wwdc2020/10040/?time=1406)](https://developer.apple.com/videos/play/wwdc2020/10040/?time=1406) [[is separate from the lifetime of a struct that defines it.](https://developer.apple.com/videos/play/wwdc2020/10040/?time=1408)](https://developer.apple.com/videos/play/wwdc2020/10040/?time=1408)

# `@EnvironmentObject` 는 왜 생겨났나

- `ObservableObject` 가 필요한 곳이 멀리 떨어져 있다면 ?

![스크린샷 2024-07-21 오후 11.59.06.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/d623b85f-be32-4108-a76d-448498711b4d/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-07-21_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.59.06.png)

- `ObservableObject` 가 필요하지 않은 뷰임에도 하위 뷰로 전달하기 위해서 추가해주어야 함

![스크린샷 2024-07-21 오후 11.58.51.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/66cdc5a8-e8f2-4763-bcd9-b15c34b45b26/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-07-21_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.58.51.png)

```swift
class MyObservableObject: ObservableObject { }

struct View1: View {
    @StateObject var myObservableObject = MyObservableObject()
    
    var body: some View {
        View2(myObservableObject: myObservableObject)
    }
}

struct View2: View {
    @ObservedObject var myObservableObject: MyObservableObject
    
    var body: some View {
        View3(myObservableObject: myObservableObject)
    }
}

struct View3: View {
    @ObservedObject var myObservableObject: MyObservableObject
    
    var body: some View {
        View4(myObservableObject: myObservableObject)
    }
}

// myObservableObject 필요한 곳
struct View4: View {
    @ObservedObject var myObservableObject: MyObservableObject
    
    var body: some View {
        myObservableObject
    }
}
```

- 이럴때 사용하는 것이 `@EnvironmentObject`
    
    ![스크린샷 2024-07-21 오후 11.59.26.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/acfeaf97-49db-40cb-9f5b-872b0db56171/3f6d6e41-4b9c-4508-9019-f177326b0a68/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-07-21_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.59.26.png)
    
- 뷰에 `environmentObject` 로 등록하면 계층구조에 상관없이 접근 가능
- `@EnvironmentObject` 를 사용하여 `ObservableObject` 가 필요한 뷰에서 접근

```swift
class MyObservableObject: ObservableObject {}

struct MyContentView: View {
    var body: some View {
        View1()
            .environmentObject(MyObservableObject())
    }
}

struct View1: View {
    
    var body: some View {
        View2()
    }
}

struct View2: View {
    
    var body: some View {
        View3()
    }
}

struct View3: View {
    var body: some View {
        View4()
    }
}

struct View4: View {
    @EnvironmentObject var myObservableObject: MyObservableObject
    
    var body: some View {
        myObservableObject
    }
}
```

[[Luckily, we have a solution for this problem with EnvironmentObject.](https://developer.apple.com/videos/play/wwdc2020/10040/?time=1288)](https://developer.apple.com/videos/play/wwdc2020/10040/?time=1288) [[EnvironmentObject is both a view modifier and a property wrapper.](https://developer.apple.com/videos/play/wwdc2020/10040/?time=1292)](https://developer.apple.com/videos/play/wwdc2020/10040/?time=1292)

# 참고

https://developer.apple.com/videos/play/wwdc2020/10040/

https://developer.apple.com/documentation/Combine/ObservableObject

https://developer.apple.com/documentation/combine/published

https://developer.apple.com/documentation/swiftui/observedobject

https://developer.apple.com/documentation/swiftui/stateobject

https://developer.apple.com/documentation/Combine/ObservableObject

https://developer.apple.com/documentation/swiftui/environmentobject