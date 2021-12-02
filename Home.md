### 개발환경: Xcode 13, target: iOS 13.0 ~
### 개발언어 : Swift
### 사용한 외부 라이브러리: FSCalendar


### 앱의 구조
#### 하나의 TabBarController에 childVC 4개가 포함되어 있는 단순한 구조

#### 1. AnalysisViewController
이 달의 기분 분포를 파이차트로 보여주는 뷰

![animationGif](https://user-images.githubusercontent.com/69573768/142860271-a989d08a-d8b2-402d-b6a9-6df1afca0919.gif)

해당 화면에 진입할 때마다(ViewWillAppear가 호출될 때마다) 이달의 기분분포를 파이차트로 그려줌 (CABasicAnimation, UIBezierPath 를 이용)

#### 2. CalendarViewController
캘린더가 있는 뷰, 새로운 기록을 추가하거나, 기존 기록의 수정, 삭제가 가능

캘린더를 보여주는 메인 페이지, 오늘은 today로, 날짜는 연한회색으로 표시했으며, 해당 날짜에 기록이 있다면, date를 검은색, 해당 cell의 border를 기분에 따라서 [노랑, 파랑, 초록, 빨강] 으로 표시하도록 하였다. (FSCalendar Apperence를 이용) 또한 하단의 뷰에 해당 기록을 표시해준다

<img src = "https://user-images.githubusercontent.com/69573768/144376151-54c99f4e-ae52-4f5a-a402-d18675af8d51.png" width = "25%" height = "25%">

새로운 기록을 추가하거나 수정하는 부분

<img src = "https://user-images.githubusercontent.com/69573768/144376133-f40c97d0-5993-44e2-a03a-718bda983164.png" width = "25%" height = "25%">

<img src = "https://user-images.githubusercontent.com/69573768/142857371-2c3dfa6c-e946-4baf-96c0-8e08e3ff9188.png" width = "25%" height = "25%">

<img src = "https://user-images.githubusercontent.com/69573768/142857377-4f7c0766-9dca-47d0-824c-54367af8889a.png" width = "25%" height = "25%">

데이터를 입력받기 위한 InputViewController를 만들고, 같은 VC를 동일하게 호출 하면서 구성<br>
데이터 저장은 singleton pattern으로 UserInputData 라는 클래스를 이용.<br>
모든 입력이 끝나면, saveContent() 함수를 간접적으로 호출해서 데이터를 저장<br>
본 화면에서 데이터가 업데이트 될때마다 notification을 post해서 필요한 부분에서 데이터와 뷰를 업데이트 <br>


#### 3. ListViewController
기록을 리스트 형태로 보여주는 뷰

<img src = "https://user-images.githubusercontent.com/69573768/144376174-6b613053-e914-4311-a152-7f1e7763ef69.png" width = "25%" height = "25%">
<img src = "https://user-images.githubusercontent.com/69573768/144376493-9d29df86-d639-40d2-9ca2-5c3a8a9fd666.png" width = "25%" height = "25%">

custom한 pickerView를 통해, 원하는 년/월을 선택하면 해당 달의 기록을 fetch해서 리스트로 보여줄 수 있다.


#### 4. SettingViewController
앱에 필요한 각종 설정을 할 수 있는 뷰

<img src = "https://user-images.githubusercontent.com/69573768/142853752-5df94a63-adcd-466b-801c-b9a10f063b99.png" width = "25%" height = "25%">

- 한주의 시작요일 변경: 시작요일을 월/일 중 원하는 대로 설정가능
- 푸쉬 알림 설정: local notification을 이용하여 push alarm 을 구현할 예정 => 
특정시간 (10:00) 에 노티피케이션을 등록하도록 구현하였음. 그리고 해당 스위치를 건들때마다 앱의 설정화면으로 이동하도록 하였다. <br>
scene delegate.swift에서 앱이 foreground로 올때마다, 알림에 대한 설정을 확인해서 스위치를 업데이트 하였다.
- 리뷰 남기기 (미구현): app store에 리뷰를 바로 남길 수 있게 연결할 예정
- 오픈소스 라이센스 & 버전: 앱의 버전정보와 사용한 오픈소스를 명시함



#### 11/22일 (월) 기준 더 수정해야 할것

1. tab bar 아이콘의 color와 image 꾸미기  => 완료
2. InputViewController의 기분을 고르는 화면 아이콘 디자인을 바꾸기, 너무 별로다  => 이미지 변경완료
3. AnalysisViewController가 너무 허전하다.. 추가할게 있는지 생각해보기   => 기존 잡다한 문자 제거
4. 로컬 push Notification 구현. switch가 on일경우 정해진 시간 (9시? 10시? 11시?) 에 유저에게 push 보내기  => 완료
5. launch screen, app icon 생각하기!   => 완료
6. 마지막으로 테스트 플라이트로 주변사람들에게 의견 물어보기 (어느정도 봐줄만 해지면 출시하자!)   => 진행중...

진짜 기능도 기능인데.. UI/UX가 너무어렵다.. ㅠㅠ

