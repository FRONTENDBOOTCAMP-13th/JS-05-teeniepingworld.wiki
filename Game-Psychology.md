# 티니핑 유형 테스트 (심리테스트)


‘나는 어떤 티니핑 일까?’

답변을 고르면서 mbti와 티니핑을 확인 할 수 있는 **TypeScript** 기반 심리테스트

## 사용 기술


- Vite + TypeScript
- HTML5 / CSS3

## 주요 기능


- 질문과 답변 (답변은 총 두개로 이루어져 있음)
- 총 16개의 mbti와 티니핑으로 구성되어 있음
- 복사, 페이스북, 카톡 공유 기능
- 배경음악 ON/OFF

# 주요기능 설명
## 질문과 답변

- 총 12개의 질문과 그 안에서 2개의 답변을 선택하는 심리 테스트

## UI 요소

- 다시 테스트 하기 기능
- 사용자가 하다가 나갈 경우 자동으로 저장이 되기 때문에 이어하기가 가능

## API


- 복사하기 기능
- 페이스북 결과 공유
- 카카오톡 결과 공유

# 게임화면 미리보기


## 게임 시작 화면
<img src="https://github.com/user-attachments/assets/3cd097af-292e-4756-becd-7725e1837c45" width="600"/>


## Q&A 화면
<img src="https://github.com/user-attachments/assets/a8c6d0fd-d739-4d7c-ba6e-4730750026c3" width="600"/>


## 게임 결과 화면

<img src="https://github.com/user-attachments/assets/91982673-0593-4850-8303-2af8449cfac9" width="600"/>

<img src="https://github.com/user-attachments/assets/ade41044-e16a-4bca-92f2-9cf2fdd915a9" width="600"/>



# 핵심 로직 설명

## 질문 답변 데이터 저장

```jsx
 {
    id: 1,
    question:
      '프로젝트에서 갑자기 리더를 맡아달라는 말을 들었다. 당신의 속마음은?',
    answerData: [
      {
        answer: '왜 하필 나야..? 리더는 부담스러운데...😓',
        type: 'first',
        personality: 'I',
      },
      {
        answer: '오..할 기회가 생겼네? 잘 해보자!😎',
        type: 'second',
        personality: 'E',
      },
    ],
  },
```

## mbti별로 티니핑 데이터 저장

```jsx
{
    name: '파티핑',
    img: '/teenieping_img/partyping.webp',
    mbti: 'ENFP',
    char: '열정적인 활동가',
    tabContainer: {
      tab1: '창의적',
      tab2: '열정적',
      tab3: '자유로움',
      tab4: '공감력',
    },
    likeName: '요거핑',
    hateName: '삐뽀핑',
  },
```

## mbti별로 성격 데이터 저장

```jsx
{
    mbti: 'ENFP',
    ol: [
      {
        title: '에너지 넘치고 창의적임',
        li1: '항상 새로운 아이디어가 넘쳐나고, 다양한 가능성을 탐색하는 것을 좋아합니다.',
        li2: '틀에 박힌 것보다는 자유롭고 유연한 사고방식을 지향해요.',
      },
      {
        title: '사람과의 관계에서 에너지를 얻음',
        li1: '사람 만나는 걸 좋아하고, 자연스럽게 주변 분위기를 밝게 만드는 스타일입니다.',
        li2: '낯가림 없이 친화력이 뛰어나고, 누구와도 금방 가까워질 수 있어요.',
      },
      {
        title: '깊이 있는 대화와 감정 교류를 중시함',
        li1: '표면적인 대화보다 서로의 가치관이나 감정을 나누는 대화를 선호합니다.',
        li2: '공감 능력이 뛰어나고, 누군가 힘들어할 때 따뜻한 말과 행동으로 위로를 건넵니다.',
      },
      {
        title: '자율성과 모험을 즐김',
        li1: '새로운 경험, 도전, 모험을 좋아하며 단조로운 일상에 쉽게 지루함을 느낍니다.',
        li2: '계획보다는 즉흥적인 선택을 즐기고, 인생을 경험으로 채우려 해요.',
      },
      {
        title: ' 낙천적이고 유쾌함',
        li1: '긍정적이고 낙천적인 성격으로, 주변 사람들에게 활력을 불어넣는 존재입니다.',
        li2: '유머 감각도 뛰어나며, 분위기 메이커 역할을 자주 맡아요.',
      },
    ],
    p: {
      title: '💡 ENFP 주의할 점',
      li1: '다양한 것에 관심을 가지다 보니 집중력이 분산되고 실행력이 떨어질 수 있음',
      li2: '감정 기복이 클 수 있고, 감정에 따라 행동하는 경향이 있음',
      li3: '지나친 자유 추구가 일관성과 계획 부족으로 이어질 수 있음',
    },
  },
```

## 결과 출력 로직

```jsx
function getMbti(result: string[]) {
  // 각 성향별(E/N/F/P) 카운트 변수 초기화
  let cntE = 0;
  let cntN = 0;
  let cntF = 0;
  let cntP = 0;

  // 사용자의 선택 결과를 순회하며 각 성향 카운트
  for (let i = 0; i < 12; i++) {
    if (result[i] === 'E') {
      cntE++;
    }
    if (result[i] === 'N') {
      cntN++;
    }
    if (result[i] === 'F') {
      cntF++;
    }
    if (result[i] === 'P') {
      cntP++;
    }
  }

  // 각 성향별 카운트가 2개 이상이면 해당 알파벳, 아니면 반대 알파벳으로 MBTI 조합 생성
  let mainresult = '';
  if (cntE > 1) {
    mainresult += 'E';
  } else {
    mainresult += 'I';
  }

  if (cntN > 1) {
    mainresult += 'N';
  } else {
    mainresult += 'S';
  }

  if (cntF > 1) {
    mainresult += 'F';
  } else {
    mainresult += 'T';
  }

  if (cntP > 1) {
    mainresult += 'P';
  } else {
    mainresult += 'J';
  }
  return mainresult;
}
```
# 파일구조

```
/typescript
├── typescript  
|   |-- fixData.ts          # 질문 답변 데이터
|   |-- mainTypeTest.ts     # 질문 답변 데이터가 돌아가는 페이지
|   ├── pingData.ts         # 티니핑 정보 데이터
|   ├── pingExpData.ts      # mbti 성격 정보 데이터
|   ├── resultModal.ts      # 공유하기 기능
|   |-- resultType.ts       # 결과 페이지    
└── └── typeTestStart.ts.   # 시작 페이지 (오디오)  
```