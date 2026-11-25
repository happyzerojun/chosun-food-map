<div align="center">
  <img width="160" height="160" alt="조대 후문 맛집지도" src="images/logo.png" />
  <h1>조대 후문 맛집지도</h1>
  <p><strong>조선대 후문 가성비 맛집을 지도에서 보고, 가격과 태그로 고르는 맛집 서비스입니다.</strong></p>
  <p>지도 핀에 대표 가격이 바로 보이고, 가입 없이 닉네임과 4자리 비밀번호만으로 리뷰를 남겨요.<br/>
  혼자 기획하고 만들어서 배포한 개인 프로젝트예요.</p>
  <p><b>개발 기간</b> : 2026.05.09 ~ 2026.06.06 &nbsp;·&nbsp; <b>개발</b> : 나영준 (1인)</p>
</div>

## 기술 스택

| 구분 | 기술 |
| :--- | :--- |
| **Frontend** | ![React](https://img.shields.io/badge/React_19-61DAFB?style=flat&logo=react&logoColor=black) ![Vite](https://img.shields.io/badge/Vite_8-646CFF?style=flat&logo=vite&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_3-06B6D4?style=flat&logo=tailwindcss&logoColor=white) ![Kakao Map](https://img.shields.io/badge/Kakao_Map_SDK-FFCD00?style=flat&logo=kakao&logoColor=black) |
| **Backend** | ![Vercel](https://img.shields.io/badge/Vercel_Serverless-000000?style=flat&logo=vercel&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white) |
| **Database** | ![Supabase](https://img.shields.io/badge/Supabase_PostgreSQL-3ECF8E?style=flat&logo=supabase&logoColor=white) |

## 화면

> 지도와 맛집 데이터는 실제 서비스 코드를 로컬에서 띄워 찍은 화면이에요.

<table>
  <tr>
    <td align="center"><img src="images/screens/main.png" width="440" alt="메인 지도"/><br/><sub>지도 핀에 대표 가격과 별점, 왼쪽에 인기 맛집과 목록</sub></td>
    <td align="center"><img src="images/screens/detail.png" width="440" alt="상세"/><br/><sub>목록이나 핀을 누르면 상세 패널</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/screens/sort.png" width="440" alt="가격순 정렬"/><br/><sub>카테고리와 가격 낮은순 정렬</sub></td>
    <td align="center"><img src="images/screens/review.png" width="440" alt="리뷰 작성"/><br/><sub>닉네임과 태그로 쓰는 익명 리뷰</sub></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><img src="images/screens/mobile.png" width="260" alt="모바일"/><br/><sub>모바일 화면: 지도 아래 목록을 끌어올려 보는 구조</sub></td>
  </tr>
</table>
## 주요 기능

### 1. 지도와 목록

- 카카오 지도 위에 맛집 13곳을 핀으로 보여 주고, 핀에 대표 가격이 상시 표시돼요
- 지도를 멀리 두면 핀이 묶여서 보이고(`MarkerClusterer`), 가까이 두면 같은 자리 핀을 조금씩 어긋나게 찍어 가려지지 않게 했어요
- 카테고리·태그로 걸러 보고, 별점 높은순·가격 낮은순으로 정렬해요. 모바일에서는 카테고리를 가로로 스크롤해요
- 핀이나 목록을 누르면 주소, 메모, 리뷰가 나와요

### 2. 조회수와 인기 맛집

- 맛집을 누르면 조회수가 올라가요 (Supabase RPC `increment_visit_count`)
- 같은 브라우저에서 같은 날 같은 가게를 여러 번 눌러도 한 번만 세요 (`localStorage` 하루 단위 잠금)
- 조회수 순으로 인기 맛집을 뽑아 보여 줘요

### 3. 익명 리뷰

- 로그인 없이 닉네임과 4자리 비밀번호로 리뷰를 써요
- 비밀번호는 bcrypt로 해시해서 저장하고, 삭제할 때 같은 비밀번호를 확인해요
- 작성자 IP는 SHA-256으로 해시한 값(서버 비밀 문자열을 섞을 수 있어요)만 저장해요. 같은 IP가 같은 식당에 하루 한 번만 쓰도록 막는 데 써요
- 상황, 가격, 분위기 태그를 눌러서 골라요 (`#공강시간활용`, `#시험기간`, `#가성비최고`, `#밥무한리필`, `#해장각`, `#혼밥러환영` 등)
- 리뷰 API는 Vercel 서버리스 함수(`/api/reviews`)예요. DB 서비스 키는 서버에만 있고, 목록 응답에는 비밀번호 해시를 넣지 않아요

### 4. 의견 보내기

사이드바 하단 버튼으로 개발자에게 의견을 보낼 수 있어요.

## 구조

```mermaid
flowchart LR
  B["브라우저<br/>React + Kakao Map"] -->|"GET · POST · DELETE /api/reviews"| V["Vercel 서버리스<br/>api/reviews.js"]
  B -->|"조회수 RPC"| S[("Supabase PostgreSQL")]
  V --> S
  B -.-> J["src/data/restaurants.json<br/>맛집 13곳"]
```

| 경로 | 내용 |
|---|---|
| `src/App.jsx` | 지도, 목록, 정렬, 인기 맛집, 조회수 |
| `src/components/RestaurantReviews.jsx` | 리뷰 목록, 작성 모달, 태그 |
| `src/lib/reviewsApi.js` | 리뷰 API 호출 |
| `src/data/restaurants.json` | 맛집 데이터 (이름, 카테고리, 대표 가격, 주소, 좌표, 태그, 메모) |
| `api/reviews.js` | 리뷰 서버리스 함수 |
| `supabase/schema-reviews.sql` | 리뷰 테이블과 인덱스 |
| `vercel.json` | `/api`를 뺀 모든 경로를 `index.html`로 보내는 설정 |

## 데이터베이스

리뷰 테이블(`reviews`)에 인덱스를 두 개 걸었어요.

- `(restaurant_id, created_at desc)` : 식당별 최신 리뷰 조회
- `(hashed_ip, restaurant_id, created_at)` : 하루 작성 제한 확인

## 실행

```bash
npm install
npm run dev
```

- 브라우저용 환경변수 `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`와 카카오 지도 키가 필요해요
- 리뷰 API는 서버 환경변수 `SUPABASE_SERVICE_ROLE_KEY`가 필요하고, `REVIEW_IP_PEPPER`는 선택이에요
- 키 값은 저장소에 두지 않아요

---

<div align="center">
  <sub>조대 후문 맛집지도 · 개인 프로젝트</sub>
</div>
