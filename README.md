# jeju-2027-travel
2027 제주도 여행 일정 안내 (2027-01-27 ~ 01-29, 3인)

## 구조
- `index.html` — 화면. 예약번호는 PBKDF2 + AES-GCM 암호문만 들어 있고, 비밀번호 입력 시 브라우저에서 복호화돼 모자이크가 풀립니다(복사 버튼 포함).
- `data/travel.json` — 예산·지출·렌터카·1~3일차 일정·공지. 페이지가 열릴 때 `./data/travel.json?t=...`로 불러와 그립니다.
- `robots.txt` — `Disallow: /` (검색엔진 차단, 링크로만 접근)

## 관리자 저장 방식
- 페이지 아래 `⚙️ 관리자` → 비밀번호(이 브라우저에서 최초 1회 설정) → 관리자 패널.
- 패널의 **GitHub 연동**에 Fine-grained PAT를 붙여 넣으면 이 기기의 `localStorage`에만 저장되고, 지출·렌터카·일정 수정이 GitHub Contents API(`PUT /repos/555555788888/jeju-2027-travel/contents/data/travel.json`)로 `main`에 바로 커밋됩니다. GitHub Pages 반영은 약 1~2분.
- 토큰이 없으면 수정 내용은 그 브라우저에만 임시로 보입니다(공유 안 됨).
- 토큰은 공개 저장소 코드에 절대 넣지 않습니다(Secret Scanning이 즉시 폐기).
