# 用 GitHub Actions 一键生成真果鉴与红果鉴 Android APK

这个流程只构建 Android，一次手动运行生成两个独立的正式签名 APK，分别作为 Actions Artifacts 上传，保留 14 天；不创建 tag 或 GitHub Release。Android 正式签名密钥可以免费生成，自行安装 APK 不需要购买证书或注册 Google Play 开发者账号。

## 一、打包内容与覆盖升级

手动打包固定生成以下两个包，均使用小米 17 对应的 `arm64-v8a`、同一源码提交与构建号，以及仓库里已配置的正式签名密钥。

| 下载 ZIP | 内含 APK | Android 包名 |
| --- | --- | --- |
| `真果鉴.zip` | `zhenguojian-release.apk` | `com.guoapp.all` |
| `红果鉴.zip` | `hongguojian-release.apk` | `com.guoapp.phoenix` |

两者可在同一手机上分别安装。ZIP 名称用于区分包名；新版仍沿用上游“小果影视”应用名称和模块架构，不代表内置不同站源。若旧红果鉴与旧真果鉴使用不同的签名密钥，则本流程的同一正式证书不一定能覆盖两者。小米 17 搭载第五代骁龙 8 至尊版。参见[小米官方参数](https://www.mi.com/prod/xiaomi-17/specs)和 [Android ABI 文档](https://developer.android.com/ndk/guides/abis#arm64-v8a)。

新版小果影视默认不内置站源。安装后在 **我的 → 模块** 中按需添加有权使用且信任的模块。可选仓库变量 `MODULE_UPDATE_URL` 和 `MODULE_UPDATE_PUBLIC_KEY` 用于可信模块更新服务及其公开验签密钥。

覆盖升级要求原安装的包名与签名证书均匹配，且新 APK 的构建号不低于已安装的版本。请先导出备份。旧版到新版的数据迁移需要实机验证。

PR CI 自动构建两个内部测试 APK，在签名前校验包名、ABI、相同构建号及有效签名。两者必须同时通过才能作为正式构建依据。测试签名可能随构建变化，适合独立测试设备。

### 同步上游后再打包

需要更新时，从本仓库 `main` 新建同步分支，将要采用的 `Xanerix/guoapp:main` 提交合并到这个分支，向 `yuqiuqi/guoapp:main` 开 PR。审查应用代码、工作流、构建脚本及依赖，等 PR 的 **Build Android APK** 检查通过后再合并。确认冲突没有覆盖 fork 的 Android 工作流或本地改动。

手动打包只读取触发时的 `main` 提交。它会自动确认该提交通过 PR 合并，并核对该 PR 的 Android APK 检查在合并前已通过，测试过的源码与合并后的内容一致。如果 `main` 在测试后有更新，合并前先更新 PR 分支并等待新的检查。未合并的上游更新留待后续 PR。运行摘要会列出合并 PR、CI 运行和实际构建的提交。

## 二、免费生成正式签名密钥（只做一次）

在**自己的电脑**安装 JDK 17 或更新版本，确认 `keytool -help` 能运行。如果终端找不到 `keytool`，将 JDK 的 `bin` 目录加入 PATH，或使用它的完整路径。

已有相同应用的签名密钥时，应继续使用原密钥，不要重新生成。下面目录均在项目仓库之外，避免误提交密钥。

### Windows PowerShell

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\guoapp-signing" | Out-Null
keytool -genkeypair -v -storetype JKS -keystore "$env:USERPROFILE\guoapp-signing\guoapp-release.jks" -alias guoapp -keyalg RSA -keysize 3072 -validity 10000
```

### macOS / Linux

```bash
mkdir -p "$HOME/guoapp-signing"
chmod 700 "$HOME/guoapp-signing"
keytool -genkeypair -v -storetype JKS -keystore "$HOME/guoapp-signing/guoapp-release.jks" -alias guoapp -keyalg RSA -keysize 3072 -validity 10000
chmod 600 "$HOME/guoapp-signing/guoapp-release.jks"
```

按提示完成：

1. 输入签名文件密码，至少 6 个字符，建议使用密码管理器生成的强密码；终端不显示输入字符是正常现象。
2. 填写证书的姓名/组织/地区等信息。证书信息可以被安装包使用者查看，不要填不希望公开的个人信息。
3. 确认信息。若提示输入 `guoapp` 的密钥密码，可以直接回车使用与签名文件相同的密码，也可以设置另一密码。
4. 最后得到 `guoapp-release.jks`，密钥别名是 `guoapp`。

若目标文件已存在，先确认是否为要保留的原密钥，不要覆盖或删除。将 `.jks`、别名和密码分别妥善备份；丢失密钥通常无法再给相同应用提供兼容的覆盖更新。不要把它们提交到 Git、放进 Issue/PR 或发送到聊天。

## 三、生成 Base64 文件并读取证书指纹

Base64 只是编码，**不是加密**。生成的文本文件和 `.jks` 一样需要保密。

### Windows PowerShell

```powershell
[IO.File]::WriteAllText("$env:USERPROFILE\guoapp-signing\keystore-base64.txt", [Convert]::ToBase64String([IO.File]::ReadAllBytes("$env:USERPROFILE\guoapp-signing\guoapp-release.jks")))
keytool -list -v -keystore "$env:USERPROFILE\guoapp-signing\guoapp-release.jks" -alias guoapp
```

### macOS / Linux

```bash
umask 077
base64 < "$HOME/guoapp-signing/guoapp-release.jks" | tr -d '\r\n' > "$HOME/guoapp-signing/keystore-base64.txt"
keytool -list -v -keystore "$HOME/guoapp-signing/guoapp-release.jks" -alias guoapp
```

输入签名文件密码，在输出中找到证书指纹的 `SHA256:` 一行。保留该行冒号后的完整指纹，填写时可保留各字节间的冒号；不要误用 SHA-1 指纹，也不要把整份证书输出填进去。证书指纹是公开校验信息，不是私钥。

## 四、配置 GitHub 仓库

打开**你自己的仓库**，例如 `yuqiuqi/guoapp`，进入 **Settings → Secrets and variables → Actions**。

在 **Secrets → New repository secret** 中分别创建：

| 名称 | 要填写的值 |
|---|---|
| `ANDROID_KEYSTORE_BASE64` | 本机 `keystore-base64.txt` 的完整内容；不要上传文件路径 |
| `ANDROID_KEYSTORE_PASSWORD` | 第二节输入的签名文件密码 |
| `ANDROID_KEY_ALIAS` | `guoapp`，或你实际生成密钥时指定的别名 |
| `ANDROID_KEY_PASSWORD` | 密钥密码；生成时回车复用密码则与签名文件密码相同 |

切换到 **Variables → New repository variable**，创建：

| 名称 | 要填写的值 |
|---|---|
| `ANDROID_CERT_SHA256` | 第三节读取的完整 SHA-256 指纹 |

以上是 **Repository secrets / variables**，不要误建成某个 Environment 专用的配置；该工作流没有绑定 GitHub Environment。只有仓库管理者能设置这些内容。若仓库已有以上配置且用于同一应用的正式更新，应保留并复用。

配置后可删除不再需要的本地 `keystore-base64.txt`，保留 `.jks` 和密码的可靠备份。GitHub Secrets 不提供取回明文值的功能，不能代替你的密钥备份。

## 五、运行 Actions

1. 打开仓库 **Actions → Build Android APK → Run workflow**。
2. 保持分支为 `main`，点击运行。无需填写包名、架构、签名、SHA 或模块。
3. 运行成功后，在 **Artifacts** 分别下载 `真果鉴` 和 `红果鉴`（GitHub 下载为两个 ZIP），各自解压得到一个对应的正式 APK。两个 APK 均完成校验后才上传正式产物；随后清理本次运行的临时签名输入。
4. 运行摘要会显示 APK 的包名、实际 ABI、构建号、签名证书 SHA-256 及 APK SHA-256。首次构建需要下载 Flutter、Android SDK、NDK 和项目依赖。

编译或签名失败时，已上传的临时签名输入最多保留一天。如果重试时输入已过期，从 **Run workflow** 开始一次新的运行。

若正式包已上传，只有 `release_cleanup` 失败，选择 **Re-run failed jobs** 即可重试清理。

PR 的测试产物 `android-dual-apk-ci` 包含两个测试签名 APK，可从 PR 的 **Checks → Build Android APK** 下载。手动正式打包不保留该测试产物。来自 fork 的 PR 可能需要仓库维护者批准 CI 运行。

## 六、在 Android 手机上安装与更新

1. 将解压出的 `.apk` 下载或传到手机，用文件管理器打开。
2. 系统提示时，允许**当前用于打开 APK 的浏览器或文件管理器**“安装未知应用”，再确认安装。安装完成后可关闭该来源的权限。
3. 正常更新使用相同应用包名、相同签名的新版 APK 覆盖安装，并保持构建号递增。旧版到新版的站源及数据迁移需另外验证。

常见提示：

- **与现有应用签名不一致 / 安装包冲突：**可能混用了测试签名、他人发布签名或不同密钥。优先找回原签名。必须卸载重装时，先从应用导出备份；卸载会清除应用数据，也可能清除应用专属下载文件。
- **不支持该设备 / NO_MATCHING_ABIS：**此流程固定为 ARM64，适用于 `arm64-v8a` 设备。
- **版本较低：**Android 通常拒绝低构建号覆盖高构建号，构建新版本时同步提高 `pubspec.yaml` 的版本号和 `+` 后构建号。
- **正式构建缺少 Secret：**按第四节核对名称、Repository 范围与密码；不要把秘密贴进日志求助。
- **证书指纹不一致：**核对是否把另一把密钥的指纹填入变量，或误填 SHA-1。

## 签名文件的处理范围

编译和 PR CI 使用测试签名，均不读取 Actions Secrets。手动运行在独立的 GitHub 托管任务中下载本次运行的 APK，先核验两个输入 APK，再用 Android SDK 的 `apksigner` 分别签名。签名任务不检出项目代码、不使用构建缓存，也不运行项目脚本；临时密钥在签名步骤结束时清理。正式包上传成功后，单独的清理任务使用 Actions 写权限删除本次运行的临时签名输入。

两个正式产物都必须通过各自包名、ABI、相同构建号、签名有效性和 `ANDROID_CERT_SHA256` 核验后，才分别上传。缺少原密钥、指纹或合格的 PR CI 时，正式流程会失败。
