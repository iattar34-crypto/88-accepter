# 88-accepter
name: Build 88 Accepter APK

on:
  workflow_dispatch:
  push:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Install Android SDK
        run: |
          yes | "$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager" --licenses
          "$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager" "platforms;android-35" "build-tools;35.0.0"

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Extract project ZIP
        run: |
          unzip -q 88_Accepter_Mobile_Build.zip -d extracted

      - name: Build APK
        run: gradle -p extracted/88_accepter_project assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: 88-Accepter-APK
          path: extracted/88_accepter_project/app/build/outputs/apk/debug/app-debug.apk
