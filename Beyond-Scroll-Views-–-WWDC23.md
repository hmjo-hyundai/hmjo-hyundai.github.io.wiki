Beyond Scroll Views – WWDC23

이 문서는 WWDC23의 세션 10159 “Beyond Scroll Views” 에서 소개된 SwiftUI의 새로운 ScrollView 기능을 정리한 자료입니다.

⸻

1. 안전 영역과 마진 관리

Safe Area Padding

safeAreaPadding을 이용해 콘텐츠와 안전 영역 사이에 간격을 쉽게 조절할 수 있습니다.
``` swift
ScrollView {
    // 콘텐츠
}
.safeAreaPadding(.horizontal, 20)
```

![image](https://github.com/user-attachments/assets/c6f33cfa-0f40-4182-971b-ccc5364b3f6a)



Content Margins

contentMargins를 통해 ScrollView 내부 콘텐츠 주변 여백을 정밀하게 설정할 수 있습니다.

``` swift
ScrollView {
    // 콘텐츠
}
.contentMargins(EdgeInsets(top: 0, leading: 16, bottom: 0, trailing: 16))
```
![image](https://github.com/user-attachments/assets/e86ef0e8-46c2-4844-8b56-5b6a2faac0ee)


2. 콘텐츠 오프셋 관리

ScrollViewReader 사용

ScrollViewReader를 사용하면 특정 위치로 즉시 스크롤하거나, 현재 스크롤 위치를 추적할 수 있습니다.

``` swift
ScrollViewReader { proxy in
    ScrollView {
        // 콘텐츠
    }
    .onAppear {
        proxy.scrollTo(targetID, anchor: .top)
    }
}
```
![image](https://github.com/user-attachments/assets/3af9d47c-56fb-44a5-8ca1-c414b108e503)


3. 스크롤 전환 효과 (Scroll Transitions)

스크롤에 따라 콘텐츠에 동적인 애니메이션을 적용할 수 있습니다.

예시: 스크롤 위치에 따른 이미지 투명도 변경

``` swift
ScrollView {
    ForEach(items) { item in
        Image(item.imageName)
            .opacity(calculateOpacity(for: item))
    }
}
```

calculateOpacity(for:) 함수는 스크롤 위치에 따라 투명도를 동적으로 계산합니다.


``` swift
.scrollTransition(axis: .horizontal) { content, phase in
                content
                    .scaleEffect(
                        x: phase.isIdentity ? 1.0 : 0.80,
                        y: phase.isIdentity ? 1.0 : 0.80)
            }}
```
스크롤 트랜지션 효과 

![image](https://github.com/user-attachments/assets/aa97b81f-63e0-480f-a2b6-75bf2bd3f010)



 - [WWDC23 세션 10159: Beyond Scroll Views](https://developer.apple.com/videos/play/wwdc2023/10159/)



> contentMargins 17..
> safeAreaPadding 17..
> ScrollViewReader 14..
> scrollTargetBehavior 17..
> scrollPosition 17..
> scrollTransition 17..