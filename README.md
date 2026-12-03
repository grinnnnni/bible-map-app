# 성경 역사 지도 (안드로이드 앱)

Claude 아티팩트 "성경 역사 지도"를 Capacitor로 감싼 안드로이드 앱입니다.
GitHub에 push하면 GitHub Actions가 APK를 자동으로 빌드합니다.

## 폴더 구조
```
www/index.html                 앱 화면 (아티팩트 HTML)
resources/                     앱 아이콘과 시작 화면 원본
capacitor.config.json          앱 이름과 패키지 ID
.github/workflows/android.yml  자동 빌드 설정
```

## 1. GitHub에 올리기
GitHub에서 새 저장소(예: `bible-map-app`)를 만든 뒤 아래를 실행합니다.
```bash
cd bible-map-app
git init
git add .
git commit -m "성경 역사 지도 앱"
git branch -M main
git remote add origin https://github.com/내아이디/bible-map-app.git
git push -u origin main
```

## 2. APK 받기
- 저장소의 **Actions** 탭에서 실행 중인 빌드(5~8분)가 끝나면 맨 아래 **Artifacts**의 `bible-map-apk`를 받습니다(zip 안에 APK).
- 휴대폰으로 바로 받고 싶다면 버전 태그를 붙이세요. **Releases**에 APK가 첨부됩니다.
  ```bash
  git tag v1.0.0
  git push origin v1.0.0
  ```

## 3. 휴대폰에 설치
APK를 휴대폰에서 열고 "출처를 알 수 없는 앱 설치"를 허용하면 설치됩니다.

## 내용 수정하기
`www/index.html`을 고친 뒤 commit하고 push하면 새 APK가 다시 빌드됩니다.
Claude에서 아티팩트를 수정했다면 HTML을 다시 받아 `www/index.html`에 덮어쓰세요.

## 참고
- 아티팩트의 "질문하기" 탭은 Claude 안에서만 작동해 앱에서는 뺐습니다.
- 글꼴은 Google Fonts에서 불러옵니다. 인터넷이 없으면 기본 글꼴로 보이고, 내용은 그대로 작동합니다.
- 지금 만들어지는 APK는 테스트용(debug) 서명입니다. Play 스토어에 올리려면 릴리스 서명 키를 만들어 `assembleRelease`/`bundleRelease`로 빌드해야 합니다.
- PC에서 직접 빌드하려면 Node.js, JDK 21, Android Studio를 설치한 뒤
  `npm ci && npx cap add android && npx capacitor-assets generate --android && npx cap open android`
