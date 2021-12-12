## 앱스토어 심사 대기중..!!

### 개발환경: Xcode 13, target: iOS 13.0 ~
### 개발언어 : Swift
### 사용한 라이브러리:  CoreData, FSCalendar

### 앱의 구조
#### 하나의 TabBarController에 childVC 4개가 포함되어 있는 단순한 구조

#### 1. AnalysisViewController
이 달의 기분 분포를 파이차트로 보여준다.<br>
<img src = "https://user-images.githubusercontent.com/69573768/145713549-195214b2-4a64-4926-a397-9f9e81637964.png" width = "25%" height = "25%">

해당 화면에 진입할 때마다 이달의 기분분포를 파이차트로 그려줌 (CABasicAnimation, UIBezierPath 를 이용)
=> 커스텀을 위해서는.. Chart라이브러리로 변경하는게 나을듯 함.

#### 2. CalendarViewController
캘린더가 있는 뷰, 새로운 기록을 추가하거나, 기존 기록의 수정, 삭제가 가능<br>
<img src = "https://user-images.githubusercontent.com/69573768/145713536-b50d703d-6d30-421a-9d8c-b822405b65e6.png" width = "25%" height = "25%">

새로운 기록을 추가하거나 수정하는 부분<br>
<img src = "https://user-images.githubusercontent.com/69573768/144376133-f40c97d0-5993-44e2-a03a-718bda983164.png" width = "25%" height = "25%">

<img src = "https://user-images.githubusercontent.com/69573768/142857371-2c3dfa6c-e946-4baf-96c0-8e08e3ff9188.png" width = "25%" height = "25%">

<img src = "https://user-images.githubusercontent.com/69573768/142857377-4f7c0766-9dca-47d0-824c-54367af8889a.png" width = "25%" height = "25%">

데이터를 입력받기 위한 InputViewController를 만들고, 같은 VC를 동일하게 호출 하면서 구성<br>
데이터 저장은 singleton pattern으로 UserInputData 라는 클래스를 이용.<br>
모든 입력이 끝나면, saveContent() 함수를 간접적으로 호출해서 데이터를 저장<br>
본 화면에서 데이터가 업데이트 될때마다 notification을 post해서 필요한 부분에서 데이터와 뷰를 업데이트 <br>


#### 3. ListViewController
기록을 리스트 형태로 보여주는 뷰<br>
<img src = "https://user-images.githubusercontent.com/69573768/144376174-6b613053-e914-4311-a152-7f1e7763ef69.png" width = "25%" height = "25%">
<img src = "https://user-images.githubusercontent.com/69573768/144376493-9d29df86-d639-40d2-9ca2-5c3a8a9fd666.png" width = "25%" height = "25%">

custom한 pickerView를 통해, 원하는 년/월을 선택하면 해당 달의 기록을 fetch해서 리스트로 보여줄 수 있다.

#### 4. SettingViewController
앱에 필요한 각종 설정을 할 수 있는 뷰<br>
<img src = "https://user-images.githubusercontent.com/69573768/145713551-6147c0e0-b9df-453c-b409-fc20d8e05ab7.png" width = "25%" height = "25%">

- 한주의 시작요일 변경: 시작요일을 월/일 중 원하는 대로 설정가능
- 푸쉬 알림 설정: local notification을 이용하여 push alarm 을 구현할 예정 => 
특정시간 (10:00) 에 노티피케이션을 등록하도록 구현하였음. 그리고 해당 스위치를 건들때마다 앱의 설정화면으로 이동하도록 하였다. <br>
scene delegate.swift에서 앱이 foreground로 올때마다, 알림에 대한 설정을 확인해서 스위치를 업데이트 하였다.
- 오픈소스 라이센스 & 버전: 앱의 버전정보와 사용한 오픈소스를 명시함



#### 11/22일 (월) 기준 더 수정해야 할것

1. tab bar 아이콘의 color와 image 꾸미기  => 완료
2. InputViewController의 기분을 고르는 화면 아이콘 디자인을 바꾸기, 너무 별로다  => 이미지 변경완료
3. AnalysisViewController가 너무 허전하다.. 추가할게 있는지 생각해보기   => 기존 잡다한 문자 제거
4. 로컬 push Notification 구현. switch가 on일경우 정해진 시간 (9시? 10시? 11시?) 에 유저에게 push 보내기  => 완료
5. launch screen, app icon 생각하기!   => 완료
6. 마지막으로 테스트 플라이트로 주변사람들에게 의견 물어보기 (어느정도 봐줄만 해지면 출시하자!)   => 진행중...

#### 12/12 (일) 업데이트
1. 아이폰만 지원
2. 라이크 모드 고정
3. 세로모드 고정
심사제출 완료.. 왜 배포 자동화를 하는지 알것 같다. 처음이라서 그런지 몰라도 일일히 하나하나 입력하기 너무 귀찮다..

진짜 기능도 기능인데.. UI/UX가 너무어렵다.. ㅠㅠ


추후 업데이트해야할 기능
- 기분 색 custom 가능하게
- 알람시간 custom 가능하게
- 다크모드 지원
- UI를 좀만더 예쁘게 하나하나 고쳐보자.. 너무 안예뻐!


