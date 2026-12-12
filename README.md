# appyfact-site

애피팩트(AppyFact) 사이트 https://appyfact.app 의 파일이에요. GitHub Pages로 올라가요 (main에 올리면 몇 분 뒤 반영).

## 파일
| 파일 | 내용 |
|---|---|
| `index.html` | 회사·앱 소개 |
| `privacy.html` | 개인정보 처리방침 (스토어에 적는 주소) |
| `terms.html` | 이용약관 |
| `support.html` | 지원·문의 |
| `app-ads.txt` | AdMob 광고 판매자 확인. **맨 위 폴더에 그대로 둬야 해요** |
| `sitemap.xml`, `robots.txt` | 검색엔진용 페이지 목록 |
| `CNAME` | 사용자 도메인 `appyfact.app` 연결. **지우면 사이트 주소가 끊겨요** |

## 지키는 것
- 개인정보 처리방침·약관의 원본은 앱 저장소 `easyfold-app`의 `web/privacy.html`, `web/terms.html`이에요. 앱 쪽을 고치면 여기에도 같이 올려요.
- 새 페이지를 올리면 `sitemap.xml`에 한 줄 추가해요.
- 이 저장소는 공개예요. 집 주소, 비밀번호, 키 같은 건 올리지 않아요.
- Cloudflare DNS는 "DNS only"(회색 구름)로 둬요. Search Console 인증용 TXT 레코드는 지우지 마세요.

## 할 일
- [ ] Search Console > Sitemaps에 `sitemap.xml` 제출
- [ ] `https://appyfact.app/app-ads.txt`가 열리는지, AdMob에서 "확인됨"인지 보기
- [ ] 앱 1.0에 로그인이 들어가면 `delete-account.html` 올리고 `sitemap.xml`에 추가
- 참고: 2026-12-10 Search Console 404 알림은 지운 `images/gradation-duel-icon.png` 때문일 가능성이 커요. 일부러 지운 파일이라 고칠 필요 없어요.

## 서비스를 접을 때
순서와 할 일은 앱 저장소 `easyfold-app`의 `docs/SHUTDOWN_CHECKLIST.md`에 있어요. 이 사이트와 도메인은 **맨 마지막**에 정리하고, 도메인은 1~2년 더 유지하는 걸 권해요.
