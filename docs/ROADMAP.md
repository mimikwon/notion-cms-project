# Notion CMS 기반 개인 개발 블로그 - 개발 로드맵

## 📋 개발 계획 개요

| Phase | 기간 | 주요 작업 | 상태 |
|-------|------|---------|------|
| Phase 1 | 1-2일 | 프로젝트 초기 설정 | ⏳ 준비 중 |
| Phase 2 | 2-3일 | 공통 모듈 개발 | ⏳ 준비 중 |
| Phase 3 | 3-4일 | 핵심 기능 개발 | ⏳ 준비 중 |
| Phase 4 | 2-3일 | 추가 기능 개발 | ⏳ 준비 중 |
| Phase 5 | 1-2일 | 최적화 및 배포 | ⏳ 준비 중 |

**전체 예상 기간**: 9-14일

---

## Phase 1: 프로젝트 초기 설정 (1-2일)

### 🎯 목표
견고한 기반을 구축하여 이후 기능 개발의 기초 마련

### 📝 상세 작업 목록

#### 1.1 Next.js 프로젝트 구조 설정
- **작업**:
  - Next.js 15 프로젝트 생성
  - TypeScript 설정
  - Tailwind CSS 설정
  - 기본 폴더 구조 생성:
    ```
    src/
    ├── app/              # Next.js App Router
    ├── components/       # React 컴포넌트
    ├── lib/             # 유틸리티 함수 및 API 클라이언트
    ├── types/           # TypeScript 타입 정의
    └── config/          # 설정 파일
    ```

#### 1.2 Notion API 연동 환경 구축
- **작업**:
  - Notion API 클라이언트 라이브러리 설치 (`@notionhq/client`)
  - `.env.local` 파일 생성 (Notion API 키, Database ID 저장)
  - Notion 개인 워크스페이스에서 API 토큰 생성
  - Notion 데이터베이스 스키마 정의 (PRD 참조):
    - Title (필수)
    - Category (필수)
    - Tags (선택)
    - Published (필수)
    - Status (필수)
    - Content (필수)
    - Slug (필수)
    - Excerpt (선택)

#### 1.3 기본 레이아웃 구조 생성
- **작업**:
  - Root Layout 생성 (`app/layout.tsx`)
  - 기본 HTML 구조 (Head, Body)
  - 글로벌 CSS 임포트
  - 메타데이터 설정

#### 1.4 패키지 설정
- **작업**:
  - 필수 의존성 설치:
    - `@notionhq/client`: Notion API
    - `tailwindcss`: 스타일링
    - `typescript`: 타입 안정성
    - `lucide-react`: 아이콘 (선택)

### ⏱️ 예상 소요 시간
- 프로젝트 생성 및 설정: 30분
- 환경 변수 설정: 20분
- 폴더 구조 생성: 20분
- Notion API 토큰 생성: 15분
- 레이아웃 구조 생성: 25분
- **소계**: 1.5시간

### ✅ 완료 기준

- [ ] `npm run dev` 명령으로 개발 서버 정상 시작
- [ ] `http://localhost:3000` 접근 가능
- [ ] 기본 페이지 렌더링 확인
- [ ] TypeScript 컴파일 오류 없음
- [ ] Notion API 키 환경 변수 설정 완료
- [ ] 기본 레이아웃이 모든 페이지에 적용됨

### 💡 왜 이 순서인가?

견고한 기반 없이 기능 개발을 시작하면:
- 나중에 구조를 변경할 때 기존 코드 수정 필요 (효율성 ↓)
- 타입 오류와 런타임 오류 증가 (안정성 ↓)
- Notion API 연동이 없으면 개발할 수 없음 (필수 선결 과제)

---

## Phase 2: 공통 모듈 개발 (2-3일)

### 🎯 목표
모든 기능에서 재사용되는 코드를 먼저 개발하여 중복 제거

### 📝 상세 작업 목록

#### 2.1 Notion API 공통 함수 개발
- **작업**:
  - `lib/notion.ts`: Notion 클라이언트 초기화
  - `lib/api/posts.ts`: 글 목록 조회 함수
    ```typescript
    // 발행된 모든 글 조회
    export async function fetchPublishedPosts(): Promise<Post[]>
    
    // 카테고리별 글 조회
    export async function fetchPostsByCategory(category: string): Promise<Post[]>
    
    // 슬러그로 특정 글 조회
    export async function fetchPostBySlug(slug: string): Promise<PostDetail>
    ```
  - `lib/api/content.ts`: Notion 블록 처리 함수
    - 블록 데이터 정규화
    - 마크다운 변환 로직 준비

#### 2.2 공통 타입 정의
- **작업**:
  - `types/post.ts`: Post 타입 정의
    ```typescript
    interface Post {
      id: string
      title: string
      category: string
      tags: string[]
      publishedDate: string
      slug: string
      excerpt?: string
      status: 'draft' | 'published'
    }
    
    interface PostDetail extends Post {
      content: any // Notion 블록 구조
    }
    ```
  - `types/category.ts`: Category 타입 정의
  - `types/notion.ts`: Notion API 응답 타입

#### 2.3 공통 컴포넌트 개발
- **작업**:
  - `components/Header.tsx`: 블로그 헤더 (로고, 네비게이션)
  - `components/Footer.tsx`: 블로그 푸터
  - `components/BlogCard.tsx`: 글 카드 컴포넌트
    - 제목, 카테고리, 작성일, 요약 표시
    - 클릭 시 상세 페이지로 이동
  - `components/Sidebar.tsx`: 사이드바 (카테고리, 검색창)

#### 2.4 유틸리티 함수 개발
- **작업**:
  - `lib/utils/date.ts`: 날짜 포맷 함수
  - `lib/utils/slug.ts`: 슬러그 변환 함수
  - `lib/utils/string.ts`: 문자열 처리 함수 (요약 생성 등)

### ⏱️ 예상 소요 시간
- Notion API 함수 개발: 1시간
- 타입 정의: 45분
- 공통 컴포넌트 개발: 1시간 30분
- 유틸리티 함수: 30분
- **소계**: 3시간 45분

### ✅ 완료 기준

- [ ] `npm run dev` 실행 후 TypeScript 타입 오류 없음
- [ ] Notion API 함수 테스트 완료 (콘솔 로그로 데이터 확인)
- [ ] 모든 타입 정의 완료
- [ ] 공통 컴포넌트가 정상적으로 임포트/렌더링 됨
- [ ] `lib/` 디렉토리의 모든 함수가 export 되어 있음

### 💡 왜 이 순서인가?

모든 기능이 공통 모듈에 의존하기 때문:
- 타입 정의가 없으면 각 기능별로 타입을 정의해야 함 → 유지보수 어려움
- 공통 API 함수가 없으면 각 페이지에서 중복 코드 작성 → 버그 위험 증가
- 공통 컴포넌트가 없으면 스타일 일관성 떨어짐 → 사용자 경험 ↓

---

## Phase 3: 핵심 기능 개발 (3-4일)

### 🎯 목표
블로그의 가장 기본이 되는 기능 구현

### 📝 상세 작업 목록

#### 3.1 글 목록 페이지 개발
- **작업**:
  - `app/page.tsx`: 홈 페이지 구현
    - Phase 2의 `fetchPublishedPosts()` 사용
    - 글 목록을 `BlogCard` 컴포넌트로 렌더링
    - 최근 글 순서로 역순 정렬
  - `components/BlogList.tsx`: 글 목록 컴포넌트
    - 글 카드들을 그리드 레이아웃으로 배치
    - 반응형 그리드 (모바일: 1열, 태블릿: 2열, 데스크톱: 3열)
  - 페이지네이션 또는 무한 스크롤 기초 구조 준비

#### 3.2 글 상세 페이지 개발
- **작업**:
  - `app/post/[slug]/page.tsx`: 동적 경로 페이지
    - `fetchPostBySlug()` 로 글 데이터 조회
    - 메타데이터 (제목, 카테고리, 작성일, 태그) 표시
  - `components/PostHeader.tsx`: 글 헤더 컴포넌트
    - 글 제목
    - 카테고리 배지
    - 작성일
    - 태그 목록
  - `components/PostNavigation.tsx`: 이전/다음 글 네비게이션

#### 3.3 Notion 컨텐츠 렌더링
- **작업**:
  - `lib/notion-block-renderer.ts`: Notion 블록을 HTML로 변환
    - **지원 블록 타입**:
      - `paragraph`: 단락
      - `heading_1`, `heading_2`, `heading_3`: 제목
      - `bulleted_list_item`: 글머리 목록
      - `numbered_list_item`: 번호 목록
      - `code`: 코드 블록
      - `quote`: 인용문
      - `divider`: 구분선
      - `image`: 이미지
  - `components/NotionBlock.tsx`: Notion 블록 렌더링 컴포넌트
    - 각 블록 타입별 렌더링 로직
    - Tailwind CSS로 스타일링
  - `components/CodeBlock.tsx`: 코드 블록 컴포넌트
    - 문법 강조 (Prism.js 또는 Highlight.js 준비)

#### 3.4 동적 라우팅 설정
- **작업**:
  - `app/post/[slug]/layout.tsx`: 글 상세 페이지 레이아웃
  - `generateStaticParams()`: 정적 생성 경로 사전 정의
    - 모든 발행된 글의 슬러그 미리 생성

### ⏱️ 예상 소요 시간
- 글 목록 페이지: 1시간
- 글 상세 페이지: 1시간
- Notion 블록 렌더러: 1.5시간
- 동적 라우팅: 45분
- 테스트 및 디버깅: 1시간
- **소계**: 5시간 15분

### ✅ 완료 기준

- [ ] 홈 페이지에서 Notion의 모든 발행된 글이 표시됨
- [ ] 각 글 카드에 제목, 카테고리, 작성일, 요약이 정확하게 표시됨
- [ ] 글 카드 클릭 시 상세 페이지로 정상 이동
- [ ] 글 상세 페이지에서 제목, 메타데이터, 본문 내용 정상 렌더링
- [ ] Notion의 다양한 블록 타입이 정상적으로 렌더링됨
- [ ] 이전/다음 글 네비게이션이 정상 작동
- [ ] 모바일에서 반응형 레이아웃 확인 (개발자 도구 사용)

### 💡 왜 이 순서인가?

- 블로그의 핵심 가치는 **글을 읽을 수 있다**는 것
- 목록 페이지와 상세 페이지가 없으면 사용자가 블로그를 사용할 수 없음
- Notion 렌더링이 정확해야 글 콘텐츠가 제대로 보임
- 이 단계를 완료하면 **최소한의 블로그 기능**을 갖춤

---

## Phase 4: 추가 기능 개발 (2-3일)

### 🎯 목표
핵심 기능이 완성된 후 사용자 경험 향상

### 📝 상세 작업 목록

#### 4.1 카테고리 필터링
- **작업**:
  - `app/category/[name]/page.tsx`: 카테고리별 글 목록 페이지
    - `fetchPostsByCategory()` 사용
    - 해당 카테고리의 모든 글 표시
  - `components/CategorySidebar.tsx`: 카테고리 목록 컴포넌트
    - 모든 카테고리 동적 표시
    - 활성 카테고리 하이라이트
    - 글 개수 표시
  - 홈 페이지에 카테고리 필터 통합

#### 4.2 검색 기능
- **작업**:
  - `lib/api/search.ts`: 검색 함수 개발
    - 글 제목으로 검색
    - 태그로 검색
    - 클라이언트 측 검색 (간단한 버전)
  - `components/SearchBar.tsx`: 검색창 컴포넌트
    - 입력 필드
    - 실시간 검색 결과 표시 (디바운싱 적용)
  - `app/search/page.tsx`: 검색 결과 페이지
    - 검색어에 따른 글 목록 표시
    - 검색어 하이라이트

#### 4.3 SEO 최적화
- **작업**:
  - `lib/metadata.ts`: 메타데이터 생성 함수
  - 각 페이지에 메타 태그 추가:
    - `title`: 페이지 제목
    - `description`: 페이지 설명
    - `ogImage`: Open Graph 이미지
    - `canonicalUrl`: 정규 URL
  - Next.js `metadata` API 사용
  - `robots.txt` 및 `sitemap.xml` 생성

#### 4.4 추가 UI 개선
- **작업**:
  - 모바일 네비게이션 (햄버거 메뉴)
  - 로딩 상태 표시 (Skeleton loading)
  - 에러 페이지 (`app/error.tsx`, `app/not-found.tsx`)
  - 404 페이지 커스터마이징

### ⏱️ 예상 소요 시간
- 카테고리 필터링: 1시간 30분
- 검색 기능: 1시간
- SEO 최적화: 1시간
- UI 개선: 1시간
- **소계**: 4시간 30분

### ✅ 완료 기준

- [ ] 카테고리 선택 시 해당 글만 필터링되어 표시됨
- [ ] 검색창에 입력 시 실시간으로 검색 결과 표시
- [ ] 검색 결과 페이지가 정상 작동
- [ ] 모든 페이지에 메타 태그 적용 (개발자 도구 > head 태그 확인)
- [ ] 모바일에서 네비게이션이 제대로 표시됨
- [ ] 404 페이지가 존재하지 않는 경로에서 표시됨
- [ ] robots.txt와 sitemap.xml 생성됨

### 💡 왜 이 순서인가?

- 핵심 기능이 완성되어야 추가 기능 개발이 효율적
- 카테고리 필터링과 검색은 사용자가 원하는 글을 쉽게 찾을 수 있게 함
- SEO는 배포 전에 완성되어야 검색 엔진 최적화 효과를 볼 수 있음
- UI 개선은 사용자 만족도를 높이는 최종 단계

---

## Phase 5: 최적화 및 배포 (1-2일)

### 🎯 목표
성능 최적화와 배포를 통해 사용자가 접근 가능한 서비스 완성

### 📝 상세 작업 목록

#### 5.1 성능 최적화
- **작업**:
  - 이미지 최적화
    - Next.js `<Image>` 컴포넌트 사용
    - 자동 포맷 변환 (WebP 등)
    - Lazy loading 적용
  - 번들 크기 최적화
    - 불필요한 의존성 제거
    - 트리 쉐이킹 적용
  - ISR (Incremental Static Regeneration) 설정
    - 글 목록 페이지: 10분마다 재생성
    - 글 상세 페이지: 요청 시 온디맨드 생성
  - 캐싱 전략 수립
    - Static 페이지 캐싱
    - Notion API 응답 캐싱

#### 5.2 반응형 디자인 개선
- **작업**:
  - 모바일 (320px ~ 640px):
    - 텍스트 크기 적절화
    - 버튼 터치 영역 최소 44px × 44px
    - 한 손 사용 최적화
  - 태블릿 (641px ~ 1024px):
    - 2열 레이아웃 확인
    - 사이드바 표시 방식 조정
  - 데스크톱 (1025px 이상):
    - 3열 레이아웃 확인
    - 전체 너비 활용
  - 개발자 도구로 각 breakpoint 테스트

#### 5.3 환경 변수 및 설정 정리
- **작업**:
  - `.env.local` 파일 정리
  - `.env.example` 생성 (환경 변수 템플릿)
  - Vercel 환경 변수 설정 준비
  - 빌드 설정 확인 (`next.config.js`)

#### 5.4 배포 준비
- **작업**:
  - GitHub 저장소 생성
  - 프로젝트 초기 커밋
    ```bash
    git init
    git add .
    git commit -m "초기 커밋: Notion CMS 기반 개인 개발 블로그"
    ```
  - Vercel 프로젝트 생성
  - GitHub와 Vercel 연동
  - Vercel에 환경 변수 설정 (NOTION_TOKEN, NOTION_DATABASE_ID)
  - 프로덕션 빌드 테스트:
    ```bash
    npm run build
    npm run start
    ```

#### 5.5 배포 후 검증
- **작업**:
  - 배포된 URL에서 모든 페이지 접근 확인
  - 모든 기능 정상 작동 확인:
    - 글 목록 표시
    - 글 상세 페이지 렌더링
    - 카테고리 필터링
    - 검색 기능
  - Lighthouse 성능 점수 확인:
    - Performance: 80점 이상
    - Accessibility: 90점 이상
    - Best Practices: 90점 이상
    - SEO: 90점 이상
  - 페이지 로드 시간 측정 (< 3초)
  - 모바일, 태블릿, 데스크톱에서 스크린샷 확인

### ⏱️ 예상 소요 시간
- 성능 최적화: 1시간 30분
- 반응형 디자인 개선: 1시간
- 환경 변수 정리: 30분
- 배포 준비: 1시간
- 배포 후 검증: 1시간
- **소계**: 5시간

### ✅ 완료 기준

- [ ] `npm run build` 명령 성공 (오류/경고 없음)
- [ ] Vercel 배포 성공
- [ ] 배포된 URL에서 모든 페이지 정상 작동
- [ ] Lighthouse 성능 점수 80점 이상
- [ ] 페이지 로드 시간 3초 이내
- [ ] 모바일/태블릿/데스크톱에서 레이아웃 정상 표시
- [ ] 모든 주요 브라우저에서 호환성 확인 (Chrome, Firefox, Safari, Edge)
- [ ] GitHub 저장소에 모든 코드 커밋
- [ ] `.env.example` 파일 생성됨 (민감 정보 제외)

### 💡 왜 이 순서인가?

- **성능 최적화**: 기능이 완성된 후에야 정확한 성능 측정 가능
- **배포**: 모든 기능과 최적화가 완료된 후 배포해야 사용자에게 최고 품질 제공
- **검증**: 프로덕션 환경에서의 실제 동작을 확인하는 중요한 단계

---

## 🗂️ 파일 구조 예상도

```
notion-cms-project/
├── src/
│   ├── app/
│   │   ├── layout.tsx              # Root Layout
│   │   ├── page.tsx                # 홈 페이지 (글 목록)
│   │   ├── post/
│   │   │   └── [slug]/
│   │   │       └── page.tsx        # 글 상세 페이지
│   │   ├── category/
│   │   │   └── [name]/
│   │   │       └── page.tsx        # 카테고리별 글 목록
│   │   ├── search/
│   │   │   └── page.tsx            # 검색 결과
│   │   ├── error.tsx               # 에러 페이지
│   │   └── not-found.tsx           # 404 페이지
│   ├── components/
│   │   ├── Header.tsx
│   │   ├── Footer.tsx
│   │   ├── Sidebar.tsx
│   │   ├── BlogCard.tsx
│   │   ├── BlogList.tsx
│   │   ├── PostHeader.tsx
│   │   ├── PostNavigation.tsx
│   │   ├── CategorySidebar.tsx
│   │   ├── SearchBar.tsx
│   │   ├── NotionBlock.tsx
│   │   ├── CodeBlock.tsx
│   │   └── ...
│   ├── lib/
│   │   ├── notion.ts               # Notion 클라이언트
│   │   ├── api/
│   │   │   ├── posts.ts
│   │   │   ├── content.ts
│   │   │   └── search.ts
│   │   ├── notion-block-renderer.ts
│   │   ├── metadata.ts
│   │   ├── utils/
│   │   │   ├── date.ts
│   │   │   ├── slug.ts
│   │   │   └── string.ts
│   │   └── config.ts
│   ├── types/
│   │   ├── post.ts
│   │   ├── category.ts
│   │   ├── notion.ts
│   │   └── ...
│   └── config/
│       └── site.ts                 # 사이트 설정
├── public/
│   └── ...                         # 정적 파일
├── docs/
│   ├── PRD.md
│   ├── ROADMAP.md
│   └── ...
├── .env.local                      # 환경 변수 (로컬)
├── .env.example                    # 환경 변수 템플릿
├── next.config.js
├── tailwind.config.js
├── tsconfig.json
├── package.json
└── README.md
```

---

## 📊 진행 상황 추적

각 Phase 완료 후 다음을 확인하세요:

```markdown
## Phase 1 체크리스트
- [ ] 프로젝트 초기 설정 완료
- [ ] npm run dev 정상 작동
- [ ] Notion API 환경 구축 완료

## Phase 2 체크리스트
- [ ] Notion API 함수 개발 완료
- [ ] 타입 정의 완료
- [ ] 공통 컴포넌트 개발 완료

## Phase 3 체크리스트
- [ ] 글 목록 페이지 완료
- [ ] 글 상세 페이지 완료
- [ ] Notion 블록 렌더링 완료

## Phase 4 체크리스트
- [ ] 카테고리 필터링 완료
- [ ] 검색 기능 완료
- [ ] SEO 최적화 완료

## Phase 5 체크리스트
- [ ] 성능 최적화 완료
- [ ] 배포 완료
- [ ] 배포 후 검증 완료
```

---

## 🔗 관련 문서

- [PRD (Product Requirements Document)](./PRD.md): 프로젝트 요구사항 정의
- 개발 중 참고할 문서들:
  - [Notion API Documentation](https://developers.notion.com)
  - [Next.js 공식 문서](https://nextjs.org)
  - [Tailwind CSS 공식 문서](https://tailwindcss.com)

---

**작성일**: 2026-06-05  
**상태**: 초안 (Draft)
