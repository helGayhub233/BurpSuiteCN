<h1 align="center">BurpSuiteCN 汉化启动器</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Java-17+-orange.svg" alt="技术栈" height="20"/>
  <img src="https://img.shields.io/badge/Burp-2026.x-purple.svg" alt="支持版本" height="20"/>
  <img src="https://visitor-badge.laobi.icu/badge?page_id=helGayhub233.BurpSuiteCN" alt="访问次数" height="20"/>
  <a href="https://github.com/helGayhub233/BurpSuiteCN/releases"><img src="https://img.shields.io/github/downloads/helGayhub233/BurpSuiteCN/total" alt="下载次数" height="20"/></a>
</p>

<table>
  <tr>
    <td><img src="images/demo-1.png" width="100%" alt="Burp Suite 启动页面"/></td>
    <td><img src="images/demo-2.png" width="100%" alt="Burp Suite 程序界面"/></td>
  </tr>
  <tr>
    <td align="center">适配版本（v2026.12）</td>
    <td align="center">从繁到简，从能用到好用</td>
  </tr>
</table>

## 快速开始

1. 下载 `burpsuiteloader.jar` 并放置到本地固定目录（例如 Burp Suite 安装目录）。
2. 找到或新建 Burp Suite 的 `user.vmoptions` 文件（官方推荐方式，升级 Burp 时不会被覆盖）：
   - **Windows**：`C:\Program Files\BurpSuite\user.vmoptions`
   - **Linux**：`/opt/BurpSuite/user.vmoptions`
   - **macOS**：`/Applications/Burp Suite.app/Contents/user.vmoptions`
3. 在 `user.vmoptions` 中追加一行配置（将路径替换为实际位置，路径不要加引号）：

```properties
-javaagent:/你的实际路径/burpsuiteloader.jar=loader,chs

# 若文件放在同级目录，直接写相对路径即可
-javaagent:burpsuiteloader.jar=loader,chs
```

4. 保存后直接双击 Burp Suite 应用图标正常启动即可生效。

## 注意事项

macOS 用户如遇到应用提示文件损坏，请在终端执行：

```bash
sudo xattr -cr /Applications/Burp\ Suite.app
```

## 免责声明

本项目仅供学习交流使用，请支持正版软件。
