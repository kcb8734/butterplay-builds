# ButterPlay 빌드 산출물

`com.butterplay.music` · versionCode **164** · versionName **1.0.163**

## 왜 이 저장소가 있나

Release 페이지에서 파일을 받으려면 브라우저 다운로드가 필요한데, 일부 환경(미리보기 패널의 iframe)에서는
브라우저가 다운로드 자체를 차단합니다. **`git clone`은 그 차단의 영향을 받지 않습니다.**
그래서 산출물을 Git 저장소에 직접 담았습니다. `.aab` / `.apk`는 Git LFS로 저장됩니다.

## 받는 방법

```bash
git clone https://github.com/kcb8734/butterplay-builds.git
cd butterplay-builds
```

LFS 파일이 자동으로 내려받아집니다. 만약 파일이 130바이트 정도의 작은 텍스트라면 LFS 실패이니:

```bash
git lfs install
git lfs pull
```

## 파일

| 파일 | 용도 | 크기 |
|---|---|---|
| `butterplay-1.0.163-164.aab` | **플레이 콘솔 업로드 전용** | 57,939,766 B |
| `SHA256SUMS.txt` | 무결성 확인 | 374 B |
| `읽어보세요.txt` | 용도 안내 (한글) | 3,227 B |

**AAB는 휴대폰에 설치하는 파일이 아닙니다.** 플레이 콘솔이 기기용 APK로 잘라서 배포합니다.
APK 3종은 소스 저장소의 Release에서 받으시거나, 아래 주소에서 직접 받으세요.

## 무결성 확인

```
ccdc2751c661348853b40f5ee562f3808c493a8682d93d0230416f2724fcc62f  butterplay-1.0.163-164.aab
```

```bash
# macOS / Linux
shasum -a 256 butterplay-1.0.163-164.aab

# Windows PowerShell
Get-FileHash butterplay-1.0.163-164.aab -Algorithm SHA256
```

## 검증 완료

- `bundletool validate` 통과 (플레이 콘솔이 받아들이는 형식)
- 플레이 업로드 정책 검사 전 항목 `ok`
- 패키지 `com.butterplay.music` · targetSdk 36 · minSdk 24 · debuggable false · ABI 3종

## 알려진 제약

AdMob이 아직 Google 샘플 ID입니다(`ca-app-pub-3940256099942544~3347511713`).
비공개 테스트 단계에서는 정상이며, 프로덕션 승인 후 실제 ID로 교체해 재빌드하면 됩니다.
