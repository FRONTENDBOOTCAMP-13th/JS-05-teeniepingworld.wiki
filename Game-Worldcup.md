# 티니핑 이상형 월드컵
티니핑 이상형 월드컵은 귀여운 티니핑 캐릭터들 중에서 나만의 최애를 선택하는 TypeScript 기반 토너먼트 게임입니다.

## 사용 기술 스택
- Vite + TypeScript
- HTML5 / CSS3

## 주요 기능
🏆 토너먼트 시스템
- 라운드 선택: 8강 / 16강 / 32강 / 64강 토너먼트
- 랜덤 매치업: Fisher-Yates 알고리즘으로 공정한 대진표 생성
- 실시간 진행률: 프로그레스 바로 게임 진행 상황 표시
- 배경음악 BGM on/off

🦁 이스터에그 기능
- 히든 캐릭터: 특정 요소 클릭으로 특별 캐릭터 해금
- 상태 관리: 이스터에그 활성화 상태 추적 및 초기화

## 게임 화면 미리보기
### 🎮 게임 시작 화면<br>
<img width="500" alt="image" src="https://github.com/user-attachments/assets/de7a7e04-830e-4d5c-a4b4-480699bfdc39" />

라운드 선택 모달<br>
<img width="500" alt="image" src="https://github.com/user-attachments/assets/53076dc2-eebb-447d-843a-c434d872ce27" />

### ⚔️ 토너먼트 진행 중<br>
<img width="500" alt="image" src="https://github.com/user-attachments/assets/d16d6aa9-96de-4f8e-b581-daeeebc5db85" />

### 🏆 우승자 발표<br>
<img width="500" alt="image" src="https://github.com/user-attachments/assets/96930a4f-c307-475c-be19-909ee2d73300" />

## 주요 특징
### 🔄 상태 관리
게임 상태: 현재 라운드, 매치 인덱스, 플레이어 배열 등 체계적 관리
이스터에그 상태: 히든 캐릭터 활성화 여부 추적
BGM 상태: 재생/정지 상태를 페이지 전환 시에도 유지

### 🎨 UI/UX 개선
로딩 인디케이터: 이미지 프리로딩 진행률 표시
부드러운 애니메이션: CSS transition과 setTimeout을 활용한 자연스러운 화면 전환
반응형 디자인: 다양한 화면 크기 대응

### 📱 사용자 경험
브라우저 정책 대응: 자동재생 차단 시 사용자 상호작용 유도
에러 처리: 이미지 로드 실패, 오디오 재생 오류 등 graceful handling
접근성: ARIA 라벨, 키보드 네비게이션 지원

## 핵심 로직 설명
### 게임 시작 및 캐릭터 선택
```typescript
function getRandomTeeniepings(count: number): Teenieping[] {
  // likelion 클릭 상태 확인
  const likelionStatus = getIsLikelionClicked();
  
  if (likelionStatus) {
    // 히든 캐릭터 우선 추가
    selected = [...getSpecialCharacters()];
  }
  
  // Fisher-Yates 셔플로 공정한 랜덤 선택
  return shuffleArray(selectedTeeniepings);
}
```

### 이미지 프리로딩 시스템
```typescript
async function preloadImages(imageUrls: string[]): Promise<void> {
  const loadPromises = imageUrls.map(url => {
    return new Promise<void>((resolve) => {
      if (imageCache.has(url)) {
        resolve();
        return;
      }
      
      const img = new Image();
      img.onload = () => {
        imageCache.set(url, img);
        resolve();
      };
      img.src = url;
    });
  });
  
  await Promise.all(loadPromises);
}
```

### BGM 싱글톤 관리
```typescript
class BgmPlayer {
  private static instance: BgmPlayer;
  
  public static getInstance(): BgmPlayer {
    if (!BgmPlayer.instance) {
      BgmPlayer.instance = new BgmPlayer();
    }
    return BgmPlayer.instance;
  }
  
  // DOM 변경 감지로 동적 버튼 생성
  private observeDomChanges(): void {
    const observer = new MutationObserver(() => {
      this.searchAndSetupBgmControls();
    });
    observer.observe(document.body, { childList: true, subtree: true });
  }
}
```

### 매치 진행 및 토너먼트 로직
```typescript
function handleCharacterSelection(event: Event): void {
  const selectedNo = target.dataset.no;
  const [character1, character2] = getCurrentMatch();
  
  // 승자/패자 결정
  const winner = selectedNo === character1.no.toString() ? character1 : character2;
  const loser = winner === character1 ? character2 : character1;
  
  // 게임 기록 업데이트
  gameState.gameHistory.matchups.push({ round: gameState.currentRound, winner, loser });
  gameState.winners.push(winner);
  
  // 다음 매치 진행
  setTimeout(() => displayCurrentMatch(), 600);
}
다음 라운드 준비
typescriptfunction prepareNextRound(): void {
  gameState.currentRound++;
  const roundName = gameState.totalRounds / Math.pow(2, gameState.currentRound - 1);
  
  // 우승자들을 다시 셔플하여 다음 라운드 플레이어로 설정
  gameState.players = shuffleArray([...gameState.winners]);
  gameState.winners = [];
  gameState.matchIndex = 0;
}
```
🔗 [홈으로 돌아가기](https://github.com/FRONTENDBOOTCAMP-13th/JS-05-teeniepingworld/wiki/Game-Worldcup/main.html)
이 문서는 멋쟁이사자처럼 13기 5팀 Type5cript의 협업 프로젝트입니다.