# 🧑‍💻 Team Project Coding Convention

## 1. 공통 규칙

- **들여쓰기**: 2칸(`space 2칸`)을 사용하여 코드의 가독성을 높입니다.  
- **주석 작성**: 주요 기능 및 복잡한 로직에는 **명확한 주석**을 반드시 작성합니다.

---

## 2. 코드 스타일

### 2.1 변수 및 함수 이름

- 변수/함수: `camelCase`  
- 클래스명: `kebab-case`  
- 파일명: `camelCase`

#### 주석 규칙
- 함수 선언 시, 기능과 사용하는 변수에 대해 간단한 주석 작성 필수

```tsx
function getData() {
  // data를 불러오는 함수
}
```

---

### 2.2 HTML/CSS 컨벤션

- **클래스명**: kebab-case 사용 (예: `game-card`)  
- **의미 있는 태그 및 시멘틱 구조 유지**

---

## 3. 파일 및 폴더 구조

### 3.1 파일 이름

- 파일명은 **camelCase** 사용

### 3.2 파일 경로

- `body` 내 자원 참조: **상대경로** 사용 (`./../../src`)
- `head` 내 자원 참조: **절대경로** 사용 (`/src/...`)

---

## 4. 브랜치 전략

- 브랜치 이름 형식:  
  `feature/이슈번호-주제(기능)-이니셜`  
  예시:

```bash
feature/43-teeniepinggame(UI)-000
```

---

## 5. 코드 리뷰

- 모든 Pull Request는 **최소 2명 이상 팀원의 리뷰**를 받아야 합니다.

---

## 6. 글꼴 사용

- **본문**: [넥슨 메이플스토리체](https://noonnu.cc/font_page/428#google_vignette)  
- **타이틀**: [한나는 열한살체](https://www.woowahan.com/fonts)
