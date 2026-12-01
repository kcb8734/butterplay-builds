# ButterPlay 빌드 파일 (AAB)

**구글 플레이 콘솔 업로드용 AAB 단일 파일**

| 항목 | 값 |
|---|---|
| 파일 | `butterplay-1.0.165-166.aab` |
| 크기 | 58472211 bytes (약 55.8 MiB) |
| SHA-256 | `ceaf754db0e0df318cc15a9ad7dc33544c102c1e10c6fb60e0514abc651a8e9a` |
| 패키지 | `com.butterplay.music` |
| versionName | `1.0.165` |
| versionCode | `166` |
| 서명 인증서 SHA-256 | `ceb501256010e6f34bf234798e463d71e7cea7abe22a49fc4ad6357e8dd8fcdc` |

## 가장 빠른 방법 (로그인 불필요)

https://github.com/kcb8734/butterplay-builds/releases/download/v1.0.165/butterplay-1.0.165-166.aab

위 주소를 브라우저 주소창에 붙여넣으면 바로 내려받아집니다.

## git으로 받기

```bash
git clone https://github.com/kcb8734/butterplay-builds.git
cd butterplay-builds
```

## 무결성 확인

Windows (PowerShell):
```powershell
Get-FileHash .\butterplay-1.0.165-166.aab -Algorithm SHA256
```
Windows (명령 프롬프트):
```bat
certutil -hashfile butterplay-1.0.165-166.aab SHA256
```
macOS / Linux:
```bash
shasum -a 256 butterplay-1.0.165-166.aab
```

나온 값이 `ceaf754db0e0df318cc15a9ad7dc33544c102c1e10c6fb60e0514abc651a8e9a` 이면 정상입니다.

## 이번 버전에서 고친 것 (1.0.165)

**로그인이 임의의 계정이 아니라 본인 계정으로 연결됩니다.**

- 릴리스 빌드가 데모 백엔드로 흘러 모든 사용자에게 같은 가짜 계정
  (`butter.play@gmail.com` / `butter_play@kakao.com`)을 주던 경로를 막았습니다.
  이제 그런 빌드는 로그인을 거부하고 "최신 버전으로 업데이트"를 안내합니다.
- 앱을 켤 때마다 게스트 계정을 만들고 `profiles` 행을 **'버터러버'** 라는
  이름으로 자동 삽입하던 동작을 제거했습니다. 그 이름이 `songs.creator_name` 으로
  복사되어 본인이 고르지 않은 이름으로 곡이 게시되고 있었습니다.
  프로필 행은 이제 게시 시점에, 사용자가 실제 입력한 이름으로 만들어집니다.
- 이메일/비밀번호를 넘겨도 익명 세션이 먼저 성공해 반환되던 순서를 뒤집었습니다.
  자격증명이 실패하면 실패로 남습니다.

## 참고

- 이 저장소의 AAB 파일은 Git LFS 없이 일반 바이너리로 저장되어 있습니다.
  과거 LFS 방식은 LFS 객체가 원격에 온전히 올라가지 않아 clone 시 파일이 누락되는 문제가 있었습니다.
- APK(기기 설치용)는 이 저장소에 두지 않았습니다. 필요하면 별도로 요청해 주세요.
