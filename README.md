**English** | [中文](README.zh-CN.md)

# News Clipper

Save the Apple News article you're reading as a PDF, Markdown or plain-text file: just the headline, the text and the pictures, without promotions, related-story links or copyright notices. It lives in the menu bar; press ⌃⌥S to export.

This repository holds only the installer and the update feed, not the source code.

## Requirements

- A Mac with Apple silicon (M-series)
- macOS 14 Sonoma or later

## Install

1. Download the latest installer: [NewsClipper.dmg](https://github.com/jeffchuwa/news-clipper/releases/latest/download/NewsClipper.dmg)
2. Open the DMG and drag **News Clipper** to **Applications**.
3. Open News Clipper from Applications. macOS asks once whether to open an app downloaded from the internet: click **Open**. The app is signed with a Developer ID and notarized by Apple.
4. Grant two permissions in **System Settings › Privacy & Security**:
   - **Accessibility**, to read the article in the News window.
   - **Full Disk Access**, to read the article's structure and pictures from News's cache. Click **+** and choose **Applications › News Clipper**.
5. Quit News Clipper from its menu-bar icon and open it again. When the menu shows no ⚠︎ items, it's ready.

## Use

Open an article in Apple News and press **⌃⌥S**, or choose **Export Current News Article** from the menu-bar icon. Files are saved in a folder for each year.

The menu-bar icon also lets you choose:

- **Format**: PDF, Markdown or plain text
- **Folder**: where exported articles are saved
- **Language / 语言**: English or Chinese. By default the app follows your Mac's language.

## Updates

News Clipper checks for updates once a day, or choose **Check for Updates…** from the menu-bar icon. When a new version is available, click **Install Update**: it is downloaded, verified, installed and relaunched automatically.

## Privacy

Articles are read and saved on your Mac. The only time News Clipper goes online is the daily update check here on GitHub.
