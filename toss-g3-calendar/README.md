# g3-calendar — 2028 입시 캘린더 (앱인토스 미니앱)

`mini-apps/g3-calendar/index.html` 단일 파일 웹앱을 앱인토스 `.ait` 번들로 빌드하는 폴더입니다.

- 앱 이름(appName): `g3-calendar` (앱인토스 콘솔에 등록한 이름과 동일해야 함)
- 웹 번들 디렉토리: `dist` (`index.html` 한 파일이 그대로 들어감)
- 권한(permissions): 없음 — 모든 데이터는 기기 `localStorage`에만 저장

## 빌드

```bash
npm install
npm run build     # prebuild(index.html -> dist/index.html) 후 ait build -> g3-calendar.ait
```

결과물은 이 폴더의 `g3-calendar.ait` 하나입니다. 앱인토스 콘솔에 그대로 업로드하면 됩니다.
