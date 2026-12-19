
<p align="center">
  <a href="https://fe-7-project-3-team-2.vercel.app/posts/all" target="_blank">
    <img width="522" height="224" alt="image" src="https://github.com/user-attachments/assets/8884b8a1-73ea-4311-91fa-f4f944a71056" />
  </a>
</p>

# 🗣 핫 포테이토 (HOT POTATO)

뜨거운 감자 같은 이슈들을 직접 만들고 투표하며, 댓글과 실시간 채팅을 통해 열띤 소통을 이어갈 수 있는 양자택일 밸런스 게임 커뮤니티 서비스

---

## 📸 서비스 미리보기
> _현재 서비스 중단 상태입니다. 아래 시연 화면으로 서비스를 대신 확인해 주세요._

### 1️⃣ 주제 선택 (메인 페이지)
<img width="800" height="474" alt="main-page-gif" src="https://github.com/user-attachments/assets/ef869776-15f5-4ffb-9211-62ab73a9253a" />

- 메인 페이지에서 관심 있는 주제를 골라 글 목록으로 이동합니다.

### 2️⃣ 피드와 투표
<img width="800" height="474" alt="vote-page-gif" src="https://github.com/user-attachments/assets/8a20e5c8-dcf1-42e4-9860-fcc60c129807" />

- 피드 형식으로 글을 훑어보다가 선택지에 투표합니다.
- 투표 직후 선택지별 득표 비율이 표시됩니다.

### 3️⃣ 글쓰기
<img width="800" height="474" alt="write-page-gif" src="https://github.com/user-attachments/assets/21db8011-d389-436b-a884-89229114ef37" />

- 두 가지 선택지로 밸런스 게임 글을 작성합니다.
- 사진을 추가하고 삭제할 수 있습니다.

### 4️⃣ 실시간 알림과 채팅
<img width="800" height="628" alt="chat-gif" src="https://github.com/user-attachments/assets/6ba3641d-d440-49ae-83b6-392b75a827bd" />

- 내 글에 반응이 달리거나 채팅이 오면 새로고침 없이 바로 알림이 뜹니다.
- 실시간으로 채팅이 이어집니다.

### 신고하기
<img width="1768" height="836" alt="report-post-modal" src="https://github.com/user-attachments/assets/35a5f227-4fd5-4656-b35e-04cc16254b28" />

- 더보기 메뉴에서 신고 사유(최대 150자)를 적어 게시글과 댓글을 신고할 수 있습니다. 무분별한 신고를 막는 안내 문구도 함께 보여 줍니다.

---

## 1️⃣ 프로젝트 개요

### 📖 소개

선뜻 답하기 어려운 논쟁거리를 의미하는 '뜨거운 감자' 라는 표현으로부터 시작된 "핫 포테이토" 는 양자택일 밸런스 게임에 특화된 커뮤니티 입니다.
사용자가 직접 논쟁거리를 만들어 올리면 다른 사용자들이 투표하며 결과를 확인할 수 있습니다.
또한 해당 결과를 달린 댓글과 실시간 채팅을 통해 의견을 나누며 대화할 수 있습니다.

- **개발 기간**: 2025.09.15 ~ 10.24 (약 5주)
- **서비스 링크**: [핫 포테이토 바로가기](https://fe-7-project-2-team-1.vercel.app/)
- **레포지토리**: [Frontend](https://github.com/prgrms-fe-devcourse/FE7-PROJECT2-TEAM-1) | Backend: Supabase 사용

### ✅ 주요 기능
- **밸런스 게임**: 두 가지 선택지를 가진 논쟁 주제를 직접 만들어 올립니다.
- **투표와 결과 확인**: 투표한 뒤 선택지별 득표 비율을 바로 확인합니다.
- **댓글**: 선택 이유를 설명하고 토론합니다. 댓글에 내가 고른 선택지가 뱃지로 함께 표시됩니다.
- **실시간 채팅**: 같은 관심사를 가진 사용자들이 주제별 채팅방에서 바로 대화합니다.
- **알림**: 작성한 글의 반응이나 새 채팅이 오면 실시간으로 알려 줍니다.
- **주제별 분류**: 게시글과 채팅방이 모두 주제(예: 연애, 음식, 직장, 학교)별로 나뉩니다. 관심 있는 주제의 글과 대화에 바로 들어갈 수 있습니다.

### 🔎 팀원 소개
| 이름 | 역할 | 담당 업무 |
| --- | --- | --- |
| 송주원 ([@singilwon](https://github.com/singilwon))  | 팀장 | 검색 페이지, 헤더, 모달 관리 |
| 안수민 ([@mandububsa](https://github.com/mandububsa))  | 팀원 | 게시글 투표 및 댓글 기능, 메인 페이지 |
| 변수연 ([@varYeon](https://github.com/varYeon)) | 팀원 | 디자인, 글 작성 및 푸터, 메인 페이지 |
| 이현준 ([@leehyunjun97](https://github.com/leehyunjun97)) | 팀원 | DB 작성 주도, 프로필 페이지, 로그인/회원가입, 알림 및 채팅 기능 |

---

## 2️⃣ 기술 스택
<img width="416" height="256" alt="image" src="https://github.com/user-attachments/assets/1070d31f-eb36-4f1e-b2a3-72e874ee7388" />

### 🖥 프론트엔드
| 분류        | 기술                                               |
| --------- | ------------------------------------------------ |
| Framework | React 19.2, Vite (rolldown-vite), React Compiler |
| Language  | TypeScript 5.8                                   |
| Routing   | React Router 7                                   |
| Styling   | Tailwind CSS v4                                  |
| 전역 상태 관리  | Zustand 5, Immer                                 |
| HTTP 통신   | Axios                                            |
| BaaS      | Supabase (Auth, Database, Realtime)              |
| 유틸 / UI   | date-fns, react-toastify, vite-plugin-svgr       |

### 🛠 개발 환경 & 협업 도구
| 분류    | 기술                     |
| ----- | ---------------------- |
| 코드 품질 | ESLint v9, Prettier v3 |
| 협업    | GitHub, Notion, Zep    |
| 배포    | Vercel                 |

---

## 3️⃣ 개발 환경 설정

### 📋 요구 사항

- **Node.js**: `>= 18.0.0`
- **패키지 매니저**: `npm`
- **추천 IDE 플러그인**: ESLint, Prettier, Tailwind CSS IntelliSense

### 🚀 설치 및 실행
```bash
# 1. 저장소 클론
git clone https://github.com/prgrms-fe-devcourse/FE7-PROJECT2-TEAM-1.git
cd FE7-PROJECT2-TEAM-1

# 2. 패키지 설치
npm install

# 3. 환경변수 설정
# .env 파일에 Supabase URL / Key를 입력합니다.

# 4. 개발 서버 실행
npm run dev
```

### 📜 주요 스크립트
| 명령어             | 설명              |
| --------------- | --------------- |
| npm run dev     | 개발 서버 실행        |
| npm run build   | 타입 체크 후 프로덕션 빌드 |
| npm run preview | 빌드 결과 미리보기      |
| npm run lint    | ESLint 검사       |
| npm run format  | Prettier 포맷팅    |

---

## 4️⃣ 프로젝트 구조

```
src/
├── api/            # API 설정
├── assets/         # 이미지, 아이콘 등 정적 파일
├── components/     # alarm, chat, common, infinite-scroll, loading, modal, routes, toast
├── constants/      # 상수
├── css/            # 전역 스타일, 폰트
├── layouts/        # 공통 레이아웃
├── pages/          # auth, home, post, profile, search
├── services/       # Supabase 호출 로직
├── stores/         # Zustand 전역 스토어
├── types/          # TypeScript 공용 타입
├── utils/          # 유틸리티 함수
├── App.tsx
└── main.tsx
```
<img width="615" height="323" alt="architecture" src="https://github.com/user-attachments/assets/7383abc4-e78a-458c-9e64-07eb95315889" />


---

## 5️⃣ 핵심 구현 포인트

<img width="887" height="378" alt="image" src="https://github.com/user-attachments/assets/afcbad29-3378-49cf-a2ea-b7affe9360ec" />

### 🗳 투표와 결과 확인
선택지(options)에 투표(votes)하면 득표 비율을 바로 확인할 수 있게 구현

댓글에 작성자가 고른 선택지를 뱃지로 표시해 입장을 한눈에 구분

### 💬 실시간 채팅
Supabase Realtime으로 주제(category)별 채팅방 구현

(구현하면서 쓴 방식이나 구독 처리 방법을 추가)

### 🔔 실시간 알림
투표, 좋아요, 댓글, 신고, 새 채팅이 발생하면 알림(alarm) 생성

내가 쓴 글에 대한 반응을 새로고침 없이 확인

### 📜 무한 스크롤
infinite-scroll 컴포넌트로 게시글 목록을 끊김 없이 탐색

### 🔍 검색
게시글 검색과 사용자 검색을 분리 (Post Search / User Search)

검색 결과에서 프로필과 게시글로 바로 연결

### 🗂 주제별 분류
게시글과 채팅방을 category 기준으로 분리해 관심 주제로 바로 진입

### 🔐 인증
Supabase Auth 기반 로그인 / 회원가입

components/routes에서 접근 권한 분기 (실제 구현 방식 확인 후 수정)

## 6️⃣ 개발 과정

### 📆 타임라인
9/15 ~ 10/24 (총 5주)
| 스프린트 | 시기  | 내용                                             |
| ---- | --- | ---------------------------------------------- |
| 0차   | 1주차 | 아이디어 브레인 스토밍, 프로젝트 주제 선정, 기획서 작성, 주제 및 기획서 피드백 |
| 1차   | 2주차 | 와이어 프레임 제작, 레퍼런스 조사, 컨벤션 설정, 기술 스택 선택          |
| 2차   | 3주차 | 디자인 설계, 개발 환경 세팅, 전역 디자인 설정, 컴포넌트 구조 설계        |
| 3차   | 4주차 | 컴포넌트 구조 설정, UI/UX 구현, 기본 기능 구현, 사용자 QA         |
| 4차   | 5주차 | 추가 기능 구현, 리팩토링, 사용자 QA, 발표 자료 제작               |

### 🧩 문제 & 해결
| 단계 | 원인 추적                                                                                     | 시도                                           | 결과   |
| -- | ----------------------------------------------------------------------------------------- | -------------------------------------------- | ---- |
| 1  | React StrictMode로 렌더링이 두 번 실행되어 입력이 중복되는 것은 아닐까?                                          | StrictMode 제거                                | 해결 X |
| 2  | textarea의 value를 제거하자 입력이 정상 동작했으니, onChange 이벤트가 두 번 실행되는 것은 아닐까?                        | isComposing 상태를 추가해 한글 조합 중에는 state 업데이트를 막음 | 해결 X |
| 3  | Report 모달이 다른 모달 안에서 렌더링되고 있었고, createPortal()로 별도 DOM 노드에 렌더링하면서 이벤트 버블링이 겹쳐 입력이 두 번 처리됨 | Portal을 제거하고 일반 렌더링으로 변경                     | 해결 O |

### 📝 자체 평가
- 완성도 8/10
- 잘한 부분: 수업 시간 외에 추가 코어 타임을 잡고 Zep 등으로 적극 협업했습니다. 요구사항을 80% 충족했고, 사용자 편의를 고려한 세부 기능을 구현했습니다.
- 경험 성과: Supabase와 Vercel 등 서비스를 활용해 웹을 구현했고, Git 활용 역량을 키웠으며 다양한 협업 도구를 경험했습니다.

| 영역  | 아쉬운 점        | 보완 계획            |
| --- | ------------ | ---------------- |
| 반응형 | 반응형 미구현      | 모바일·태블릿 레이아웃 대응  |
| 운영  | 관리자 기능 없음    | 관리자 페이지 추가       |
| 콘텐츠 | 게시물 필터링이 단순함 | 댓글, 이미지 등 추가 필터링 |
