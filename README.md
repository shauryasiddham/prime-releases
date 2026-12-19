# Prime releases

Builds of Prime for Apple silicon Macs. Prime updates itself from this repository: it reads
`latest.json`, downloads the parts listed there, checks each part's SHA-256, joins them into
`Prime-for-Mac.zip` and installs it when Prime restarts.

To install by hand, download the parts of the newest version in `versions/` and join them:

    cat Prime-for-Mac.zip.part* > Prime-for-Mac.zip

## Prime for Android

Install on the phone: open
https://github.com/shauryasiddham/prime-releases/raw/main/android/Prime.apk
in the phone's browser, download it, and allow installs when Android asks. After that Prime updates
itself from `android/latest.json` (the download is checked against its SHA-256).
