# layer-contrast-check — 글자 색 대비 검사기

## 한 줄 요약
디자인 색 조합(글자색과 배경색)이 **읽기에 충분한 대비인지** 계산해, 기준에 못 미치면 CI를 실패시키는 검사기입니다.

## 핵심 기능
- 반투명 글자·배경도 겹친 결과 색을 계산해 WCAG 2.2 대비 비율을 냅니다.
- 기본 기준은 4.5:1이고, 쌍마다 원하는 기준(`minimum`)을 정할 수 있습니다.
- 한 번에 1~1,000쌍을 검사하고, 이름별 비율·통과 여부·종료 코드(0 통과, 1 미달, 2 입력 오류)를 돌려줍니다.
- JavaScript에서 `checkContrastPairs()`로 같은 검사를 쓸 수 있습니다.
- 의존성 0개, 외부 전송 없음.

## 사용법
1. Node.js 22 이상을 준비합니다.
2. 설치합니다.

```sh
npm install layer-contrast-check
```

3. 색 목록을 표준 입력으로 넣고 실행합니다.

```sh
echo '{"canvas":"#fff","pairs":[{"name":"body","text":"#000","surface":"#fff"}]}' | npx layer-contrast-check
```

결과: `{"results":[{"name":"body","ratio":21,"minimum":4.5,"pass":true}]}`

## 현재 상태
- **공개·운영 중:** npm에 `layer-contrast-check` **0.1.0**이 올라가 있습니다(2026-11-27 게시). GitHub 릴리스 v0.1.0 ZIP도 있습니다.
- 무료·MIT.
- 주의: 단색만 계산합니다. 그라데이션·사진·CSS 변수·필터·다른 색 공간은 범위 밖이고, 실제 브라우저 화면을 보는 것은 아닙니다.

## 더 보기
- [CHANGELOG.md](CHANGELOG.md) · [SECURITY.md](SECURITY.md)
