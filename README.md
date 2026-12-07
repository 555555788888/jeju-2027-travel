# jeju-2027-travel
2027 제주도 여행 일정 안내 (2027-01-27 ~ 01-29, 3인)

## 구조
- `index.html` — 화면. 예약번호는 PBKDF2 + AES-GCM 암호문만 들어 있고, 비밀번호 입력 시 브라우저에서 복호화돼 모자이크가 풀립니다(복사 버튼 포함).
- `data/travel.json` — 예산·지출·렌터카·1~3일차 일정·공지. 페이지가 열릴 때 `./data/travel.json?t=...`로 불러와 그립니다.
- `data/receipts/` — 예약 확인 사진 3장(트립닷컴 항공+호텔 1장, 찜카 렌터카 2장). **평문 이미지는 저장소에 없다.** 리사이즈한 JPEG를 사진마다 따로 `index.json`의 salt로 만든 키(예약번호와 같은 비밀번호·같은 방식: PBKDF2-HMAC-SHA256 310,000회 + AES-256-GCM, 사진별 IV)로 암호화해 `trip.json`·`car1.json`·`car2.json`에 담았다. 잠금을 풀면 브라우저 메모리에서만 복호화해 blob URL로 그리는데, 세 장을 동시에 받지 않고 도착하는 대로 한 장씩 보여 준다. 가리면 즉시 revoke 한다. 원본 캡처는 `attachments/`에만 있고 저장소에는 올리지 않는다.
- `robots.txt` — `Disallow: /` (검색엔진 차단, 링크로만 접근)

## 관리자 저장 방식
- 페이지 아래 `⚙️ 관리자` → 비밀번호(이 브라우저에서 최초 1회 설정) → 관리자 패널.
- 패널의 **GitHub 연동**에 Fine-grained PAT를 붙여 넣으면 이 기기의 `localStorage`에만 저장되고, 지출·렌터카·일정 수정이 GitHub Contents API(`PUT /repos/555555788888/jeju-2027-travel/contents/data/travel.json`)로 `main`에 바로 커밋됩니다. GitHub Pages 반영은 약 1~2분.
- 토큰이 없으면 수정 내용은 그 브라우저에만 임시로 보입니다(공유 안 됨).
- 토큰은 공개 저장소 코드에 절대 넣지 않습니다(Secret Scanning이 즉시 폐기).

## 새로고침해도 저장한 내용이 사라지지 않는 방식
- 커밋에 성공하면 커밋한 데이터와 `updatedAt`·커밋 SHA를 `localStorage`(`jeju2027-cache-v3`)에 남깁니다. 토큰이 있는 기기는 추가로 GitHub API에서 최신본을 바로 받아 옵니다.
- 페이지를 열 때 `data/travel.json`(사이트 반영본)의 `updatedAt`이 로컬 캐시보다 **과거**면(Pages 반영 대기 중) 로컬 캐시를 그대로 보여 주고, 반영이 끝나면(최대 약 2분마다 확인) 자동으로 최신 원격본으로 바꿉니다.
- 저장이 끝나면 화면 하단 고정 토스트로 "✅ 저장 완료!"(GitHub 반영 완료 · 다른 기기엔 약 1~2분) 또는 "⚠️ 이 기기에만 저장했어요"를 띄웁니다.
- Github Pages는 `data/travel.json`을 `cache-control: max-age=600`으로 내려주므로, 방문자 브라우저에는 최대 10분까지 예전 파일이 남을 수 있습니다(그래서 위 캐시 비교가 필요합니다).
