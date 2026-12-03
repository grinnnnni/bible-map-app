# 성경 역사 지도 (안드로이드 앱)

Claude 아티팩트 "성경 역사 지도"를 Capacitor 8로 감싼 안드로이드 앱입니다.
GitHub에 push하면 GitHub Actions가 자동으로 빌드합니다.

- `bible-map-test.apk`: 휴대폰에 직접 설치해 보는 테스트용
- `bible-map-release.aab`: Google Play에 올리는 파일 (서명 키를 등록해야 만들어짐)

## 폴더 구조
```
www/index.html                 앱 화면 (아티팩트 HTML)
resources/                     앱 아이콘과 시작 화면 원본
docs/privacy.html              개인정보처리방침 (Play 등록에 필요)
capacitor.config.json          앱 이름과 패키지 ID
.github/workflows/android.yml  자동 빌드 설정
```

---

## Google Play 등록 순서

### 0. 패키지 ID 정하기 (처음 한 번, 이후 변경 불가)
`capacitor.config.json`의 `"appId": "com.biblemap.app"`을 나만의 값으로 바꾸세요.
예: `com.hong.biblemap` (영문 소문자, 점으로 구분). Play에 한 번 올리면 바꿀 수 없습니다.

### 1. 업로드 서명 키 만들기 (처음 한 번)
JDK가 설치된 PC에서 실행합니다. (Android Studio를 설치했다면 JDK가 포함되어 있습니다.)
```bash
keytool -genkeypair -v -keystore upload.jks -alias upload -keyalg RSA -keysize 2048 -validity 10000
```
비밀번호와 이름 등을 묻습니다. **upload.jks 파일과 비밀번호는 안전한 곳에 백업하고, 절대 git에 올리지 마세요.**

### 2. 키를 GitHub Secrets에 등록
먼저 키 파일을 base64 글자로 바꿉니다.
- Windows(PowerShell): `[Convert]::ToBase64String([IO.File]::ReadAllBytes("upload.jks")) | Set-Clipboard`
- Mac: `base64 -i upload.jks | pbcopy`

저장소의 **Settings → Secrets and variables → Actions → New repository secret**에서 4개를 등록합니다.

| 이름 | 값 |
|---|---|
| `KEYSTORE_BASE64` | 위에서 복사한 긴 글자 |
| `KEYSTORE_PASSWORD` | 키스토어 비밀번호 |
| `KEY_ALIAS` | `upload` |
| `KEY_PASSWORD` | 키 비밀번호 (따로 안 정했으면 키스토어 비밀번호와 같음) |

등록 후 push하거나 Actions 탭에서 **Run workflow**를 누르면 Artifacts에 `bible-map-release.aab`가 함께 나옵니다.

### 3. 개인정보처리방침 주소 만들기
1. `docs/privacy.html` 맨 아래 이메일을 본인 것으로 바꾸고 push
2. **Settings → Pages → Branch: main, 폴더: /docs** 저장
3. 주소: `https://내아이디.github.io/bible-map-app/privacy.html`

### 4. Play Console 가입과 앱 만들기
1. https://play.google.com/console 에서 개발자 계정 가입 (1회 등록비 25달러, 본인 인증)
2. **앱 만들기** → 이름 "성경 역사 지도", 언어 한국어, 앱, 무료
3. **앱 콘텐츠**에서 작성: 개인정보처리방침 주소, 광고 없음, 콘텐츠 등급 설문, 타겟 연령, 데이터 보안(수집하는 데이터 없음)
4. **스토어 등록정보**: 짧은 설명, 자세한 설명, 아이콘(512×512), 그래픽 이미지(1024×500), 휴대폰 스크린샷 2장 이상

### 5. 비공개 테스트 (2023년 11월 13일 이후 만든 개인 계정은 필수)
1. **테스트 → 비공개 테스트**에 `bible-map-release.aab` 업로드
2. 테스터 12명 이상의 Gmail 등록 → 테스트 링크 공유 → 각자 참여 후 Play에서 설치
3. **12명 이상이 14일 연속** 참여 상태를 유지해야 합니다
4. 14일 후 **프로덕션 액세스 신청** → 승인되면 프로덕션 트랙으로 출시

### 업데이트할 때
`www/index.html`을 고치고 `package.json`의 `"version"`을 올린 뒤 push → 새 AAB를 Play Console에 업로드.
versionCode는 빌드 번호로 자동 증가합니다.

## 참고
- 아티팩트의 "질문하기" 탭은 Claude 안에서만 작동해 앱에서는 뺐습니다.
- 글꼴은 Google Fonts에서 불러옵니다. 인터넷이 없으면 기본 글꼴로 보이고 내용은 그대로 작동합니다.
- targetSdk 36(Android 16)으로 빌드되어 현재 Play 요구 사항을 충족합니다.
