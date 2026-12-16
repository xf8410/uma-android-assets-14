# uma-android-assets-14

Android CDN assetbundle archive group 14.

Raw UnityFS bundles are packed into <=1.45 GiB tar volumes and attached to the `assets-v1` Release.
Each volume ships `vol-*.json` mapping logical manifest names to CDN hashes; files live under `bundles/<xx>/<hash>`.
See xf8410/uma-offline `ci/android/ARCHIVE_PLAN.json` for the full volume map.
