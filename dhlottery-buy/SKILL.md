---
name: dhlottery-buy
description: >-
  동행복권(dhlottery.co.kr) 사이트에 자동 로그인하여 로또 6/45 번호를 조건별(합계 기반 추첨 등)로 생성하고
  실제 구매(예치금 결제), 영수증 캡처 사진 보관, 당첨 결과 확인(미당첨 시 영수증 삭제) 및
  구매 내역을 저장소 DB에 기록하는 독립형 워크플로우 스킬입니다.
---

# 동행복권 로또 6/45 번호 추첨 및 자동 구매 스킬 (dhlottery-buy)

이 스킬은 외부 프로그램이나 웹 대시보드 없이 독립적으로 실행되는 자동화 워크플로우입니다.
로또 6/45 번호를 사용자의 조건(합계 등)에 따라 다단계 추첨 방식으로 생성하고, 동행복권 공식 웹사이트에 접속하여 계정 로그인 후 실제 구매(예치금 결제)를 완료하며, 발권 영수증 이미지와 구매 내역을 스킬 Git 저장소 내 SQLite DB에 보관합니다. 또한 추첨 후 당첨 확인 시 미당첨일 경우 영수증 이미지를 자동 삭제하여 저장소 용량을 효율적으로 관리합니다.

## 1. 번호 추첨 방식 (기본 규칙)

사용자가 구체적인 6개 번호를 직접 지정하지 않고 번호 생성을 요청하거나 번호 합계 조건을 제시한 경우 아래의 규칙을 따릅니다.

### 1-1. 번호 합계가 1개 제시된 경우
1. 해당 합계를 만족하는 6개 번호 조합(1~45 범위 내 중복 없는 6개 숫자)을 무작위로 추출합니다.
2. 5개 조합씩 5회 반복하여 총 25개의 1차 후보 조합을 생성합니다.
3. 생성된 25개 후보 조합 중 5개를 무작위로 2차 추첨하여 최종 5게임(A~E)을 확정합니다.

### 1-2. 번호 합계가 2개 제시된 경우
1. 두 합계에 배정할 게임 수(총 5게임) 배치를 사용자에게 확인하거나 선택받습니다. (예: 합계 A 3개 + 합계 B 2개 또는 합계 A 2개 + 합계 B 3개)
2. 각 합계별로 해당 조건을 만족하는 6개 번호 조합을 5개씩 5회 반복하여 각각 25개씩(총 50개) 1차 후보 조합을 생성합니다.
3. 결정된 개수 배치에 맞추어, 각 25개 후보 풀에서 지정된 수량만큼 무작위로 2차 추첨하여 총 5게임(A~E)을 최종 확정합니다.

---

## 2. 동행복권 자동 구매 및 결제 절차

확정된 5게임(또는 지정된 1~5게임) 번호로 실제 구매를 진행합니다.

### 2-1. 계정 정보 로드
- 실행 환경의 `acc.env` 파일에서 ID와 비밀번호를 파싱합니다.
- 형식: `id: <계정ID>`, `pw: <비밀번호>` (콜론 `:` 또는 등호 `=` 구분 지원)

### 2-2. 동행복권 로그인
- **접속 URL**: `https://www.dhlottery.co.kr/login`
- **DOM 제어**:
  - `input#inpUserId`: 사용자 ID 입력 및 input/change 이벤트 발생
  - `input#inpUserPswdEncn`: 사용자 PW 입력 및 input/change 이벤트 발생
  - `button#btnLogin`: 클릭하여 로그인 제출
- **검증**: 메인 페이지(`https://www.dhlottery.co.kr/main`)로 정상 이동 및 세션 쿠키 획득 확인.

### 2-3. 로또 6/45 구매 화면 직접 진입 (iframe 우회)
- **중요**: `https://el.dhlottery.co.kr/game/TotalGame.jsp?LottoId=LO40`는 내부 iframe 접근 시 브라우저 Cross-Origin 보안 이슈가 발생할 수 있으므로 직접 구매 페이지로 이동합니다.
- **실제 접속 URL**: **`https://ol.dhlottery.co.kr/olotto/game/game645.do`** 로 직접 브라우저 이동.

### 2-4. 번호 선택 및 게임 슬롯 등록
- 선발된 게임 목록(최대 5게임, 각 6개 숫자)을 순차적으로 등록합니다.
- 각 게임마다:
  1. `input[name="check645num"]:checked` 항목이 있다면 `.click()`으로 전체 초기화.
  2. 선택할 6개 번호에 대해 `document.getElementById('check645num' + num).click()` 실행.
  3. `input#btnSelectNum` (확인 버튼) 클릭하여 슬롯(A~E)에 추가.
- 5게임 등록 후 슬롯 상태(`selectedGames`)에 A~E가 모두 지정되었는지 확인.

### 2-5. 구매하기 및 결제 확인 처리
- `button#btnBuy` (구매하기 버튼) 클릭.
- 구매 확인 레이어 모달 `div#popupLayerConfirm` 감지:
  - 확인 버튼(`popupLayerConfirm` 내 `value="확인"`인 `<input class="button lrg confirm">`) 클릭 또는 `closepopupLayerConfirm(true)` 실행.
- 최종 구매 영수증 레이어 `div#popReceipt` 확인:
  - 영수증 텍스트(회차, 발행일시, 선택 번호 목록, 결제 금액, 발권번호) 추출.
  - **영수증 스크린샷 캡처 및 이미지 파일 저장**: 영수증 모달 영역 또는 브라우저 화면을 캡처하여 `receipts/receipt_{round}_{YYYYMMDD_HHMMSS}.png` 파일로 보관.

---

## 3. 영수증 이미지 및 구매 내역 저장 (Git Repository 내 보관)

구매가 완료되면 발권 영수증 이미지와 구매 상세 내역을 스킬 Git 저장소 내에 영구 기록하여 형상 관리합니다.

### 3-1. 영수증 이미지 보관 경로
- **저장 디렉터리**: 스킬 디렉터리 내 `receipts/` (`dhlottery-buy/receipts/`)
- **파일명 규칙**: `receipt_{round}_{YYYYMMDD_HHMMSS}.png` (예: `receipt_1245_20261010_194422.png`)

### 3-2. SQLite DB 파일 구조
- **저장 위치**: 스킬 디렉터리 내 `history.db` (`dhlottery-buy/history.db`)
- **테이블**: `purchase_history`

```sql
CREATE TABLE IF NOT EXISTS purchase_history (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    round INTEGER NOT NULL,
    ticket_no TEXT,
    games JSON NOT NULL,
    amount INTEGER DEFAULT 5000,
    status TEXT DEFAULT '대기',
    purchased_at DATETIME NOT NULL,
    receipt_image TEXT,
    matched_results JSON,
    best_rank INTEGER
);
```

### 3-3. 데이터 기록
- 구매 성공 직후 발권 회차, 발권번호, 5게임 번호(JSON), 금액, 발권일시, 영수증 이미지 상대 경로(`receipt_image`)를 위 테이블에 INSERT합니다.

---

## 4. 당첨 여부 확인 및 영수증 이미지 정리 (미당첨 시 영수증 삭제)

추첨 결과 발표 후(매주 토요일 20:35 이후) 당첨 결과를 대조하고 사후 정리를 수행합니다.

### 4-1. 당첨 번호 대조
- 동행복권 공식 당첨 번호(1~6번째 번호 및 보너스 번호)를 조회합니다.
- `history.db`의 `purchase_history` 테이블에서 해당 회차의 구매 번호(5게임)를 불러와 대조하고 일치 번호 수 및 등수(1~5등)를 판정합니다.

### 4-2. 미당첨 시 영수증 이미지 삭제 처리
- **미당첨(낙첨)인 경우 (5게임 모두 5등 이상 미당첨)**:
  1. **구매 기록 유지**: `purchase_history`의 구매 레코드(회차, 번호, 금액, 일시 등)는 히스토리 보존을 위해 그대로 유지합니다.
  2. **영수증 이미지 파일 삭제**: 저장소 용량 절감 및 불필요한 증빙 파일 정리를 위해 `receipts/` 폴더 내 해당 회차의 영수증 이미지 파일(`receipt_{round}_*.png`)을 디스크에서 삭제합니다.
  3. **DB 영수증 경로 초기화**: `purchase_history` 테이블의 `receipt_image` 컬럼 값을 `NULL`로 업데이트하고, `status`를 `'미당첨'`으로 갱신합니다.
- **당첨인 경우 (1~5등 중 최소 1게임 이상 당첨)**:
  - 당첨 증빙을 위해 영수증 이미지 파일을 삭제하지 않고 그대로 보관 유지합니다.
  - `purchase_history` 테이블의 `status`를 `'당첨'`으로 갱신하고, `best_rank`와 `matched_results`를 상세 기록합니다.

### 4-3. Git 동기화
- 영수증 파일 삭제 및 DB 업데이트 내역을 Git commit 및 push하여 원격 저장소와 최신 상태를 동기화합니다.
