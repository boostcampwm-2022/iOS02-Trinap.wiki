# 290km의 Ground Rule

## 규칙

- 개인 사정이 있을 경우 늦어도 하루 이틀 전에는 이야기한다.
- 코어 타임 내에는 캠을 켜는 것을 기본으로 한다.
- 한 주제로 20분 이상 토론하지 않는다.
- 한 시간 이상 고민하는 경우 도움 청하기.

## 데일리 스크럼 & 회의

- 규칙
    - 허들에서 진행한다.
    - 매일 아침 열 시에 진행한다.
    - 스크럼 마스터는 매주 월요일마다 정하고, 돌아가면서 맡는다.
    - 스크럼 마스터는 스크럼 내용을 요약하여 Github Wiki에 기록한다.
- 스크럼 내용
    - 트러블 슈팅을 팀원들과 공유하고 Github Wiki에 기록한다.
    - 전 날까지 마무리한 자신의 작업 상황을 공유한다.
    - 자신의 상태도 공유한다.(1 ~ 10 점으로 공유)

## 개발

- 데일리스크럼 때 언제까지 끝낼 수 있을지 정하고, PR 날리기 전에 몇시까지 날릴 수 있겠다 논의
- 스크럼 전까지 팀원의 코드를 읽고, PR에 코드 리뷰를 남긴다.
- PR은 2개 이상의 코드 리뷰가 있어야 merge가 가능하다.

## 컨벤션

### 코딩 컨벤션
    
```swift
// 내장 프레임워크
import UIKit

// 서드파티 프레임워크
import SwiftyColor
import SwiftyImage
import Then
import URLNavigator

class SomeClass {
  
	// UI (View)

  // Properties

  // Computed Properties

  // Init

  // Methods
}

// MARK: - @objc Methods
extension ViewController {}

// MARK: - Bind ViewModel
extension ViewController {}

class S {

	// MARK: - Properties
	let a = 1

	// MARK: - Methods
	func foo() {
		//...
	}
}
```

### 프로그래밍 권장사항

- `self`는 다 쓴다.
- `final`은 상속이 필요하지 않은 class에 모두 명시한다.
- 프로토콜을 적용할 때는 `extension`을 만들어 관련된 메서드 구현한다.
- 컬러의 경우 `Assets.xcassetes`에 등록 후, `UIColor`의 `extension`으로 관리한다.
- 클래스는 한 줄 띄우고, 메소드는 띄우지 않고 바로 작성한다.
- 모듈 임포트는 알파벳 순으로 정렬한다. 
내장 프레임워크를 먼저 임포트하고, 빈 줄로 구분하여 서드파티 프레임워크를 임포트한다.
    
## 커밋 컨벤션
    
커밋은 다음 형태로 작성합니다.

<aside>
👉 (이슈 번호) keyword: 커밋 메시지
</aside>

- `fix: 버그, 오류 해결`
- `chore: 코드 수정, 내부 파일 수정 등 잡일 모두`
- `add: Asset 추가, 라이브러리 추가, 새로운 파일 생성`
- `feat: 새로운 기능 구현`
- `remove: 쓸모없는 코드, 파일 삭제`
- `docs: README, WIKI 등의 문서 개정`
- `style: 뷰 관련 작업`
- `move: 프로젝트 내 파일 이동`
- `rename: 파일 이름 변경`
- `refactor: 동작 결과는 같으나 코드 자체 전면 수정 및 성능 개선`
- `test: 테스트와 관련된 모든 활동, 테스트 코드 추가, 테스트 코드 수정`
    
## PR 컨벤션

PR 메시지는 다음과 같이 작성한다.

<aside>
👉 PR 이름

- 이슈 1
    - 작업 사항 1
    - 작업 사항 2
- 특이사항
</aside>

- Reviewer는 자신을 제외한 팀원 3명을 추가한다.
- Assignee는 자신을 추가한다.
- PR에서 개발한 기능에 맞는 레이블을 추가한다.
- 주석 처리된 부분은 모두 제거한다.