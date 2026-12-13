# BoxCat

1인 개발 스튜디오 **BoxCat** 의 홈페이지입니다. → https://boxcat.co.kr

빌드 과정 없는 정적 사이트(HTML/CSS/JS)이며, GitHub Pages 가 `main` 브랜치 루트를 그대로 서빙합니다.

## 페이지

| 주소 | 파일 | 내용 |
|---|---|---|
| `/` | `index.html` | 메인 (영어, 기본) |
| `/ko/` | `ko/index.html` | 메인 (한국어) |
| `/privacy/` | `privacy/index.html` | 앱별 개인정보처리방침 목록 (영어) |
| `/privacy/boxcat/` | `privacy/boxcat/index.html` | BoxCat: 3D Nonogram Puzzle 개인정보처리방침 (영어) |
| `/ko/privacy/` | `ko/privacy/index.html` | 앱별 개인정보처리방침 목록 (한국어) |
| `/ko/privacy/boxcat/` | `ko/privacy/boxcat/index.html` | BoxCat: 3D Nonogram Puzzle 개인정보처리방침 (한국어) |
| 없는 주소 | `404.html` | 404 페이지 (영·한 함께) |

언어는 머리글의 **EN | 한국어** 버튼으로 바꿉니다. 브라우저 언어에 따른 자동 이동은 하지 않습니다.

## 파일 구조

```
.
├── index.html, ko/index.html     # 메인 (영어 / 한국어)
├── privacy/, ko/privacy/         # 개인정보처리방침 (영어 / 한국어)
├── 404.html                      # 없는 주소
├── styles.css                    # 모든 페이지 공용 스타일
├── script.js                     # 바닥글 연도 자동 갱신
├── favicon.ico
├── assets/
│   ├── icon/                     # 로고(logo.svg)·파비콘·앱 아이콘 세트
│   ├── boxcat_feature.jpg        # 대표 이미지 (한국어)
│   ├── boxcat_feature_en.jpg     # 대표 이미지 (영어)
│   ├── boxcat_app_icon_256.png   # 게임 앱 아이콘 (방침 목록용)
│   └── logo.png                  # 예전 로고 (보관용)
├── CNAME                         # 커스텀 도메인 boxcat.co.kr
├── google680bb78561839e3e.html   # Google 사이트 소유 확인
└── .nojekyll                     # GitHub Pages 의 Jekyll 처리 끄기
```

## 로컬에서 보기

`/ko/`, `/privacy/` 같은 경로와 절대경로 에셋을 쓰므로 간단한 서버로 여는 것을 권장합니다.

```bash
python -m http.server 8000
# → http://localhost:8000
```

## 수정할 때

- **문구는 두 언어를 함께** 고쳐 주세요. 영어 `index.html` 과 한국어 `ko/index.html` 은 구조가 같습니다.
- **Google Play 링크**: 앱이 공개되면 두 메인 페이지의 작품 카드(`.feature-card`) `href="#"` 를 스토어 주소로 바꿉니다.
- **다음 작품**: `.next-box` 칸의 제목과 소개 한 줄을 채웁니다.
- **문의 이메일**(`boxcathq@gmail.com`)을 바꿀 땐 모든 페이지의 `mailto:` 링크와 표시 글자를 함께 확인합니다.

## 바꾸면 안 되는 것

아래 항목은 Google Play 스토어 설정에 등록되어 있습니다.

- `/privacy/boxcat/` 주소 — 앱 개인정보처리방침 URL. 항상 열려 있어야 합니다.
- 개인정보처리방침 본문(`privacy/boxcat/`, `ko/privacy/boxcat/`) — 내용을 바꾸면 시행일을 함께 갱신해야 합니다.
- 사이트 주소 `https://boxcat.co.kr`, 연락처 `boxcathq@gmail.com`
- `CNAME`, `google680bb78561839e3e.html`, `.nojekyll`

## 배포

`main` 에 푸시하면 GitHub Pages 가 자동으로 배포합니다(보통 1~2분).
