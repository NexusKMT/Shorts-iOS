# Shorts iOS

Minimal `WKWebView` wrapper for `https://www.youtube.com/`.

Target: iPad 5 (2017) on iPadOS 16. On that device `WKWebView`'s default
`.recommended` content mode loads the desktop YouTube site. This project does
not try to reproduce that result on other devices.

## What it does

- One `WKWebView`, one URL.
- Default `WKWebView` configuration: no proxy, no custom user agent, no
  `preferredContentMode`, no JavaScript/CSS injection, no navigation rewriting,
  no share extension.
- All four orientations; no portrait lock.

## What it does not do

- No iPhone or iPad mini tuning.
- No App Store distribution.

## Build

```sh
brew install xcodegen
cd ios
xcodegen generate
xcodebuild -project Shorts.xcodeproj -scheme Shorts \
  -configuration Release -sdk iphoneos \
  -derivedDataPath build \
  CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO CODE_SIGN_IDENTITY="" build
```

Package the unsigned app for TrollStore:

```sh
cd ios
mkdir -p build/ipa/Payload
cp -R build/Build/Products/Release-iphoneos/Shorts.app build/ipa/Payload/
(cd build/ipa && zip -qry ../../../Shorts.ipa Payload)
```
