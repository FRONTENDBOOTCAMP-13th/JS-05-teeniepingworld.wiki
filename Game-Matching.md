# 티니핑 카드게임

“티니핑 친구들을 찾아라!”  
기억력과 집중력을 테스트하는 **TypeScript 기반 미니게임**입니다.  

## 사용 기술 스택
- Vite + TypeScript
- HTML5 / CSS3

## 주요 기능
- 난이도 선택 (쉬움 / 보통 / 어려움)
- 제한 시간 내 카드 짝 맞추기
- 점수 및 쌍 매칭 UI
- 게임 시작/종료 애니메이션
- 배경음악 ON/OFF


<br><br>

# 주요 기능 설명

## 난이도 선택
- 6쌍 / 8쌍 / 12쌍 선택 → 카드 수 동적 생성

## 카드 매칭
- 동일한 카드 2장 클릭 → 자동 판별
- 성공 시 애니메이션 출력 + 점수 증가

## UI 요소
- 타이머, 점수, 찾은 쌍 개수 실시간 업데이트
- 게임 종료 시 팝업 및 다시 시작 기능

## 애니메이션
- 카드 뒤집기 (`flip`) 효과
- 매칭 성공 시 티니핑 “고마워요~” 애니메이션 출력

<br><br>


# 게임 화면 미리보기

## * 게임 시작 화면  
<img src="https://github.com/user-attachments/assets/62ef8282-41f4-4bdf-899b-144302c87e3b" width="600"/>

## * 카드 매칭 중  
<img src="https://github.com/user-attachments/assets/33d5ca67-4d02-4440-b901-f416073d070d" width="600"/>

## * 게임 종료 배너  
<img src="https://github.com/user-attachments/assets/c6b9c268-b878-4900-8a1d-e3e5a1ce7882" width="600"/>


<br><br>

# 티니핑 카드게임 - TypeScript 핵심 로직 설명

## 메인 흐름

1. 난이도 정보는 `sessionStorage.getItem("level")`에서 불러옴  
2. 난이도에 따라 카드 쌍 수(`cardCount`) 결정  
3. `gameInit(cardCount)` → 카드쌍 데이터 배열 생성  
4. `cardShuffle()`로 카드 섞기  
5. `cardSetting()`으로 DOM에 카드 렌더링 및 이벤트 연결  
6. 게임 시작 시 `startTimer()` 호출, 시간 흐름과 점수 계산 시작  
7. 카드 클릭 → `cardClick()` → `checkMatch()`에서 매칭 판별

---

## 카드 생성 및 섞기

```ts
function gameInit(count: number): cardData[] {
  const cards: cardData[] = [];
  for (let i = 1; i <= count; i++) {
    const value = `card-${i}`;
    const src = pingSrc[i];
    cards.push({ id: 2 * i - 1, value, src });
    cards.push({ id: 2 * i, value, src });
  }
  return cards;
}

function cardShuffle(inputCards: cardData[]): cardData[] {
  for (let i = inputCards.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [inputCards[i], inputCards[j]] = [inputCards[j], inputCards[i]];
  }
  return inputCards;
}
```

## 카드 DOM 생성
```ts
function addCard(data: cardData) {
  const div = document.createElement('div');
  div.dataset.id = data.id.toString();
  div.dataset.value = data.value;
  div.classList.add('card');
}
```

## 카드 클릭 및 매칭 판별
```ts
function cardClick(card: HTMLElement) {
  if (card.classList.contains('flip') || flipCheck.length >= 2) return;

  card.classList.add('flip');
  flipCheck.push(card);

  if (flipCheck.length === 2) checkMatch();
}

function checkMatch() {
  const [card1, card2] = flipCheck;
  if (card1.dataset.value === card2.dataset.value) {
    card1.classList.add('checked');
    card2.classList.add('checked');
    correct();
  } else {
    setTimeout(() => {
      card1.classList.remove('flip');
      card2.classList.remove('flip');
    }, 600);
  }
  flipCheck = [];
}
```

## 타이머 로직
```ts
function startTimer(time: number): number {
  const timeId = setInterval(() => {
    time--;
    if (time < 0) {
      clearInterval(timeId);
      gameover();
      openbanner();
    }
  }, 1000);
  return timeId;
}
```

### 티니핑 찬스(힌트 기능)
```ts
function cardAllTurn(setTime = 1500) {
  cards.forEach((card) => {
    card.classList.add('turn');
    setTimeout(() => card.classList.remove('turn'), setTime);
  });
}

```

## sound on/off
```ts
bgmBtn.addEventListener('click', function () {
  isMuted = !isMuted;
  bgm.muted = isMuted;
});
```



🔗 [홈으로 돌아가기](Home)  

> 이 문서는 멋쟁이사자처럼 13기 5팀 Type5cript의 협업 규칙을 정리한 문서입니다.  