### 개발환경: Xcode 13, target: iOS 13.0 ~
### 개발언어 : Swift
### 사용한 외부 라이브러리: FSCalendar


### 앱의 구조
#### 하나의 TabBarController에 childVC 4개가 포함되어 있는 단순한 구조

#### 1. AnalysisViewController
이 달의 기분 분포를 파이차트로 보여주는 뷰

#### 2. CalendarViewController
캘린더가 있는 뷰, 새로운 기록을 추가하거나, 기존 기록의 수정, 삭제가 가능

캘린더를 보여주는 메인 페이지, 오늘은 today로, 날짜는 연한회색으로 표시했으며, 해당 날짜에 기록이 있다면, date를 검은색, 해당 cell의 border를 기분에 따라서 [노랑, 파랑, 초록, 빨강] 으로 표시하도록 하였다. (FSCalendar Apperence를 이용) 또한 하단의 뷰에 해당 기록을 표시해준다

<img src = "https://user-images.githubusercontent.com/69573768/142857076-6a8821c9-743b-4e59-b2bf-1e7ec9dcbf16.png" width = "25%" height = "25%">

새로운 기록을 추가하거나 수정하는 부분

<img src = "https://user-images.githubusercontent.com/69573768/142857357-67205ba1-a355-45ef-bb40-456f314e6937.png" width = "25%" height = "25%">

<img src = "https://user-images.githubusercontent.com/69573768/142857371-2c3dfa6c-e946-4baf-96c0-8e08e3ff9188.png" width = "25%" height = "25%">

<img src = "https://user-images.githubusercontent.com/69573768/142857377-4f7c0766-9dca-47d0-824c-54367af8889a.png" width = "25%" height = "25%">

#### 3. ListViewController
기록을 리스트 형태로 보여주는 뷰

<img src = "https://user-images.githubusercontent.com/69573768/142856201-b63250e8-29f3-44e9-8fb0-e34f33d57d9c.png" width = "25%" height = "25%">
<img src = "https://user-images.githubusercontent.com/69573768/142856257-9ca3c44b-2c4e-45bc-94bf-8ece9596a34c.png" width = "25%" height = "25%">

custom한 pickerView를 통해, 원하는 년/월을 선택하면 해당 달의 기록을 fetch해서 리스트로 보여줄 수 있다.


#### 4. SettingViewController
앱에 필요한 각종 설정을 할 수 있는 뷰

<img src = "https://user-images.githubusercontent.com/69573768/142853752-5df94a63-adcd-466b-801c-b9a10f063b99.png" width = "25%" height = "25%">

- 한주의 시작요일 변경: 시작요일을 월/일 중 원하는 대로 설정가능
- 푸쉬 알림 설정 (미구현): local notification을 이용하여 push alarm 을 구현할 예정
- 리뷰 남기기 (미구현): app store에 리뷰를 바로 남길 수 있게 연결할 예정 
- 오픈소스 라이센스 & 버전: 앱의 버전정보와 사용한 오픈소스를 명시함

