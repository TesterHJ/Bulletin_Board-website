# 🌳 나무메모 (Namumemo)

> **간편하고 직관적인 포스트잇 스타일의 웹 게시판 서비스**  
> 기본적인 게시판 CRUD 기능과 더불어 인증·인가 보안 검증, NoSQL 비정규화 데이터 모델링을 통한 성능 최적화, CI/CD 자동 배포 파이프라인을 적용한 웹 프로젝트입니다.

---

## 📌 목차
- [프로젝트 소개](#-프로젝트-소개)
- [화면 미리보기](#-화면-미리보기)
- [주요 기능](#-주요-기능)
- [기술 스택](#-기술-스택)
- [시스템 아키텍처 및 데이터베이스 설계](#-시스템-아키텍처-및-데이터베이스-설계)
- [보안 및 예외 처리](#-보안-및-예외-처리)
- [프로젝트 구조](#-프로젝트-구조)

---

## 🎯 프로젝트 소개

- **개발 목표**: 게시판의 핵심 기능(CRUD)을 안정적으로 구현하고, 사용자 편의성 및 보안을 고려한 확장 기능을 적용하여 실무형 웹 개발 역량 강화
- **배포 URL**: `https://<본인-GitHub-아이디>.github.io/<레포지토리명>/` *(실제 배포 주소로 변경해 주세요)*

---

## 🖼️ 화면 미리보기

> 💡 **이미지 첨부 방법**: 프로젝트 폴더 내에 `docs/images/` 폴더를 만들고 스크린샷을 저장한 뒤 파일명을 맞추거나, GitHub 웹 에디터에 이미지를 드래그해 생성된 URL을 아래 `![설명](경로)` 부분에 넣어주세요.

### 1. 메인 화면 (메모 목록 및 작성)
| 메인 게시판 목록 | 새 메모 작성 및 색상 선택 |
| :---: | :---: |
| ![메인 화면](./docs/images/main.png) | ![메모 작성](./docs/images/create.png) |

### 2. 상세 보기 및 수정 화면
| 메모 상세 조회 / 댓글 / 좋아요 | 메모 수정 화면 |
| :---: | :---: |
| ![상세 화면](./docs/images/detail.png) | ![수정 화면](./docs/images/edit.png) |

### 3. 관리자 전용 기능
| 관리자 페이지 (전체 관리) | 신고 내역 관리 페이지 |
| :---: | :---: |
| ![관리자 페이지](./docs/images/admin.png) | ![신고 관리](./docs/images/reports.png) |

---

## ✨ 주요 기능

### 1. 게시판 핵심 기능 (CRUD)
- **메모 작성 (`POST`)**: 제목, 내용, 포스트잇 테마 색상을 지정하여 새 메모 등록
- **메모 조회 (`GET`)**: 전체 메모 최신순 목록 조회 및 상세 페이지 진입 시 조회수(`views`) 자동 증가
- **메모 수정 (`PUT/PATCH`)**: 작성자 본인 인증 후 제목, 내용, 테마 색상 수정
- **메모 삭제 (`DELETE`)**: 작성자 본인 또는 관리자의 게시글 삭제

### 2. 사용자 상호작용 및 편의 기능
- **댓글 및 좋아요**: 게시글별 실시간 댓글 등록 및 좋아요(`likes`) 토글 기능
- **익명성 및 작성자 식별**: 익명 체크 시 닉네임을 가릴 수 있으며, `ownerUsername` 고유 식별자를 기반으로 원글 작성자의 댓글에는 **`작성자`** 뱃지 자동 표시
- **신고 시스템**: 부적절한 게시글에 대한 사용자 신고 접수 기능

### 3. 관리자(Admin) 전용 기능
- **통합 관리 대시보드 (`admin.html`)**: 전체 게시글 모니터링 및 관리자 강제 삭제
- **신고 내역 관리 (`reports.html`)**: 접수된 신고 목록 확인 및 처리
- **전용 테마 색상**: 관리자 계정 전용 차콜 컬러 테마 지원

---

## 🛠 기술 스택

- **Frontend**: HTML5, CSS3 (Tailwind CSS, 인라인 스타일 보정), Vanilla JavaScript (ES6+, Fetch API)
- **Backend**: Node.js Serverless Functions (`api/*.js`)
- **Database**: MongoDB (NoSQL Document DB)
- **Deployment & CI/CD**: Git, GitHub Actions, GitHub Pages

---

## 🗄️ 시스템 아키텍처 및 데이터베이스 설계

### 1. 클라이언트-서버 구조 (RESTful API)
- 브라우저(Frontend)와 서버리스 API(Backend)를 분리하고, `fetch` 비동기 통신을 통해 페이지 새로고침 없이 JSON 데이터를 주고받도록 구현했습니다.

### 2. MongoDB 비정규화(Denormalization) 모델링
- RDBMS처럼 게시글, 댓글, 신고, 좋아요 테이블을 분리하여 `JOIN` 연산을 수행하지 않고, **하나의 `memos` Document 내에 관련 배열을 임베딩(Embedding)**하는 구조를 채택했습니다.
- 이를 통해 **단 한 번의 DB Query(`findOne` / `find`)**만으로 게시글 본문과 모든 부가 데이터를 동시에 조회하여 서버 응답 속도를 단축했습니다.
- 또한 기존 `ownerUsername` 누락 구버전 데이터를 정리하고 신규 작성 시 필수 저장하도록 하여 작성자 식별 및 권한 검증 정합성을 유지했습니다.

```json
// memos 컬렉션 Document 구조 예시
{
  "_id": "ObjectId(...)",
  "title": "메모 제목",
  "content": "메모 내용",
  "color": "#FEF9C3",
  "author": "표시 닉네임",
  "ownerUsername": "user123",
  "views": 12,
  "likes": 3,
  "likedUsers": ["user456"],
  "comments": [
    { "author": "익명", "ownerUsername": "user123", "content": "댓글 내용", "createdAt": "..." }
  ],
  "reports": []
}
```

---

## 🔒 보안 및 예외 처리

- **인증(Authentication) 가드**:
  - 비로그인 사용자의 `+ 새 메모` 및 댓글 작성 시 클라이언트 로그인 모달 유도 및 백엔드 API(`api/memos.js`, `api/memo-detail.js`)에서 `401 Unauthorized` 반환 차단
- **인가(Authorization) 및 접근 통제**:
  - `admin.html`, `reports.html` 진입 시 최상단 스크립트 가드(`admin.js`, `reports.js`)를 통해 `role !== 'admin'` 사용자의 URL 직접 접근 차단
  - 게시글 수정·삭제 시 로그인 계정(`ownerUsername`)과 원글 작성자 일치 여부 또는 관리자 권한 백엔드 교차 검증
- **입력값 검증 및 XSS 방어**:
  - 필수 입력값(`title`, `content`, `ownerUsername`) 누락 시 `400 Bad Request` 반환 및 공백 정리(`trim()`)
  - 허용되지 않은 HTTP 메서드 요청 시 `405 Method Not Allowed`, 서버/DB 오류 시 `500 Internal Server Error` 처리
  - 사용자 입력 문자열 렌더링 시 HTML Escaping(`escapeHtml()`)을 적용해 Cross-Site Scripting(XSS) 공격 예방

---

## 📂 프로젝트 구조

```text
namumemo/
├── api/                # 백엔드 Serverless API 엔드포인트
│   ├── auth.js         # 인증 관련 처리 및 신고 관련 검증 로직
│   ├── db.js           # MongoDB 연결 모듈
│   ├── memo-detail.js  # 메모 상세 조회, 수정, 삭제, 댓글 및 권한 처리
│   ├── memo-report.js  # 메모 신고 접수 및 본인 메모 신고 제한 처리
│   └── memos.js        # 전체 메모 조회(GET) 및 로그인 사용자 등록(POST)
├── img/                # 배경 및 UI 시각 자료 이미지
├── .gitignore          # Git 추적 제외 파일 설정
├── index.html          # 메인 화면 (메모 목록 및 새 메모 작성 모달)
├── main.js             # 메인 화면 메모 목록 조회 및 비로그인 작성 유도 로직
├── auth.js             # 로그인 상태 및 사용자 인증 처리 스크립트
├── detail.html         # 메모 상세 보기, 댓글, 좋아요, 신고 화면
├── detail.js           # 상세 조회, 댓글 작성, 좋아요/신고 및 권한 검증 로직
├── edit.html           # 메모 수정 화면
├── edit.js             # 메모 수정 폼 처리 및 반영 로직
├── admin.html          # 관리자 전체 메모 관리 페이지
├── admin.js            # 관리자 접근 제어 및 전체 메모 관리 로직
├── reports.html        # 관리자 신고 내역 관리 페이지
├── reports.js          # 관리자 신고 내역 조회 및 처리 로직
├── package.json        # 프로젝트 의존성(dotenv 등) 및 스크립트 설정
└── package-lock.json   # 의존성 버전 고정 파일
```