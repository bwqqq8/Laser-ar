name: Build APK
on:
  push:
  workflow_dispatch:
permissions:
  contents: write
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - name: Zip ac
        run: |
          mkdir extracted
          unzip -q ./*.zip -d extracted
          INDEX=$(find extracted -name index.html | awk '{print length, $0}' | sort -n | head -1 | cut -d' ' -f2-)
          if [ -z "$INDEX" ]; then
            echo "index.html bulunamadi"
            exit 1
          fi
          mkdir www
          cp -r "$(dirname "$INDEX")"/. www/
      - name: Android projesi olustur
        run: |
          npm init -y
          npm i @capacitor/core@6 @capacitor/cli@6 @capacitor/android@6
          npx cap init "Laser AR" com.laserar.game --web-dir www
          npx cap add android
          sed -i 's#<uses-permission android:name="android.permission.INTERNET" />#&\n<uses-permission android:name="android.permission.CAMERA" />\n<uses-permission android:name="android.permission.RECORD_AUDIO" />#' android/app/src/main/AndroidManifest.xml
          npx cap sync android
      - name: APK derle
        run: cd android && chmod +x gradlew && ./gradlew assembleDebug
      - name: Yayinla
        env:
          GH_TOKEN: ${{ github.token }}
        run: gh release create "v${{ github.run_number }}" android/app/build/outputs/apk/debug/app-debug.apk --title "APK ${{ github.run_number }}" --notes "Debug APK"
