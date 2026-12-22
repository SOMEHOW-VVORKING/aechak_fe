# 애착 (AECHAK) 프런트엔드

애착은 보호자가 여러 판매자의 반려동물 용품을 비교해 사고, SNS에서 반려동물의 일상을 사진과 영상으로 나누는 오픈마켓입니다.
이 저장소는 구매자 앱, 판매자용 셀러센터, 운영자용 어드민 웹을 담은 pnpm 모노레포입니다.

**AI·SW마에스트로 17기** · 2026년 4월~11월 · 3인 팀

| 저장소 | 내용 |
|---|---|
| [aechak_be](https://github.com/SOMEHOW-VVORKING/aechak_be) | API 3개와 배치 (Kotlin · Spring Boot). 서비스 구성도는 이 저장소 README에 있다 |
| **aechak_fe** (여기) | 구매자 앱 · 셀러센터 · 어드민 웹 |
| [aechak_ai](https://github.com/SOMEHOW-VVORKING/aechak_ai) | 상품 검수, 리뷰 요약, 상품 등록 초안 (Python · FastAPI) |

## 화면

가상 데이터로 로컬에서 찍은 화면입니다. 로그인·결제·AI 응답은 대역을 썼습니다. 화면 속 사진의 출처는 [사진 출처](docs/readme/image-credits.md)에 적었습니다.

### 구매자 앱 (모바일 웹)

| 쇼핑 홈 | 상품별 AI 리뷰 요약 | 주문 내역 | 반려동물 SNS |
|---|---|---|---|
| ![추천 상품과 인기 순위](docs/readme/buyer-home.webp) | ![전체 리뷰와 비슷한 체중의 고양이 보호자 리뷰 요약](docs/readme/buyer-review-summary.webp) | ![주문별 상품과 결제·취소 상태](docs/readme/buyer-orders.webp) | ![팔로우한 보호자의 게시물과 사진](docs/readme/buyer-sns-feed.webp) |

### 셀러센터

| 처리할 주문·클레임·문의 | 상품별 재고와 판매·검수 상태 |
|---|---|
| ![셀러 대시보드의 단계별 처리 대기 건수](docs/readme/seller-dashboard.webp) | ![상품 관리 목록과 판매 상태 전환](docs/readme/seller-products.webp) |

### 어드민

| AI 검수 결과와 판매자 이의 제기 | 주문과 배송 지연 모니터링 |
|---|---|
| ![검수에 걸린 문장, 수정 제안, 판매자의 이의 제기 사유](docs/readme/admin-ai-queue.webp) | ![발송 대기·배송 중·지연 건수와 주문별 상태](docs/readme/admin-orders-monitoring.webp) |

## 구성

| 경로 | 내용 |
|---|---|
| `apps/web-buyer` | 구매자 앱 (5175). 쇼핑, 장바구니, 주문·클레임, 리뷰, 반려동물 프로필, SNS. 모바일 화면 기준 |
| `apps/web-seller` | 셀러센터 (5173). 입점 신청, 상품, 주문·배송, 취소·반품·교환, 문의, 리뷰, 정산 |
| `apps/web-admin` | 어드민 (5174). 입점 심사, 회원·셀러 관리, AI 검수, 신고·제재, 주문 모니터링, 공지 |
| `apps/mobile` | Expo 앱 기본 구조. 구매자 화면은 `web-buyer`로 옮겨 갔다 |
| `packages/api` | OpenAPI 명세에서 Orval로 만든 API 클라이언트. 요청 경로로 백엔드 호스트를 고른다 |
| `packages/design-system` | 디자인 토큰과 공용 컴포넌트 |
| `packages/domain` | 화면과 무관한 도메인 타입·로직 |
| `packages/config` | ESLint · TypeScript · Prettier · Tailwind 공용 설정 |

| 영역 | 사용 |
|---|---|
| 화면 | React 19, Vite 6, TypeScript 5.8, TanStack Router, TanStack Query, Zustand, Tailwind CSS |
| API | Orval(OpenAPI → 클라이언트), axios |
| 테스트 | Vitest, MSW, Playwright |
| 구조 검사 | eslint-plugin-boundaries로 기능 폴더 사이 의존을 막는다 |
| 빌드 | pnpm 워크스페이스, Turborepo |

## 로컬에서 띄우기

준비물: Node 20 이상, pnpm. 백엔드는 [aechak_be](https://github.com/SOMEHOW-VVORKING/aechak_be#로컬에서-띄우기)를 먼저 띄웁니다.

```bash
pnpm install
pnpm --filter web-buyer dev    # http://localhost:5175
pnpm --filter web-seller dev   # http://localhost:5173
pnpm --filter web-admin dev    # http://localhost:5174
```

개발 서버는 환경변수가 없으면 로컬 백엔드(8080·8081·8082)를 부릅니다. 배포 빌드에서는 주소가 비었거나 localhost를 가리키면 앱이 뜨지 않고 이유를 화면에 보여 줍니다.

| 환경변수 | 내용 |
|---|---|
| `VITE_API_BASE_URL` | 구매자 API. 셀러센터·어드민도 로그인은 이 주소로 한다 |
| `VITE_SELLER_API_BASE_URL` | 셀러센터 API (셀러센터만) |
| `VITE_ADMIN_API_BASE_URL` | 어드민 API (어드민만) |
| `VITE_MEDIA_BASE_URL` | 상품 사진 주소의 앞부분. 없으면 사진 자리에 아이콘을 그린다 |

앱별 예시는 `apps/*/.env.example`, 환경별 값은 [docs/deploy-env.md](docs/deploy-env.md)에 있습니다.

## 검사

PR을 올리기 전에 네 가지를 통과시킵니다. GitHub Actions는 PR마다 이 네 가지와 세 앱의 Playwright E2E를 돌립니다.

```bash
pnpm typecheck                # 타입
pnpm lint                     # ESLint와 기능 폴더 경계
pnpm test                     # 단위·컴포넌트 테스트
pnpm openapi:generate:check   # 생성된 API 코드와 OpenAPI 명세가 같은지
```

## 문서

| 문서 | 내용 |
|---|---|
| [AGENTS.md](AGENTS.md) | 폴더 구조, 기능 경계 규칙, 상태 관리, 커밋·PR 규칙 |
| [docs/deploy-env.md](docs/deploy-env.md) | 배포 환경변수 |
| [docs/web-buyer-notes.md](docs/web-buyer-notes.md) | 구매자 앱 구현 메모 |
| [docs/web-seller-admin-notes.md](docs/web-seller-admin-notes.md) | 셀러센터·어드민 구현 메모 |
| [docs/design-system/](docs/design-system/) | 디자인 시스템 컴포넌트 문서 |
