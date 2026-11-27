# GitHub Actions 云端 3 分钟一键打出 APK 指引

你不需要在电脑上安装任何 SDK、JDK 或 Android Studio，只要有一个 GitHub 账号即可。

### 步骤 1：新建仓库
1. 打开 [GitHub](https://github.com/) 登录你的账号。
2. 点击右上角 **`+`** -> **`New repository`**。
3. 输入仓库名（例如 `latte-radio`），选择 **Public** 或 **Private** 均可。
4. 点击最下方的 **`Create repository`**。

### 步骤 2：上传代码
1. 把下载好的 `LatteRadio_Cloud_Build.zip` 解压到电脑。
2. 打开刚才创建好的 GitHub 仓库主页。
3. 点击页面中间或上方的 **`uploading an existing file`**（上传现有文件）。
4. **将解压出来的所有文件夹和文件（包括 `.github` 隐藏文件夹、`app` 文件夹、`build.gradle` 等）直接拖入网页中**。
5. 拖入完成后，页面下方点击绿色的 **`Commit changes`** 提交。

### 步骤 3：自动编译与下载 APK
1. 提交后，点击仓库顶部的 **`Actions`** 选项卡。
2. 你会看到一个名为 **`Build Car Radio APK`** 的自动化任务正在运行（黄色小圈旋转）。
3. 稍等 2~3 分钟，圈圈变成绿色对勾 ✔️ 即表示打包成功。
4. 点击该次构建记录进入详情页，滚动到最下方 **`Artifacts`**（产物列表）。
5. 点击 **`LatteRadio-Car-Release`** 即可直接下载包含 APK 的压缩包！
6. 解压出来的就是可以直接装在安卓机/车机上的 `app-debug.apk`。
