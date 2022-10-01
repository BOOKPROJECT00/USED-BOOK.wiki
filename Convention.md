# Commit Message
커밋메세지의 맨 앞에는 의미를 고려하여, 아래에 적혀있는 메세지를 추가한다.
* Feat: 새로운 기능 추가
* Fix: 버그 수정
* Design: CSS 수정 등 사용자 UI 디자인 변경
* !BREAKING CHANGE: 커다란 API 변경
* !HOTFIX: 치명적인 버그 긴급 수정
* Style: 코드 포맷팅, 세미콜론 누락 등(기능적인 수정이 없는 경우)
* Refactor: 코드 리팩토링
* Comment: 주석 추가 및 수정
* Docs: 문서 수정
* Test: 테스트 추가, 테스트 리팩토링
* Chore: 빌드 테스트 업데이트, 패키지 매니저 설정 등 (직접적인 코드 변경은 아닌 여러 일들)
* Rename: 파일/폴더명 수정 또는 이동
* Remove: 파일 삭제

# Coding Convention
코딩컨벤션은 아래의 경우들에 맞는 규칙을 적용하여 작성한다.
* 들여쓰기: 공백2칸
* 따옴표: ""(쌍따옴표)
* 변수명
  * 클래스명: 케밥케이스(kebab -case),
  * 예시) class= "section-product"
  * 변수명, 함수명: 카멜케이스(camelCase),
  * 예시) let userName = "jayss" function addTodo() {... }
  * 상수: 영문 대문자 스네이크케이스(SNAKE_CASE),
  * 예시) const API_KEY = "@!*#&%"
  * 뷰파일명: 파스칼케이스(PascalCase)
  * 예시) TodoItem.vue

