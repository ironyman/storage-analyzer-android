# Privacy Policy: Storage Analyzer

Effective date: December 4, 2026

This policy covers the Android app **Storage Analyzer** (package `com.storageanalyzer`).

## Summary

Storage Analyzer does not collect, store, share or sell any personal data. The app has no internet permission, so
nothing it reads on your phone can leave your phone through it. There are no ads, no analytics, no crash reporting
and no account.

## What the app reads, and why

Everything below is read and processed only on your device, and only to provide the app's features.

| Access | Why | Required? |
|---|---|---|
| All files access (`MANAGE_EXTERNAL_STORAGE`) | To measure how much space each folder and file uses, to find leftovers and junk files, and to browse, copy, move, compress and delete files you choose. | Yes, for scanning and cleaning |
| Installed apps (`QUERY_ALL_PACKAGES`) | To list your apps with their sizes in the storage summary and the app uninstaller, and to recognize folders left behind by apps you've uninstalled. | Yes |
| Usage access (`PACKAGE_USAGE_STATS`) | To show each app's real storage use (data and cache) and when you last opened it. | Optional |
| Uninstall apps (`REQUEST_DELETE_PACKAGES`) | To start Android's uninstall dialog for the apps you select. | Only when you uninstall |
| Accessibility service | To tap the confirm button on Android's uninstall dialog for you during a bulk uninstall you started. It is off by default, acts only while that uninstall is running, and does not read or record any other screen content. | Optional, off by default |
| Install apps (`REQUEST_INSTALL_PACKAGES`) | To open an APK file you tap in the file browser with Android's installer. | Only when you open an APK |
| Fingerprint | To unlock the app or hidden files if you turn on the app lock. Fingerprint data stays with Android; the app never sees it. | Optional |
| Notifications | To show progress of long file operations. | Optional |
| Connected storage (Android's folder picker) | When you add a cloud account (for example Google Drive, OneDrive or Dropbox), the app measures only the folder you grant through Android's system picker, using the provider app already on your phone. The app never sees your account password. | Optional |
| Root access | Only if you turn it on, to browse and measure system folders. | Optional, off by default |

Scan results, settings and the home screen widget's last scan are stored only in the app's private storage on your
device. They are removed when you clear the app's data or uninstall it.

## Deleting files

The app deletes files and folders only when you confirm it. Deleted files are removed from your device; the app
does not keep a copy and does not send them anywhere.

## Sharing with third parties

None. The app contains no third-party advertising, analytics or tracking libraries, and it cannot connect to the
internet.

## Children

The app is not directed at children under 13 and collects no data from anyone.

## Changes

If this policy changes, the new version will be published here with a new effective date.

## Contact

Questions about this policy: open an issue at https://github.com/ironyman/storage-analyzer-android/issues
