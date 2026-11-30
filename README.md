# 小猫 App（安卓版）

小猫 AI 个人助手，独立引擎，界面简洁，浅/深两个主题。

## 最快用上 App 的办法（1 分钟，不用等 APK）
1. 手机 Chrome 打开小猫 App
2. 右上角三个点 → 添加到主屏幕
3. 桌面出现小猫图标，点开就是 App，全屏、无浏览器框
4. iPad 同样：Safari → 分享 → 添加到主屏幕

## 真正的 APK 安装包（这个文件夹就是工程）
- 用 Capacitor 把小猫的网页包成安卓 App
- 需要电脑上有 Node.js + Android Studio，运行：
  ```
  npm install
  npx cap add android
  npx cap sync
  npx cap open android
  ```
  然后在 Android Studio 里点 Build → Build APK，生成 app-debug.apk，拷到手机安装。
- 本文件夹已包含 capacitor.config.json、manifest、图标占位和安装说明，App 名字：小猫，包名：com.taylor.xiaomao

## 注意
- 小猫的聊天、记忆、驯化规则都存在 App 自己的服务器上，APK 只是个壳，换手机登录同一个账号就能接着用。
- Windows 终端在 xiaomao-app.zip 里，iPad 终端用 Safari 添加到主屏幕。
