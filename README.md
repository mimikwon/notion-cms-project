# Notion CMS 기반 개인 개발 블로그 📝

Notion을 CMS로 활용하는 모던 기술 블로그입니다. Notion에서 글을 작성하면 자동으로 웹사이트에 반영됩니다.

## ✨ 주요 특징

```
✅ Notion API 연동 (실시간 콘텐츠 동기화)
✅ 모던 디자인 (Shadcn/ui + Tailwind CSS)
✅ 카테고리별 필터링
✅ 검색 기능
✅ 반응형 디자인 (모바일/태블릿/데스크톱)
✅ SEO 최적화
✅ TypeScript 타입 안전성
✅ Vercel 배포 준비 완료
```

## 🛠 기술 스택

| 기술 | 버전 | 역할 |
|------|------|------|
| **Next.js** | 15.5.18 | 풀스택 프레임워크 |
| **React** | 19.1.0 | UI 라이브러리 |
| **TypeScript** | 5 | 타입 안전성 |
| **Tailwind CSS** | 4 | 유틸리티 CSS |
| **Shadcn/ui** | - | UI 컴포넌트 |
| **@notionhq/client** | - | Notion API |
| **Lucide React** | - | 아이콘 라이브러리 |

## 📁 프로젝트 구조

```
src/
├── app/
│   ├── page.tsx                  # 홈 페이지 (글 목록)
│   ├── post/
│   │   └── [slug]/
│   │       └── page.tsx          # 글 상세 페이지
│   ├── category/
│   │   └── [name]/
│   │       └── page.tsx          # 카테고리별 글 목록
│   └── layout.tsx
│
├── components/
│   ├── BlogCard.tsx              # 글 카드 컴포넌트
│   ├── BlogList.tsx              # 글 목록 컴포넌트
│   ├── CategoryFilter.tsx        # 카테고리 필터
│   ├── SearchBar.tsx             # 검색창
│   ├── layout/                   # 레이아웃 컴포넌트
│   └── ui/                       # shadcn/ui 컴포넌트
│
├── lib/
│   ├── notion.ts                 # Notion 클라이언트 설정
│   ├── api/
│   │   ├── posts.ts              # 글 목록 조회
│   │   └── post.ts               # 개별 글 조회
│   ├── notion-block-renderer.ts  # Notion 블록 렌더링
│   └── utils.ts
│
├── types/
│   └── notion.ts                 # Notion 데이터 타입 정의
│
└── public/
    └── images/                   # 블로그 이미지
```

## 🚀 빠른 시작

### 1️⃣ Notion API 설정

1. [Notion Developers](https://www.notion.so/my-integrations)에서 새 Integration 생성
2. API 토큰 복사
3. `.env.local` 파일 생성:
```bash
NEXT_PUBLIC_NOTION_API_KEY=your_api_token_here
NEXT_PUBLIC_NOTION_DATABASE_ID=your_database_id_here
```

### 2️⃣ 설치

```bash
npm install
```

### 3️⃣ 개발 서버 실행

```bash
npm run dev
```

브라우저에서 `http://localhost:3000` 열기

### 4️⃣ 블로그 콘텐츠 추가

Notion에서 데이터베이스 생성 후 글 추가:
- Title: 글 제목
- Category: 카테고리 (Select)
- Tags: 태그 (Multi Select)
- Published: 발행일 (Date)
- Status: 발행됨 (Select)
- Content: 본문 (Page Content)

## ✏️ 블로그 커스터마이징

### 🎨 스타일 커스터마이징

`tailwind.config.ts`에서 색상 변경:

```typescript
theme: {
  colors: {
    primary: '#3b82f6',      // 주 색상
    secondary: '#8b5cf6',    // 보조 색상
  },
}
```

### 🏷️ 카테고리 추가

Notion 데이터베이스의 Category 필드에서 새로운 옵션 추가:
- React, Next.js, TypeScript 등 원하는 카테고리 생성

### 🔑 환경 변수 설정

`.env.local` 파일에 다음 정보 추가:
```bash
NEXT_PUBLIC_NOTION_API_KEY=your_api_token
NEXT_PUBLIC_NOTION_DATABASE_ID=your_database_id
```

### 📝 Notion 데이터베이스 설정

Notion에서 다음 필드를 포함한 데이터베이스 생성:
- **Title**: 글 제목
- **Category**: 카테고리 (Select)
- **Tags**: 태그 (Multi Select)
- **Published**: 발행일 (Date)
- **Status**: 상태 (Select: 초안/발행됨)
- **Slug**: URL 슬러그 (Text)
- **Excerpt**: 글 요약 (Text)

## 📖 페이지 구조

### 홈 페이지 (`/`) - 글 목록

```
Header (블로그 제목, 네비게이션)
   ↓
Search Bar (검색창)
   ↓
Category Filter (카테고리 필터)
   ↓
Blog List (글 목록)
  ├─ Blog Card (제목, 카테고리, 작성일, 요약)
  └─ Tag (태그)
```

### 글 상세 페이지 (`/post/[slug]`) ⭐

```
Post Header
  ├─ 글 제목
  ├─ 카테고리
  ├─ 작성일
  └─ 태그

Post Content
  └─ Notion 블록 렌더링 (제목, 단락, 코드, 리스트 등)

Navigation
  ├─ 이전 글
  └─ 다음 글
```

### 카테고리 페이지 (`/category/[name]`)

```
Category Header (카테고리 제목)
   ↓
Blog List (해당 카테고리의 글 목록)
```

## 🎨 스타일 커스터마이징

### 색상 변경

`tailwind.config.ts`:

```typescript
theme: {
  colors: {
    primary: '#3b82f6',      // 파란색
    secondary: '#8b5cf6',    // 보라색
  },
}
```

### 성분 수정

각 컴포넌트의 Tailwind 클래스 수정:

```tsx
// ProjectCard.tsx - 경계 색상 변경
<div className="border-blue-200 dark:border-blue-800">
```

## 🔄 Notion API 연동

이 프로젝트는 Notion API를 통해 실시간으로 콘텐츠를 동기화합니다:

```typescript
// lib/api/posts.ts
- Notion 데이터베이스에서 게시된 글 목록 조회
- 필터링: Status = "발행됨"
- 정렬: Published (최신순)

// lib/api/post.ts
- 개별 글의 전체 내용 조회
- Notion 블록을 마크다운으로 변환
```

## 📦 빌드 및 배포

### 로컬 빌드

```bash
npm run build
npm run start
```

### Vercel 배포 (권장)

```bash
npm install -g vercel
vercel
```

또는 GitHub 리포지토리를 [Vercel](https://vercel.com)에 연결:

1. https://vercel.com 방문
2. "Import Project" 클릭
3. 저장소 선택
4. 배포 완료! 🎉

### 다른 호스팅

- **Netlify**: GitHub 자동 배포
- **AWS Amplify**: AWS 콘솔 연결
- **Railway**: 간단한 배포

## 📸 Notion에서 이미지 사용

Notion에서 추가한 이미지는 자동으로 렌더링됩니다:

1. Notion에서 글 작성 시 이미지 삽입
2. 블록 렌더러에서 자동 감지
3. 웹사이트에 표시

**이미지 최적화**:
- Next.js의 `next/image` 사용
- 자동 포맷 변환 (WebP)
- 반응형 이미지

## 🔍 페이지 메타데이터

각 페이지의 SEO 최적화:

```typescript
export const metadata: Metadata = {
  title: '포트폴리오 | 당신의 이름',
  description: '포트폴리오 설명',
  openGraph: {
    title: '포트폴리오 | 당신의 이름',
    type: 'website',
    url: 'https://yoursite.com',
  },
};
```

## 🚀 성능 최적화

스타터킷에 포함된 최적화:

- ✅ Next.js 자동 최적화
- ✅ 정적 사이트 생성 (SSG)
- ✅ 이미지 자동 최적화 (`next/image`)
- ✅ 코드 분할 (Code Splitting)
- ✅ Turbopack 빌드 엔진

성능 확인:

```bash
npm run build  # 빌드 크기 확인
```

## 📝 스크립트 명령어

```bash
npm run dev      # 개발 서버 (http://localhost:3000)
npm run build    # 프로덕션 빌드
npm run start    # 프로덕션 서버 실행
npm run lint     # 린트 확인
```

## 🐛 문제 해결

### 포트가 이미 사용 중인 경우

```bash
npm run dev -- -p 3001
```

### 캐시 문제

```bash
rm -rf .next
npm run dev
```

### 빌드 에러

```bash
npm run lint      # 린트 확인
npm install       # 의존성 재설치
npm run build     # 빌드 재시도
```

## 📚 추가 리소스

### 공식 문서

- [Next.js 문서](https://nextjs.org/docs)
- [React 문서](https://react.dev)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [Shadcn/ui](https://ui.shadcn.com)
- [Framer Motion](https://www.framer.com/motion)

### 유용한 도구

- [Vercel Analytics](https://vercel.com/analytics)
- [Google PageSpeed Insights](https://pagespeed.web.dev)
- [Lighthouse](https://developers.google.com/web/tools/lighthouse)

## 📋 체크리스트

블로그 배포 전 확인사항:

- [ ] Notion API 토큰 생성
- [ ] Notion 데이터베이스 생성
- [ ] `.env.local` 파일 설정
- [ ] 첫 번째 글 작성 (Notion에서)
- [ ] 글 목록 페이지 테스트
- [ ] 글 상세 페이지 테스트
- [ ] 카테고리 필터링 테스트
- [ ] 검색 기능 테스트
- [ ] 모바일 반응형 테스트
- [ ] 브라우저 호환성 테스트 (Chrome, Firefox, Safari)
- [ ] 성능 최적화 (Lighthouse)
- [ ] Vercel 배포

## 🤝 기여

개선 사항을 제안하고 싶으신가요?

```bash
git checkout -b feature/your-feature
git commit -m "feat: add your feature"
git push origin feature/your-feature
```

## 📄 라이선스

MIT License - 자유롭게 사용하세요!

---

## 🎉 시작하기

```bash
# 1. 저장소 클론
git clone <repository>
cd notion-cms-project

# 2. 의존성 설치
npm install

# 3. .env.local 설정
# NEXT_PUBLIC_NOTION_API_KEY와 NEXT_PUBLIC_NOTION_DATABASE_ID 추가

# 4. 개발 서버 시작
npm run dev

# 5. 브라우저에서 http://localhost:3000 열기
# 6. Notion에서 글 작성 후 블로그에서 확인!
```

**당신의 기술 블로그를 만들어보세요! 🚀**

더 자세한 정보는 [docs/PRD.md](./docs/PRD.md)를 참고하세요.

## 📚 추가 리소스

- [Notion API 문서](https://developers.notion.com)
- [Next.js 문서](https://nextjs.org/docs)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [Shadcn/ui](https://ui.shadcn.com)

## 🚀 배포

이 프로젝트는 Vercel에 최적화되어 있습니다:

```bash
npm install -g vercel
vercel
```

또는 [Vercel](https://vercel.com)에서 GitHub 저장소를 연결하세요.
