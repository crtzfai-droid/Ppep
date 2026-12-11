name: Build Nector
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: macos-15-intel
    steps:
      - uses: actions/checkout@v7
      - name: Put files into folders
        run: |
          if [ -f Nector_iOS.zip ]; then unzip -o Nector_iOS.zip -x '.github/*'; fi
          ICONS=Nector/Assets.xcassets/AppIcon.appiconset
          mkdir -p "$ICONS"
          for f in NectorApp.swift Models.swift Views.swift TerminalView.swift lessons.json questions.json terminal.html; do
            if [ -f "$f" ]; then mv "$f" Nector/; fi
            if [ ! -f "Nector/$f" ]; then echo "::error::Missing file: $f"; exit 1; fi
          done
          if [ -f icon.png ]; then mv icon.png "$ICONS/"; fi
          if [ ! -f "$ICONS/icon.png" ]; then echo "::error::Missing file: icon.png"; exit 1; fi
          echo '{"info":{"author":"xcode","version":1}}' > Nector/Assets.xcassets/Contents.json
          echo '{"images":[{"filename":"icon.png","idiom":"universal","platform":"ios","size":"1024x1024"}],"info":{"author":"xcode","version":1}}' > "$ICONS/Contents.json"
          cat > project.yml <<'END'
          name: Nector
          options:
            deploymentTarget:
              iOS: "16.0"
          targets:
            Nector:
              type: application
              platform: iOS
              sources: [Nector]
              settings:
                base:
                  PRODUCT_BUNDLE_IDENTIFIER: com.example.nector
                  GENERATE_INFOPLIST_FILE: YES
                  INFOPLIST_KEY_CFBundleDisplayName: Nector
                  INFOPLIST_KEY_UILaunchScreen_Generation: YES
                  INFOPLIST_KEY_UISupportedInterfaceOrientations_iPhone: UIInterfaceOrientationPortrait
                  ASSETCATALOG_COMPILER_APPICON_NAME: AppIcon
                  TARGETED_DEVICE_FAMILY: "1"
                  MARKETING_VERSION: "1.1"
                  CURRENT_PROJECT_VERSION: "2"
                  SWIFT_VERSION: "5.0"
          END
      - run: brew install xcodegen
      - run: xcodegen generate
      - run: xcodebuild -project Nector.xcodeproj -scheme Nector -configuration Release -sdk iphoneos -destination 'generic/platform=iOS' -derivedDataPath build CODE_SIGNING_ALLOWED=NO build
      - name: Package IPA
        run: |
          mkdir Payload
          cp -R build/Build/Products/Release-iphoneos/Nector.app Payload/
          zip -qry Nector.ipa Payload
      - uses: actions/upload-artifact@v7
        with:
          name: Nector-ipa
          path: Nector.ipa
