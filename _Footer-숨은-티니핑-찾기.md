# 숨은 티니핑 찾기
큐브 속에 숨어있는 티니핑을 맞추는 게임입니다.
총 3라운드로 구성되며, 난이도가 점점 상승합니다.

## 기능 개요
- 라운드별 게임 시작 및 종료 처리
- 티니핑 큐브 이미지 랜덤 출력
- 사용자 정답 선택 및 피드백 (정답 / 오답)
- 효과음 및 배경음악 설정 기능
- 점수 누적 및 최종 결과 출력

## 게임 흐름
1. 시작 화면  
튜토리얼: 게임 안내
환경설정: 효과음 / 배경음 설정 가능  
<table>
  <tr>
    <td align="center" colspan="2">
<img width="1063" alt="image" src="https://github.com/user-attachments/assets/7b0fca24-6ba3-4961-9eaf-681da27c5a9e" /><br/>
      <sub>시작 화면</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img width="700" alt="image" src="https://github.com/user-attachments/assets/75dc15e7-fa6f-4d95-87b8-e0563ef5f172" /><br/>
      <sub>튜토리얼</sub>
    </td>
    <td align="center">
<img width="700" alt="image" src="https://github.com/user-attachments/assets/88907951-d750-4b1a-a332-77b61b24f3f6" /><br/>
      <sub>환경설정</sub>
    </td>
  </tr>
</table>



2. 게임 진행  
큐브 속 티니핑 이미지 표시  
사용자 선택 → 정답 여부 확인  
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
</table>


3. 결과 처리  
정답일 경우: "정답입니다!"  
오답일 경우: "오답입니다!" + 정답 공개  
<table>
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


4. 게임 종료  
전체 점수 표시  
다시 시작 / 메인으로 돌아가기 버튼 제공  

## 기술 포인트
TypeScript 기반 로직 설계  
import.meta.glob을 통한 동적 이미지 로딩  
Audio 객체를 통한 사운드 제어  
setTimeout과 Promise로 구성된 단계별 게임 흐름  

## 관련 파일
```
/findGame
├── findGame.ts         # 전체 게임 루프
├── findGameRound.ts    # 라운드 진행 처리
├── findGameUtils.ts    # 유틸 함수 (랜덤, 타이머 등)
├── findGameTypes.ts    # 타입 정의
└── findGameSound.ts    # 사운드 관리
```
HTML/CSS: findGame.html, findGame.css

## 담당자
유시원 [@SiwonYoo](https://github.com/SiwonYoo)