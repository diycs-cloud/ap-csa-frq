# AP CSA FRQ 채점 트레이너 · DIYCS

DIYCS(100% 온라인 코딩 학원)의 무료 AP CSA FRQ 연습·채점 도구를 GitHub Pages로 서비스하는 저장소입니다.
서버 비용 0원, 회원가입 없이 브라우저에서 바로 열립니다.

- 랜딩: https://diycs-cloud.github.io/ap-csa-frq/
- 2026년 대비 세트(4문항 · 25점): https://diycs-cloud.github.io/ap-csa-frq/2026/
- 2023–2025 기출 세트(12문항 · 연도별 9점): https://diycs-cloud.github.io/ap-csa-frq/2023-2025/

## 구조

```
index.html          랜딩 페이지 (연도 세트 선택 · 상담 연결)
2026/index.html     2026년용 트레이너 (단일 HTML, 외부 의존성 없음)
2023-2025/index.html  2023–2025년용 트레이너 (단일 HTML, 외부 의존성 없음)
assets/             DIYCS 로고 이미지
```

## 고칠 때

1. 트레이너 본문은 `2026/index.html`, `2023-2025/index.html`을 직접 고칩니다(각 파일 하나로 완결).
2. 아래 값을 바꾸면 응답 기록이 Google 시트(Apps Script 웹 앱)로 전송됩니다.

   ```js
   const APPS_SCRIPT_URL = "";   // 배포된 .../exec 주소를 넣습니다
   ```

   비어 있으면 앱 안에서만 임시 접수번호가 보이고 서버로 전송하지 않습니다.
3. 바꾼 파일을 이 저장소에 커밋·푸시하면 1~2분 안에 공개 페이지에 반영됩니다.

## 채점 기준

- 2026년: 4문항, 문항당 1점, 25점 만점(1-Point Penalty 폐지).
- 2023–2025년: 연도별 4문항, 연도별 9점(7/7/5/6), 총 36점.

## 문의

DIYCS · 0507-1368-9700 · diycs.angel@gmail.com · https://diy-cs.com
