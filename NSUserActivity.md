
# NSUserActivity와 Siri 검색 및 Siri 제안 도네이션

## 1. 소개

NSUserActivity와 SiriKit API를 사용하여 Siri 검색 및 Siri 제안 기능을 활용하면, iOS 앱의 사용자 경험을 크게 향상시킬 수 있습니다. 이 문서에서는 WWDC 2020에서 소개된 최신 SiriKit API를 바탕으로, NSUserActivity의 개념과 Siri 검색 및 제안에 도네이션(Donation)하는 방법을 자세히 살펴보겠습니다.

---

## 2. NSUserActivity란?

### 개요

**NSUserActivity**는 사용자가 앱에서 수행한 특정 작업이나 활동을 나타내는 객체입니다. NSUserActivity를 사용하면 앱이 사용자 활동을 기록하여, 시스템이 이 정보를 검색하거나 Siri 제안을 통해 사용자에게 적절한 시점에 제시할 수 있습니다.

### 주요 속성 및 메서드

- **activityType**: `String` 타입으로, 활동을 고유하게 식별하는 값입니다. 예를 들어, `com.example.myApp.viewItem`처럼 사용합니다.
- **title**: `String` 타입으로, 활동에 대한 간단한 설명입니다. 이 설명은 Spotlight 검색 결과나 Siri 제안에서 사용자에게 표시될 수 있습니다.
- **userInfo**: `[String: Any]` 타입의 딕셔너리로, 활동과 관련된 추가 정보를 담습니다. 예를 들어, 특정 아이템의 ID나 추가 메타데이터를 저장할 수 있습니다.
- **eligibleForSearch**: `Bool` 타입으로, 활동이 Spotlight 검색에 포함될지 여부를 결정합니다.
- **eligibleForPrediction**: `Bool` 타입으로, 활동이 Siri 제안에 포함될지 여부를 결정합니다.
- **isEligibleForPublicIndexing**: `Bool` 타입으로, 활동이 퍼블릭 인덱싱에 포함될지 여부를 결정합니다. 퍼블릭 인덱싱은 여러 사용자가 동일한 활동을 검색할 수 있게 합니다.
- **becomeCurrent()**: 이 메서드를 호출하여 현재 활동을 시스템에 알리고, 해당 활동을 현재 활동으로 설정합니다.

### 코드 예시

```swift

func createUserActivity() -> NSUserActivity {
    let activity = NSUserActivity(activityType: "com.hyundai.shucle.item")
    activity.title = "셔클 열기"
    activity.userInfo = ["": ""]
    activity.isEligibleForSearch = true
    activity.isEligibleForPrediction = true
    activity.persistentIdentifier = NSUserActivityPersistentIdentifier("open")
    
    // 검색 키워드
    activity.keywords = Set(["shucle", "셔클", "drt"])
    // 현재 활동으로 설정
    activity.becomeCurrent()
    
    return activity
}
```
특정 상황에서 NSUserActivity로 생성하고, 이를 Siri와 Spotlight에서 사용할 수 있도록 도네이션합니다.

## 3. Siri 검색과 Siri 제안

Siri 검색 (Spotlight 통합)

사용자가 iOS의 Spotlight 검색을 통해 앱 내 활동을 검색할 수 있도록 지원합니다. NSUserActivity를 통해 기록된 활동은 Spotlight에서 검색되며, 이를 통해 사용자는 필요한 정보를 더 쉽게 찾을 수 있습니다.

Siri 제안

Siri는 사용자의 이전 활동을 기반으로 관련 작업을 제안합니다. 예를 들어, 사용자가 특정 시간에 주기적으로 사용하는 앱의 기능을 Siri가 제안할 수 있습니다. 사용자가 자주 수행하는 작업을 NSUserActivity를 통해 도네이션하면, Siri가 이를 학습하여 적절한 타이밍에 제안할 수 있습니다.

Siri 제안 도네이션 코드 예시
```swift
import Intents

func donateInteraction() {
    let intent = INIntent() // 사용자 작업에 맞는 Intent를 생성
    intent.suggestedInvocationPhrase = "운정동 노선보여줘" //
    
    let interaction = INInteraction(intent: intent, response: nil)
    interaction.donate { (error) in
        if let error = error {
            print("Donation failed: \(error)")
        } else {
            print("Successfully donated interaction!")
        }
    }
}
```

위 코드는 사용자가 자주 수행하는 작업을 Siri에게 도네이션하는 방법을 보여줍니다. 이 도네이션을 통해 Siri는 해당 작업을 사용자에게 제안할 수 있습니다.


## 4. 도네이션 (Donation) 개념과 실습

도네이션은 앱이 특정 사용자 활동을 시스템에 전달하여 Siri가 해당 활동을 제안하거나 검색할 수 있도록 하는 과정입니다. Siri 도네이션을 통해 앱의 활동이 사용자가 필요로 하는 순간에 적절하게 제안되도록 할 수 있습니다.

NSUserActivity 도네이션 실습
```swift


class ViewController: UIViewController {
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        // 특정 활동을 시스템에 도네이션
        let activity = createUserActivity()
        self.userActivity = activity
    }
    
    override func updateUserActivityState(_ activity: NSUserActivity) {
        super.updateUserActivityState(activity)
        
        // 활동의 상태를 업데이트
        activity.addUserInfoEntries(from: ["selectedZoneId": "19"])
    }
    
    override func restoreUserActivityState(_ activity: NSUserActivity) {
        super.restoreUserActivityState(activity)
        
        // 활동을 복구
        if let lastViewedPage = activity.userInfo?["selectedZoneId"] as? String {
			// selectedZoneId 마지막 선택한 존을 업데이트
			historyRepository.setSelectedLineZoneId(lineZone.zoneId)
        }
    }
}
```

이 코드는 ViewController에서 특정 활동을 도네이션하고, 이를 시스템에 전달하는 방법을 보여줍니다. 이 활동은 나중에 Spotlight 검색이나 Siri 제안에서 복구될 수 있습니다.

## 5. Siri 도네이션의 이점

개인화된 사용자 경험 제공

사용자가 Siri를 통해 자주 수행하는 작업을 쉽게 접근할 수 있게 되어, 앱의 사용자 경험이 크게 향상됩니다. Siri가 사용자의 활동을 학습하고 이를 기반으로 제안함으로써 사용자는 더 빠르게 목표를 달성할 수 있습니다.

앱 접근성 향상

사용자가 검색 또는 Siri 제안을 통해 쉽게 앱 기능에 접근할 수 있습니다. 특히 자주 사용하는 기능을 도네이션하면 Siri가 이를 학습하여 사용자에게 적절한 시점에 제안합니다.

사용자 리텐션 증가

앱의 기능을 Siri와 통합함으로써, 사용자가 반복적으로 앱을 사용하도록 유도할 수 있습니다. 예를 들어, 쇼핑 앱의 경우 사용자가 자주 구매하는 아이템을 Siri가 기억하고 제안하여, 재구매 과정이 간소화됩니다.
셔클의 경우 주로 보는 노선이나 목적지  출퇴근 반복 루트 등을 바로 호출할 수 있음

## 6. 결론

NSUserActivity와 Siri 도네이션을 통해 앱의 사용자 경험을 강화할 수 있습니다. WWDC 2020에서 소개된 SiriKit API의 업데이트는 Siri와의 상호작용을 더욱 손쉽게 통합할 수 있는 방법을 제공하므로, 이를 적극 활용하여 앱의 가치를 높일 수 있습니다.

## 7. 참고자료

	•	WWDC 2020: Meet the New SiriKit APIs
	•	NSUserActivity Documentation
	•	SiriKit Documentation
	•	Spotlight Integration Guide



# 셔클 서비스 응용

## 서비스에 맞는 UserActivity 리스팅

 - DRT 호출
 - (지역명) 노선 보기
 - (김포골드라인) 노선보기
 - 택시 호출
 - 킥보드 대여
 - 집으로 택시 호출
 - (세종정부청사) drt호출
 - (잠실역 -> 강남역) 노선 호출


## UserActivity 생성 

```swift
extension NSUserActivity {

    static func defaultPreset() -> NSUserActivity {
        let activity = NSUserActivity(activityType: ShucleConfiguration.appNameLowerCase)
        // 스팟라이트 검색에 포함할건지
        activity.isEligibleForSearch = true
        // 시리 제안에 포함할건지
        activity.isEligibleForPrediction = true
        return activity
    }

    static func presetDrt() -> NSUserActivity {
        let activity = NSUserActivity.defaultPreset()
        activity.title = "drt 호출"
        // 이 유저액티비티에 대한 고유 식별자
        activity.persistentIdentifier = NSUserActivityPersistentIdentifier(ID.DRT_바로가기)
        // activity.becomeCurrent()
        return activity
    }
}

```

## UserActivity 실행


```swift

class AppDelegate: UIResponder, UIApplicationDelegate {
	func application(_ application: UIApplication, continue userActivity: NSUserActivity, restorationHandler _: @escaping ([UIUserActivityRestoring]?) -> Void) -> Bool {
		// test
		if userActivity.isEligibleForSearch || userActivity.isEligibleForPrediction {
			return UserActivityManager.execute(userActivity)
		}

		// userActivity.webpageURL   ex) https://shucle.page.link/verifyEmail/qwsjeuqhwj 구분해서 사용할것
		if UIApplication.shared.applicationState == .active {
			return URLManager.executeOpenURL(userActivity.webpageURL)
		} else { // inactive, background
			if let _ = Navigator.navigator.findHomeViewController() { // 앱 종료가 아닌상태
				return URLManager.executeOpenURL(userActivity.webpageURL)
			} else { // 종료상태에서 앱 스킴으로. 실행
				return URLManager.executeOpenURLWhenReady(userActivity.webpageURL)
			}
		}
	}
}


enum UserActivityManager {
    static func execute(_ activity: NSUserActivity) -> Bool {
        guard let mainMapViewController = Navigator.navigator.findMainMapViewController() else { return false }

        switch activity.persistentIdentifier {
        case NSUserActivity.ID.노선_바로가기:
            if mainMapViewController.mainUINavigationController.topViewController is LineHomeViewController { return false }

            Navigator.navigator.popToHomeViewController(completion: {
                let argument = LineHomeArgument(isShowPopup: true)
                Navigator.navigator.show(segue: .lineHome(argument), sender: mainMapViewController.mainUINavigationController)
            })
        case NSUserActivity.ID.택시_바로가기:
            print("dddd")
        case NSUserActivity.ID.킥보드_바로가기:
            print("dddd")
        case NSUserActivity.ID.DRT_바로가기:
            print("dddd")
        case .none:
            print("unknown")
            return false
        case .some:
            print("unknown")
            return false
        }
        return true
    }
}


```






<img width="537" alt="image" src="https://github.com/user-attachments/assets/d95df264-a22e-4246-b13b-6a80b9036d7a">





 