# 云电脑打 APK（不用本地 Android Studio）

## 办法：GitHub Actions 免费云构建
1. 在 GitHub 新建一个仓库，把这个文件夹传上去
2. 点 Actions → Build XiaoMao APK → Run workflow
3. 等几分钟，构建完在 Artifacts 里下载 xiaomao-debug.apk
4. 拷到手机安装，就是真正的安卓 App

## 为什么不用这台云电脑直接打
这台云电脑是 Linux，没有 Java、没有 Android SDK，内存只有 7.7G 且已用 7.3G，
装 Android Studio / SDK 要几 G，还要跑 Gradle，很容易内存不足失败。
GitHub Actions 的云电脑是专门用来构建的，免费额度每月 2000 分钟，够用。

## 本地打（有 Android Studio 时）
npx cap add android
npx cap sync android
在 Android Studio 里 Build → Build APK
