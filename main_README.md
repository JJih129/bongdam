# 봉담 안전지도 대작전

봉담읍 청소년 안전 교육 RPG — 브라우저에서 바로 플레이할 수 있습니다.

## ▶ 플레이

- **https://jjih129.github.io/bongdam/** (GitHub Pages · 공식 주소)

[최신 웹 게시 기록](https://github.com/JJih129/bongdam/commits/main/)

- 경량 웹판: `index.html` 약 2.7MB + 외부 `assets/` (오프라인 캐시 지원 PWA)
- 진행 저장은 브라우저(localStorage)에 보관됩니다
- 지원: Chrome / Edge / Firefox / Safari 14+ · 태블릿·폰은 **가로 화면**

> 예전 주소 bongdam-safety.netlify.app 는 더 갱신되지 않습니다. 위 GitHub Pages 주소를 쓰세요.

## QA 사례 · 마지막 보스가 나타나지 않던 웹판

최종 구간에 도달해도 보스가 생성되지 않아 플레이어가 게임을 끝낼 수 없는 문제가 있었습니다. v400 배포 기록에는 생성 문제 수정 후 **5회 연속 완주**한 결과가 남아 있습니다. 태블릿에서는 조사 버튼이 가려지거나 키보드용 안내가 표시되는 문제도 따로 수정했습니다. [완주 검증 기록](https://github.com/JJih129/bongdam/commit/a610b1e27cc3f4710440b3345c843a4f92e5c5e8) · [태블릿 조작 수정 기록](https://github.com/JJih129/bongdam/commit/54ff8a996502ef5aae39963695258fe7af23519a)


## 🛠 개발 · 인수인계

이 `main` 브랜치는 **웹 게시 산출물**입니다. GitHub Pages 가 이 브랜치를 빌드 없이 그대로 서빙합니다.
코드를 수정하거나 다른 PC에서 이어서 작업하려면 **`source` 브랜치**(개발 원본)를 받으세요.

```bash
git clone -b source https://github.com/JJih129/bongdam.git 봉담
cd 봉담
node 검수도구/tools/bundle.js src 봉담지킴이_게시용_v338_final.html
```

마지막 명령이 `src/` 트리를 단일 HTML(약 45MB)로 재조립합니다(1초). 자세한 구조·워크플로·QA 절차는
[`source` 브랜치의 README](https://github.com/JJih129/bongdam/blob/source/README.md)에 있습니다.

| 브랜치 | 내용 |
|---|---|
| `main` | 웹 게시본 (경량 HTML + assets, 인게임 에디터 제외) — `source` 의 `node publish.js` 가 올림 |
| `source` | 개발 원본 (src 트리 + QA 하네스 + 문서) |
