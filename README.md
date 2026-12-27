name: Build FrameGen A13
on:
  workflow_dispatch:
  push:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          repository: TheTrueOneAbove/Test-frame-gen
          ref: 6a406a69f1411d2a08abae7c448003d832a0b430
      - name: Patch for Android 13 and Snapdragon 8+ Gen 1
        run: |
          cat > patch.py <<'PY'
          def sub(path, old, new):
              s = open(path, encoding="utf-8").read()
              assert s.count(old) == 1, (path, old)
              open(path, "w", encoding="utf-8").write(s.replace(old, new))
          J = "app/src/main/java/io/github/thetrueoneabove/framegen/"
          sub("app/build.gradle.kts", "minSdk = 34", "minSdk = 33")
          # Android 13 has no single-app capture, so only Shizuku mode works
          sub(J + "MainActivity.java",
              '        snack("Choose “A single app” and pick " + prefs.targetLabel());',
              '        if (android.os.Build.VERSION.SDK_INT < 34) {\n'
              '            snack("Android 13: switch to Shizuku mode");\n'
              '            return;\n'
              '        }\n'
              '        snack("Choose “A single app” and pick " + prefs.targetLabel());')
          # Adreno 730 device-lost fix attempt: use the normal GPU queue
          sub("app/src/main/cpp/engine/vkctx.cpp",
              "const float priority = wantLowPriority ? 0.0F : 1.0F;",
              "wantLowPriority = false;\n    const float priority = 1.0F;")
          PY
          python3 patch.py
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 17 }

      - run: yes | $ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager "ndk;28.2.13676358" "cmake;3.22.1" >/dev/null
      - run: bash gradlew assemblePhoneRelease
      - uses: actions/upload-artifact@v4
        with:
          name: FrameGen-A13-fix
          path: app/build/outputs/apk/phone/release/*.apk
