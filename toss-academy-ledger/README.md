# academy-ledger — 학원비 통장 (앱인토스 미니앱)

`mini-apps/academy-ledger/index.html` 단일 파일 웹앱을 앱인토스 `.ait` 번들로 빌드하는 폴더입니다.

- 앱 이름(appName): `academy-ledger` (앱인토스 콘솔에 등록한 이름과 동일해야 함)
- 웹 번들 디렉토리: `dist` (`index.html` 한 파일이 그대로 들어감)
- 권한(permissions): 없음 — 모든 데이터는 기기 `localStorage`에만 저장

## 빌드

```bash
npm install
npm run build     # prebuild(index.html -> dist/index.html) 후 ait build -> academy-ledger.ait
```

결과물은 이 폴더의 `academy-ledger.ait` 하나입니다. 앱인토스 콘솔에 그대로 업로드하면 됩니다.

## CI (선택)

`.github/workflows/build-ait.yml`을 리포에 추가하면 `toss-academy-ledger/**` 변경 시
Node 22로 자동 빌드하고 `academy-ledger-ait` 아티팩트로 `.ait`를 올립니다.
