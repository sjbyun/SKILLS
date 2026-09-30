---
name: dhlottery-buy
description: >-
  동행복권(dhlottery.co.kr) 사이트에 자동 로그인하여 로또 6/45 번호(1~5게임)를 자동 선택하고
  실제 구매(예치금 결제)를 완료하는 워크플로우입니다. 사용자가 로또 자동 구매, 동행복권 로또 구매,
  번호 조합으로 로또 구매를 요청할 때 사용합니다.
---

# 동행복권 로또 6/45 자동 구매 스킬 (dhlottery-buy)

이 스킬은 동행복권 공식 웹사이트에 접속하여 계정 로그인 후 로또 6/45를 자동으로 구매하는 절차를 정의합니다.

## 실행 절차 및 가이드

### 1. 계정 정보 로드
- 프로젝트 루트 또는 실행 환경의 `acc.env` 파일에서 ID와 비밀번호를 안전하게 파싱합니다.
- 형식: `id: <계정ID>`, `pw: <비밀번호>` (콜론 `:` 또는 등호 `=` 구분 지원)

### 2. 동행복권 로그인
- **접속 URL**: `https://www.dhlottery.co.kr/login`
- **DOM 제어**:
  - `input#inpUserId`: 사용자 ID 입력 및 input/change 이벤트 발생
  - `input#inpUserPswdEncn`: 사용자 PW 입력 및 input/change 이벤트 발생
  - `button#btnLogin`: 클릭하여 로그인 제출
- **검증**: 메인 페이지(`https://www.dhlottery.co.kr/main`)로 정상 이동 및 세션 쿠키 획득 확인.

### 3. 로또 6/45 구매 화면 직접 진입 (iframe 우회)
- **중요**: `https://el.dhlottery.co.kr/game/TotalGame.jsp?LottoId=LO40`는 내부 iframe(`https://ol.dhlottery.co.kr/...`) 접근 시 브라우저 Cross-Origin 보안 오류가 발생하므로 사용하지 않습니다.
- **실제 접속 URL**: **`https://ol.dhlottery.co.kr/olotto/game/game645.do`** 로 직접 브라우저 이동.

### 4. 번호 선택 및 게임 슬롯 등록
- 사용자로부터 전달받은 게임 목록(최대 5게임, 각 6개 숫자)을 순차적으로 등록합니다.
- 각 게임마다:
  1. `input[name="check645num"]:checked` 항목이 있다면 `.click()`으로 전체 초기화.
  2. 선택할 6개 번호에 대해 `document.getElementById('check645num' + num).click()` 실행.
  3. `input#btnSelectNum` (확인 버튼) 클릭 → 우측 선택 번호 확인(A~E 슬롯)에 추가.
- 5게임 등록 후 슬롯 상태(`selectedGames`)에 A~E가 모두 지정되었는지 확인.

### 5. 구매하기 및 결제 확인 처리
- `button#btnBuy` (구매하기 버튼) 클릭.
- 구매 확인 레이어 모달 `div#popupLayerConfirm` 감지:
  - 확인 버튼(`popupLayerConfirm` 내 `value="확인"`인 `<input class="button lrg confirm">`) 클릭 또는 `closepopupLayerConfirm(true)` 실행.
- 최종 구매 영수증 레이어 `div#popReceipt` 확인:
  - 회차, 발행일시, 선택 번호 목록, 결제 금액(5,000원)을 캡처/추출하여 사용자에게 결과 보고.
