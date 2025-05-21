# 숨은 티니핑 찾기
큐브 속에 숨어있는 티니핑을 맞추는 게임입니다.
총 3라운드로 구성되며, 난이도가 점점 상승합니다.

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
<img width="1063" alt="image" src="https://github.com/user-attachments/assets/703cf96d-fb01-4476-baf3-3ec8f9ab3a2f" /><br/>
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
- DOM 생성 및 상태 제어를 비동기 처리하여 안정적 렌더링  
- requestAnimationFrame 활용해 UI 흐름 자연스럽게 제어  
- CSS backdrop-filter, rgba, box-shadow 등을 활용한 글래스모피즘 UI 구현  
- 사용자의 연속 플레이를 위한 상태 저장 및 이어하기 기능 제공  
- 모듈 분리를 통해 게임 로직, 라운드 처리, 설정, 타입 등의 코드 유지보수성 향상  
- 접근성 고려한 키보드 탐색 및 피드백 구조 계획 중  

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