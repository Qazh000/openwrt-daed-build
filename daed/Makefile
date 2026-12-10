
name: Build DAED for OpenWrt 25.12.6 x86_64

on:
  workflow_dispatch:
  push:
    paths:
      - "daed/**"
      - ".github/workflows/build-daed.yml"

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-24.04

    env:
      SDK_NAME: openwrt-sdk-25.12.6-x86-64_gcc-14.3.0_musl.Linux-x86_64.tar.zst
      SDK_SHA256: 1864152619092e781fa36a401960c8e9ae42d6a364c44ee5f0b197ca5f3c0fcc
      PACKAGES_FEED_COMMIT: 093d551675b1119a06ef224d419905e8d6b2af1a
      NODE_VERSION: 24.12.0
      PNPM_VERSION: 10.24.0

    steps:
      - name: Checkout package source
        uses: actions/checkout@v4

      - name: Install host build dependencies
        run: |
          sudo apt-get update
          sudo apt-get install -y \
            build-essential \
            clang \
            llvm \
            make \
            git \
            curl \
            wget \
            zstd \
            file \
            jq \
            python3 \
            rsync \
            unzip \
            xz-utils \
            ca-certificates

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 24.12.0

      - name: Install pnpm
        run: |
          npm install --global pnpm@10.24.0
          node --version
          pnpm --version

      - name: Download and verify OpenWrt SDK
        run: |
          set -eux

          SDK_URL="https://downloads.openwrt.org/releases/25.12.6/targets/x86/64/${SDK_NAME}"

          curl -fL "$SDK_URL" -o "$SDK_NAME"

          echo "${SDK_SHA256}  ${SDK_NAME}" | sha256sum -c -

          mkdir sdk
          tar --zstd -xf "$SDK_NAME" -C sdk --strip-components=1

      - name: Prepare OpenWrt feeds
        working-directory: sdk
        run: |
          set -eux

          cat > feeds.conf <<EOF
          src-git packages https://git.openwrt.org/feed/packages.git^${PACKAGES_FEED_COMMIT}
          EOF

          ./scripts/feeds update packages
          ./scripts/feeds install golang1.27

      - name: Prepare DAED package
        run: |
          set -eux

          test -f daed/Makefile
          test -f daed/files/daed.config
          test -f daed/files/daed.init

          mkdir -p sdk/package/daed
          cp -a daed/. sdk/package/daed/

      - name: Configure SDK
        working-directory: sdk
        run: |
          set -eux

          echo "CONFIG_PACKAGE_daed=m" >> .config
          make defconfig

          grep -E '^CONFIG_PACKAGE_daed=' .config

      - name: Build DAED APK
        working-directory: sdk
        env:
          FORCE_UNSAFE_CONFIGURE: "1"
        run: |
          set -eux

          make package/daed/compile V=s

          mkdir -p "$GITHUB_WORKSPACE/dist"

          find bin/packages -type f -name 'daed_*.apk' \
            -exec cp -v {} "$GITHUB_WORKSPACE/dist/" \;

          test -n "$(find "$GITHUB_WORKSPACE/dist" -type f -name '*.apk' -print -quit)"

      - name: Inspect APK
        run: |
          set -eux

          find dist -maxdepth 1 -type f -name '*.apk' -print
          sha256sum dist/*.apk

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: daed-openwrt-25.12.6-x86_64
          path: dist/*.apk
          if-no-files-found: error
          retention-days: 30

