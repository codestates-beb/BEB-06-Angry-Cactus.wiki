# Angry Cactus 규칙
## Discord 규칙

꾸준한 소통 필수!
* 매일 미팅
  - 오전 10시 짧은 회의
  - 오전 10시 ~ 오후 6시 라운지 채널
  - 저녁 6시 코드 리뷰
  - 저녁 9시 머지
* 태도 점검
  - 욕하지 않기
  - 짜증내지 않기
  - 포기하지 않기

## 커밋 메시지 규칙

커밋 메시지는 제목과 본문으로 나누어 집니다. 한 줄만 작성해도 설명이 충분하다면 제목만으로도 괜찮습니다. 하지만 어떤 변경 사항이 있는지 맥락과 설명이 필요하다면 본문을 작성할 수 있습니다. 다음은 제목과 본문을 작성하는 규칙입니다.

1. 제목과 본문을 한 줄 띄워 분리해 주세요.
2. 제목은 영문 기준 50자 이내로 적어주세요.
3. 제목 첫글자를 대문자로 적어주세요.
4. 제목 끝에 . 는 금지합니다.
5. 제목은 명령어로 작성합니다.
6. 본문은 50자마다 줄을 바꿔주세요.
7. 본문은 어떻게 변경했는지 보다 무엇을 변경했는지, 왜 변경했는지 에 맞추어 작성하세요.
<br>

* build : build system이나 외부의존성 npm 등에 변경이 있을떄.
* ci : CI configuration  files 와 script에 변경이 생겼을때.
* docs : documentation에만 변경이 생겼을때.
* feat : new feature 이 생겼을떄
* fix : bug fix 됬을때
* perf : 코드의 퍼포먼스가 높아졌을때
* refactor : fix 나 feat이 아닌데 리팩토링으로 코드를 수정했을때
* style : while-space, formatting, missing semi-colnes 등 코드의 의미에 영향을 미치지 않는 변화가 생겼을떄.
* test : 누락된 테스트를 추가하거나 기존의 테스트를 correcting 하는것.<br>

`git commit -m ‘fix : some error fixed’`


## Lint 규칙

semistandard 를 따릅니다.

주요 규칙
* space는 두 칸, 탭 사용 x
* 오직 single quote만 사용, 템플릿 리터럴은 표현식 사용할때만 사용하세요.
* var 는 사용하지 않습니다.
* 키워드 다음엔 스페이스 하나를 띄워주세요.
* 더 많은 정보는 https://standardjs.com/rules.html 를 참고하세요.
  - 위 링크의 룰에서 오직 한 가지만 예외입니다. 세미 콜론 사용을 허용합니다.
