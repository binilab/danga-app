# DANGA

옷 입은 사진을 올리면 다른 사람들이 좋아요와 댓글로 평가해 주는 커뮤니티입니다. 좋아요를 많이 받은 글은 주간·월간 랭킹에 올라갑니다.

Next.js 16, TypeScript, Tailwind CSS로 만들었고 로그인과 DB는 Supabase, 이미지는 Cloudflare R2에 저장합니다.

## 할 수 있는 것

- 구글 로그인, 사진과 태그를 넣어 글쓰기
- 좋아요, 댓글, 신고, 알림
- 키워드와 태그로 검색
- 주간·월간 랭킹 50위까지 보기
- 내가 쓴 글과 댓글 보기, 프로필 수정, 탈퇴
- 관리자 화면에서 신고 처리

댓글 정렬은 아직 없습니다.

## 실행

```bash
npm install
npm run dev
```

`.env.local`에 아래 값이 필요합니다.

```env
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...

R2_ACCOUNT_ID=...
R2_ACCESS_KEY_ID=...
R2_SECRET_ACCESS_KEY=...
R2_BUCKET_NAME=...
R2_PUBLIC_BASE_URL=...

APP_ENCRYPTION_KEY=...   # base64 32바이트
```

Supabase에서는 `docs/sql/`의 SQL을 아래 순서로 실행하고, 구글 로그인을 켠 다음 Redirect URL에 `/auth/callback`을 넣어야 합니다.

`profiles` → `posts` → `posts_tags` → `votes` → `notifications` → `reports` → `profiles_encryption`(선택)

관리자 화면은 `profiles.role`이 `admin`인 계정만 들어갈 수 있습니다. 글과 계정은 바로 지우지 않고 `deleted_at`에 날짜만 남깁니다.
