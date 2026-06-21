# YT-DLP-KALI
runs-on: ubuntu-latest container:   image: kalilinux/kali-rolling
on:
workflow_dispatch:

permissions:
contents: write

env:
QT_QPA_PLATFORM: offscreen

jobs:
build-kali:
name: build-kali
runs-on: ubuntu-latest

```
container:
  image: kalilinux/kali-rolling

steps:
  - name: Install Kali base packages
    run: |
      apt-get update
      apt-get install -y \
        git \
        ca-certificates \
        python3 \
        python3-pip \
        python3-venv \
        build-essential \
        binutils \
        zip \
        file \
        libgl1 \
        libegl1 \
        libxkbcommon-x11-0 \
        libxcb-cursor0 \
        libxcb-xinerama0

  - uses: actions/checkout@v4

  - name: Create Python virtual environment
    run: |
      python3 -m venv .venv
      .venv/bin/python -m pip install --upgrade pip setuptools wheel

  - name: Install Python dependencies
    run: |
      .venv/bin/pip install -r requirements.txt
      .venv/bin/pip install -U pyinstaller

  - name: Set version
    working-directory: ./app
    shell: bash
    run: |
      current_date=$(date +%Y.%m.%d)
      version="${current_date}.${GITHUB_RUN_NUMBER}"
      sed -i "s/^__version__.*/__version__ = \"$version\"/" ./app.py
      echo "TAG_NAME=$version" >> $GITHUB_ENV

  - name: Build Kali application
    working-directory: ./app
    shell: bash
    run: |
      ../.venv/bin/pyinstaller \
        --name=yt-dlp-gui-kali \
        --clean \
        -y \
        app.py \
        --add-data "config.toml:." \
        --add-data "assets:assets" \
        --noconsole

      zip -r yt-dlp-gui-kali-x86_64.zip dist/

  - uses: softprops/action-gh-release@v2
    with:
      tag_name: ${{ env.TAG_NAME }}
      generate_release_notes: true
      draft: false
      prerelease: false
      files: |
        ./app/yt-dlp-gui-kali-x86_64.zip
``




Key fixes from original:

sed -i "s/^__version__.*/__version__ = \"$version\"/" ./app.py

was broken because $version did not exist yet. I fixed it with:

version="${current_date}.${GITHUB_RUN_NUMBER}"

Also, for Kali/Linux, PyInstaller data paths use : instead of Windows ;:

--add-data "config.toml:."
--add-data "assets:assets"

And the Windows-only PyInstaller wheel is removed. This will build a Kali-compatible Linux zip release artifact


E,N,J.O.Y\.
