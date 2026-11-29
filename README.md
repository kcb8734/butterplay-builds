# ButterPlay 빌드 파일 (AAB)

**구글 플레이 콘솔 업로드용 AAB 단일 파일**

| 항목 | 값 |
|---|---|
| 파일 | `butterplay-1.0.163-164.aab` |
| 크기 | 57,939,766 bytes (약 55.3 MiB) |
| SHA-256 | `ccdc2751c661348853b40f5ee562f3808c493a8682d93d0230416f2724fcc62f` |
| 패키지 | `com.butterplay.music` |
| versionName | `1.0.163` |
| versionCode | `164` |
| 서명 인증서 SHA-256 | `ceb501256010e6f34bf234798e463d71e7cea7abe22a49fc4ad6357e8dd8fcdc` |

## 가장 빠른 방법 (로그인 불필요)

https://github.com/kcb8734/butterplay-builds/releases/download/v1.0.163/butterplay-1.0.163-164.aab

위 주소를 브라우저 주소창에 붙여넣으면 바로 내려받아집니다.

## git으로 받기

```bash
git clone https://github.com/kcb8734/butterplay-builds.git
cd butterplay-builds
```

## 무결성 확인

Windows (PowerShell):
```powershell
Get-FileHash .\butterplay-1.0.163-164.aab -Algorithm SHA256
```
macOS / Linux:
```bash
shasum -a 256 butterplay-1.0.163-164.aab
```

나온 값이 `ccdc2751c661348853b40f5ee562f3808c493a8682d93d0230416f2724fcc62f` 이면 정상입니다.

## 참고

- 이 저장소의 AAB 파일은 Git LFS 없이 일반 바이너리로 저장되어 있습니다.
  과거 LFS 방식은 LFS 객체가 원격에 온전히 올라가지 않아 clone 시 파일이 누락되는 문제가 있었습니다.
- APK(기기 설치용)는 이 저장소에 두지 않았습니다. 필요하면 별도로 요청해 주세요.
