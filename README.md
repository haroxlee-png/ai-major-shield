# 우리 아이 전공 AI 방어력 테스트 — ai-major-shield

바다정원 블로그(https://m.blog.naver.com/sileolee) 유입용 독립 웹앱.
단일 HTML 파일, 외부 라이브러리·폰트 의존 없음.

- 공개 예정 주소: https://haroxlee-png.github.io/ai-major-shield/
- 자료: Dallas Fed WP2642 (2026.11.24) · 한국경제인협회 조사 (2026.11.10)

## 구성

```
index.html      앱 본체 (인트로 · 5단계 질문 · 결과 리포트)
manifest.json   PWA 매니페스트
sw.js           오프라인 캐시 (installable 조건 충족)
icon.svg        벡터 아이콘
icon-192.png    홈 화면 아이콘 (192)
icon-512.png    홈 화면 아이콘 (512, maskable)
og-cover.png    카카오톡·SNS 공유 미리보기 이미지 (1200x630)
```

## 화면

1. **인트로** — 390x844 한 화면에 스크롤 없이 들어오게 고정 (`.intro`는 `100dvh`, `overflow:hidden`)
2. **1단계** — 전공 계열 8종 선택
3. **2~5단계** — AI 활용 · 대학원 · 숫자 읽기 · 문제 해결 (각 4지선다)
4. **결과 리포트** — 종합 점수(100점) + 등급, 한경협 3대 역량 바(기업 조사 점수 세로선 대비),
   전공별 댈러스 연은 팩트 진단, 맞춤 처방 3가지, 공유/칼럼/다시하기

### 점수 모델

```
역량 = (데이터 해석 + 문제정의 + 비판적 사고) / 3   (문항 가중치 합산, 46~94)
방어 = 전공별 AI 노출도 지수 (본 앱 자체 산정, 44~82)
종합 = 38 + 60 × (0.68 × 역량정규화 + 0.32 × 노출도정규화)
등급 = S 88↑ / A 80↑ / B+ 72↑ / B 64↑ / C+ 56↑ / C
```

## 배포 (저장소 생성은 직접)

1. 폰에서 https://github.com/new → Repository name `ai-major-shield`, **Public**, README 없이 생성
2. 이 폴더를 `main` 브랜치로 push (createRepository 권한이 없어 자동 생성 불가)
3. Settings → Pages → Branch `main` / `/ (root)` → Save
4. 30~60초 뒤 https://haroxlee-png.github.io/ai-major-shield/ 확인
5. 카카오톡 미리보기는 `og-cover.png` 절대 주소를 사용 (index.html `<meta property="og:image">`)

## 수정 시

- 색·타이포는 `:root` 토큰만 바꾸면 된다.
- 계열별 문구는 `MAJORS` 배열, 문항은 `QUESTIONS` 배열에서 수정.
- 고친 뒤 아래를 다시 확인: 인트로 무스크롤(`introScrollH === innerHeight`), 결과 화면 가로 넘침 0.
