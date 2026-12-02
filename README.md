# ButterPlay — build artifacts

Grab the newest bundle from the list below. Files are plain Git objects (no Git
LFS), so a normal clone or the GitHub web download both give you the whole file.

| File | Version | Version code | Size |
|---|---|---|---|
| `butterplay-1.0.168-169.aab` | 1.0.168 | 169 | 55.8 MB |

## What changed in 1.0.168

This build carries all three fixes reported so far. The first two shipped once
before as 1.0.166; they are included here as well, so this one bundle is enough.

* **영상음악이 내 음악에서 사라지던 문제.** 내 음악 listed a song only when the
  row's `creator_id` matched the *currently signed-in session*. `songs.creator_id`
  is written from whichever session inserted the row, and the app mints an
  anonymous session at every cold start, so one person's catalogue is spread over
  several uuids while `songs.creator_name` reads the same on each. Measured on the
  live catalogue: 파이로's 30 rows split 27 / 2 / 1 across three accounts, and the
  only two music videos were in the two smaller ones — which is why it looked
  like a video-only bug. Listing now follows the *person*
  (`LibraryProvider.ownsCloudSong`), reusing the alias grouping that already
  drives avatars and the follow state. The write gate stays strict on purpose:
  deleting or editing a row published under another sign-in is refused by the
  server (`auth.uid() = creator_id`), so the app now says so rather than
  pretending the delete worked.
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

Expected:

```
b1c6c006d25c4325fa2b838cd12a73c43c149b30bca1d13d20ab464996f19290  butterplay-1.0.168-169.aab
```

## Install for closed testing

Upload the `.aab` to Play Console (테스트 → 비공개 테스트 → 새 버전 만들기).
Play re-signs the bundle with its own key, so this file is **not** installable on
a device directly — that is expected, and it is also why a sideloaded APK and a
Play install cannot replace one another.

versionCode 169 is unchanged in content from 168 but carries a higher code,
because 168 was uploaded twice by mistake and Play has already consumed it. Play
refuses a versionCode it has seen before, so re-uploading 168 would be rejected.
