# 숨은 티니핑 찾기
큐브 속에 숨어있는 티니핑을 맞추는 게임입니다.
총 10라운드로 구성되며, 난이도가 점점 상승합니다.

## 기능 개요
- 라운드별 게임 시작 및 종료 처리
- 3개의 큐브 중 무작위 위치에 티니핑 배치
- 사용자 클릭 입력에 따라 정답 / 오답 판단
- 정답 시 다음 라운드 진행, 오답 시 결과 제공
- 배경음악, 효과음 on/off 설정 기능
- 매 라운드 종료 후 결과보기 클릭 시 누적 결과 출력

## 게임 흐름
1. 시작 화면  
게임 제목, 설명, 버튼(게임 설명 / 처음부터 / 이어하기) 표시  
<table>
  <tr>
    <td align="center" colspan="2">
<img width="700" alt="image" src="https://github.com/user-attachments/assets/7b0fca24-6ba3-4961-9eaf-681da27c5a9e" /><br/>
      <sub>시작 화면</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
<img width="1063" alt="image" src="https://github.com/user-attachments/assets/69189cd8-f973-47d1-8c40-57f9659fee65" /><br/>
      <sub>튜토리얼</sub>
    </td>
    <td align="center">
<img width="1006" alt="image" src="https://github.com/user-attachments/assets/443d006c-02d3-4f44-a0ff-1fbdd28cebd0" /><br/>
      <sub>환경설정</sub>
    </td>
  </tr>
</table>



2. 게임 진행 화면  
큐브 3개 렌더링  
티니핑 위치 초기 설정 → 큐브 섞기 → 사용자 선택  
정답/오답 피드백 후 다음 라운드 진행  
<table>
  <tr>
    <td align="center">
<img width="1063" alt="image" src="https://github.com/user-attachments/assets/8b466c53-4bca-45f3-94ef-273e2762307d" /><br/>
      <sub>정답 공개</sub>
    </td>
    <td align="center">
<img width="1063" alt="image" src="https://github.com/user-attachments/assets/dc85460c-f969-487e-b278-da27cde597ef" /><br/>
      <sub>큐브 섞기</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
<img width="700" alt="image" src="https://github.com/user-attachments/assets/b6769e1f-414e-4a82-8dc5-935e8aab79bd" /><br/>
      <sub>정답일 경우</sub>
    </td>
    <td align="center">
<img width="700" alt="image" src="https://github.com/user-attachments/assets/0d47425f-7387-4e2d-af87-b56078e024d6" /><br/>
      <sub>오답일 경우</sub>
    </td>
  </tr>
</table>

 
3. 결과 화면  
성공한 라운드 수, 총 시도 횟수 출력  
이어하기 버튼 활성화 
<table>
  <tr>
    <td align="center">
<img width="1063" alt="image" src="https://github.com/user-attachments/assets/5f03e2cd-bc4b-42f7-ab0d-c59bad33a1a7" /><br/>
      <sub>게임 결과</sub>
    </td>
    <td align="center">
<img width="1063" alt="image" src="https://github.com/user-attachments/assets/d4a32088-6fd1-42bc-9615-1d68411eacb0" /><br/>
      <sub>오답일 경우</sub>
    </td>
  </tr>
</table>

## 기술 포인트
**상태 기반 UI 제어** 
- localStorage에 저장된 게임 이력을 활용해 이어하기 버튼의 활성 여부를 조건부로 제어하여, 사용자의 실수 방지 및 UX 향상.  



**명확한 유틸 함수 및 타입 분리 설계**  
- 반복 로직과 타입을 별도 모듈로 분리함으로써 코드 구조의 명확성 확보 및 유지보수 편의성 향상.  

**사용자 설정에 따른 배경음 및 효과음 동적 제어**  
- 오디오 재생 여부를 설정값(BGM, SFX ON/OFF)에 따라 제어하여, 사용자의 몰입도를 높이는 사운드 피드백 제공.  

**정적 자원의 동적 불러오기 구현**  
- import.meta.glob을 활용해 이미지 리소스를 상황에 따라 동적으로 불러옴. 초기 로딩 최적화 및 유지보수성 향상에 기여.  

## 핵심 로직 설명


### 유저 선택 처리 및 시각적 피드백 로직
클릭된 요소(유저가 선택한 티니핑 큐브)의 이벤트 리스너를 통해 비동기적으로 선택 인덱스를 반환하고, 이후 로직(정답 체크, 다음 라운드 등)에서 활용할 수 있도록 설계됨.  
복제본(cloneNode)을 활용해, 클릭 이벤트가 붙은 원본 요소를 복제본으로 교체함으로써 해당 요소에 붙은 클릭 이벤트를 제거함. 이 방식으로 사용자가 한 번 큐브를 선택하면, 선택되지 않은 다른 큐브들의 클릭 이벤트도 모두 제거되어 더 이상 클릭할 수 없도록 막음.  
게임 진행 중 실시간 피드백과 인터랙션을 정교하게 구현할 수 있어 UX 향상 및 몰입도 증가에 기여함.  
선택 로직을 모듈화하여 테스트 가능성과 유지보수성을 높이고, 라운드별 반복 구조에도 재사용 가능하도록 구현함.  
```ts
/**
 * 유저의 선택을 처리하고 클릭된 요소를 기준으로 큐브를 열거나 복원하며 정답 여부를 출력합니다.
 *
 * @param {findTeenieping[]} arr - 선택 가능한 티니핑 객체 배열
 * @param {string} name - 선택된 티니핑 이름
 * @returns {Promise<number>} 선택된 인덱스를 반환하는 Promise
 */
export function handleSelection(arr: findTeenieping[], name: string) {
  return new Promise((resolve) => {
    arr.forEach((item) => {
      item.cloneDiv = item.getDiv?.cloneNode(true) as HTMLElement;
    });

    arr.forEach((item, idx) => {
      item.getDiv?.addEventListener('click', () => {
        if (item.getDiv) openCube(item, name);

        arr.forEach((otherItem) => {
          if (otherItem === item) return;
          if (otherItem.cloneDiv)
            otherItem.getDiv?.parentElement?.replaceChild(
              otherItem.cloneDiv,
              otherItem.getDiv,
            );
          otherItem.getDiv = otherItem.cloneDiv;
          otherItem.cloneDiv = otherItem.cloneDiv?.cloneNode(
            true,
          ) as HTMLElement;
        });

        resolve(idx);
      });
    });
  });
}
```

### 게임 결과 피드백 및 라운드 흐름 제어 로직
사용자의 선택이 정답인지 여부에 따라 결과 다이얼로그를 표시하고, 다음 게임 흐름(다음 라운드 또는 결과 화면)으로 자연스럽게 전환함.  
게임 내 핵심 상태 관리(정답 체크, 라운드 카운트, 결과 메시지 등)를 통합적으로 처리함으로써 게임 로직의 중심 역할을 수행함.  
올바른 시점에 효과음 재생 및 시각적 요소 적용을 통해 UX 일관성을 유지하고, 모듈화된 구조에서 결과 피드백을 독립적으로 관리함.  
```ts
/**
 * 게임 결과 다이얼로그를 표시하고, 사용자의 선택에 따라 결과를 resolve 합니다.
 *
 * @param {boolean} result - 라운드 성공 여부
 * @param {number} round - 현재 라운드 번호
 * @returns {Promise<number>} 1: 다음 라운드, 0: 결과 보기
 */
export async function showResultDialog(
  result: boolean,
  round: number,
): Promise<number> {
  const resultDialog = document.querySelector(
    '.result-dialog',
  ) as HTMLDialogElement;

  const showDialog = () => resultDialog?.showModal();
  const closeDialog = () => resultDialog?.close();

  ...

  if (result === true) {
    setSfx('6_1');

    if (dialogH2?.textContent) dialogH2.textContent = `${round}ROUND 성공`;

    const imgPath = getImage(`ayaPingSuccess`);
    if (dialogImg?.src) dialogImg.src = imgPath;

    // localStorage에 라운드 저장
    localStorage.setItem('history', JSON.stringify(++round));

    if (round === 11) {
      ...

    }
  } else {
    setSfx('6_2');
    ...

    // localStorage에 라운드 저장
    localStorage.setItem('history', JSON.stringify(round));
  }

  showDialog();
  return new Promise((resolve) => {
    dialogBtn1?.addEventListener('click', () => {
      closeDialog();
      resolve(1);
    });
    dialogBtn2?.addEventListener('click', () => {
      closeDialog();
      resolve(0);
    });
  });
}
```

### 큐브 셔플 로직
두 큐브를 랜덤으로 선택하여 위치를 서로 교환하는 애니메이션을 실행하고, 애니메이션 종료 후 실제 DOM 내 위치도 서로 바꾸는 기능을 수행함.  
- animateSwap 함수는 게임 컨테이너 내 .set 클래스 큐브들 중 두 개를 무작위로 선택하여 좌우로 움직이며 위치를 바꾸는 애니메이션을 지정된 시간 동안 실행함. 애니메이션 중 큐브가 겹치지 않도록 z-index를 조절하며, 완료 시 CSS transform 스타일을 초기화함과 동시에 changeLocation 함수를 호출해 두 큐브의 실제 DOM 위치를 서로 교환함.  
- changeLocation 함수는 두 큐브의 부모 요소와 인접 요소 정보를 활용해 DOM 트리 내에서 두 큐브의 위치를 서로 바꾸는 역할을 수행함.  

이 과정을 통해 시각적 효과와 실제 요소 배치를 동시에 변경하여 사용자에게 자연스러운 위치 교환 피드백을 제공하며, animateSwap 함수는 Promise를 반환해 애니메이션 종료 시점을 비동기로 알릴 수 있도록 설계됨.
```ts
/**
 * 큐브 두 개를 랜덤으로 선택하여 위치를 교환하는 애니메이션을 실행합니다.
 *
 * @param {number} duration - 애니메이션 지속 시간 (밀리초)
 * @returns {Promise<void>} 애니메이션 종료 시 완료되는 Promise
 */
export function animateSwap(duration: number) {
  return new Promise<void>((resolve) => {
    const gameContainer =
      document.querySelector<HTMLElement>('.game-container');

    const sets = gameContainer?.querySelectorAll<HTMLElement>('.set');

    if (typeof sets !== 'undefined') {
      const num1 = Math.floor(Math.random() * sets.length);
      const num2 =
        (num1 + Math.ceil(Math.random() * (sets.length - 1))) % sets.length;

      const cube1 = sets[num1];
      const cube2 = sets[num2];

      const loc1 = cube1.getBoundingClientRect();
      const loc2 = cube2.getBoundingClientRect();

      const distance = loc1.left - loc2.left;

      cube1.style.zIndex = '1';
      cube2.style.zIndex = '1';

      const animate = cube1.animate(
        [
          { transform: `translateX(0px) translateY(0px)`, offset: 0 },
          {
            transform: `translateX(${-distance / 2}px) translateY(20px)`,
            offset: 0.5,
          },
          {
            transform: `translateX(${-distance}px) translateY(0px)`,
            offset: 1,
          },
        ],
        {
          duration: duration,
        },
      );
      cube2.animate(
        [
          { transform: `translateX(0px) scale(1)`, offset: 0 },
          {
            transform: `translateX(${distance / 2}px) translateY(-20px)`,
            offset: 0.5,
          },
          { transform: `translateX(${distance}px) scale(1)`, offset: 1 },
        ],
        {
          duration: duration,
        },
      );

      cube1.style.zIndex = '0';
      cube2.style.zIndex = '0';

      animate.onfinish = () => {
        cube1.style.transform = '';
        cube2.style.transform = '';

        changeLocation(cube1, cube2);
        resolve();
      };
    }
  });
}

/**
 * 두 큐브의 DOM 위치를 서로 교환합니다.
 *
 * @param {HTMLElement} cube1 - 첫 번째 큐브 요소
 * @param {HTMLElement} cube2 - 두 번째 큐브 요소
 */
export function changeLocation(cube1: HTMLElement, cube2: HTMLElement) {
  const parent = cube1.parentElement;
  const next1 = cube1.nextElementSibling;
  const next2 = cube2.nextElementSibling;

  if (next1 !== null && next2 !== null) {
    parent?.insertBefore(cube1, next2);
    parent?.insertBefore(cube2, next1);
  } else if (next1 === null) {
    parent?.insertBefore(cube1, next2);
    parent?.appendChild(cube2);
  } else {
    parent?.appendChild(cube1);
    parent?.insertBefore(cube2, next1);
  }
}
```

### 게임 이어하기 기능 로직
로컬 스토리지에 저장된 이전 기록(history)을 기반으로 이어하기 버튼의 활성화 여부를 판단함.  
유효한 기록이 있을 경우에만 버튼을 활성화하여 불필요한 오류나 비정상 게임 시작을 방지하고, UX 흐름을 자연스럽게 이어감.  
```ts
/**
 * localStorage의 히스토리 값을 기반으로 이어하기 버튼의 활성화 여부를 설정합니다.
 *
 * - 히스토리 값이 2 이상 10 이하일 경우 버튼을 활성화합니다.
 * - 그렇지 않으면 버튼을 비활성화하고 스타일을 변경합니다.
 */
export function setContinueButtonDisabled() {
  const history = localStorage.getItem('history');
  const continueStartBtn =
    document.querySelector<HTMLButtonElement>('.continue-game-btn');

  if (continueStartBtn) {
    if (Number(history) < 2 || Number(history) > 10) {
      continueStartBtn.style.backgroundColor = 'var(--btn-disabled)';
      continueStartBtn.style.color = '#999';
      continueStartBtn.disabled = true;
      continueStartBtn.classList.remove('hovered');
    } else {
      continueStartBtn.style.backgroundColor = 'var(--btn-bg)';
      continueStartBtn.style.color = 'white';
      continueStartBtn.disabled = false;
      continueStartBtn.classList.add('hovered');
    }
  }
}
```

### 게임 시작 전 이미지 리소스 매핑 구조
라운드마다 필요한 티니핑 이미지를 동적으로 불러오는 함수.  
import.meta.glob을 활용해 빌드 타임에 리소스를 정적으로 등록하면서도, 런타임에서는 문자열 기반으로 접근할 수 있도록 설계.  
라운드별 이미지 변경이 필요한 게임에서 코드 유연성과 확장성을 높이는 데 기여함.  

```ts
/**
 * 지정한 이미지 이름을 기반으로 이미지 파일 경로를 반환합니다.
 *
 * @param {string} imgName - 가져올 이미지의 파일 이름 (확장자 제외)
 * @returns {string} 이미지 파일의 경로
 */
export function getImage(imgName: string) {
  const images: Record<string, unknown> = import.meta.glob(
    '/src/assets/findgame_img/*.WEBP',
    {
      eager: true,
      import: 'default',
    },
  );
  const imgPath = images[`/src/assets/findgame_img/${imgName}.WEBP`] as string;
  return imgPath;
}
```

### 효과음 설정에 따른 동적 재생 제어
라운드 시작, 성공/실패 등 특정 이벤트에 효과음을 추가하면서도, 사용자의 설정 상태(ON/OFF) 를 반영해 재생 여부를 제어함.  
사운드 효과는 피드백의 일부로 작용하여 몰입도 있는 게임 경험 제공에 기여함.  
```ts
/**
 * 효과음을 재생하거나 중지합니다.
 *
 * - 효과음 토글이 'ON'이면 지정된 효과음을 재생하고 볼륨을 설정합니다.
 * - 효과음 토글이 'OFF'이면 재생을 중지합니다.
 *
 * @param {string} audio_num - 재생할 효과음 파일 번호 (예: '01', '02' 등)
 */
export function setSfx(audio_num: string) {
  const audio = new Audio(`/findgame_bgm/findgame_${audio_num}.wav`);
  const sfxToggle = document.querySelector<HTMLSpanElement>('.sfx-toggle');

  if (sfxToggle?.textContent) {
    if (sfxToggle.textContent === 'ON') {
      audio.play();
      audio.volume = 0.2;
    } else {
      audio.pause();
    }
  }
}
```

### 게임 라운드 진행을 위한 상태 관리 객체 설계
각 라운드에서 등장하는 티니핑 캐릭터의 DOM 요소, 정답 여부, 복제 요소 등을 속성으로 관리.  
이를 통해 게임 로직 내에서 정답 판별, 시각적 복제, 효과 적용 등이 유기적으로 처리됨.  
```ts
/**
 * 티니핑 객체를 정의하는 인터페이스입니다.
 *
 * @interface findTeenieping
 * @property {HTMLElement} [getDiv] - 티니핑이 들어 있는 div 요소 (선택 사항)
 * @property {boolean} status - 정답 티니핑인지 여부를 나타냅니다.
 * @property {HTMLElement} [cloneDiv] - 복제된 div 요소 (선택 사항)
 */
export interface findTeenieping {
  getDiv?: HTMLElement;
  status: boolean;
  cloneDiv?: HTMLElement;
}
```


## 관련 파일
```
/typescript
├── findGame         
|   ├── findGame.ts         # 전체 게임 루프
|   ├── findGameMainUI.ts   # 세팅
|   ├── findGameRound.ts    # 라운드 진행 처리
|   └── findGameUtils.ts    # 유틸 함수 (랜덤, 타이머 등)
└── types         
    └── findGameTypes.ts    # 타입 정의
```
HTML/CSS: findGame.html, findGame.css

## 담당자
유시원 [@SiwonYoo](https://github.com/SiwonYoo)