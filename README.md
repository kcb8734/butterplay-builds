# ButterPlay — build artifacts

Grab the newest bundle from the list below. Files are plain Git objects (no Git
LFS), so a normal clone or the GitHub web download both give you the whole file.

| File | Version | Version code | Size |
|---|---|---|---|
| `butterplay-1.0.166-167.aab` | 1.0.166 | 167 | 55.8 MB |

## What changed in 1.0.166

* **Album art no longer disappears.** A cover that R2 refused is now written to
  Supabase Storage instead of being dropped, so the image a creator picks is the
  image the row carries. If both stores fail the success dialog says so.
* **The creator name comes from the signed-in account.** The upload form no
  longer starts with `버터러버` filled in; it is seeded from your nickname as soon
  as the profile loads, including when that happens after the form opens.

## Verify

```sh
sha256sum -c SHA256SUMS.txt
```

## Install for closed testing

Upload the `.aab` to Play Console (테스트 → 비공개 테스트 → 새 버전 만들기).
Play re-signs the bundle with its own key, so this file is **not** installable on
a device directly — that is expected, and it is also why a sideloaded APK and a
Play install cannot replace one another.
