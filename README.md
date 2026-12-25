# 熊喵喵游戏厅（小米手环10十合一游戏）

Vela 快应用，适配小米手环 10 的 212×520 胶囊屏（designWidth=212，布局单位与物理像素 1:1）。

- 包名：com.xiongmaomiao.games10
- 版本：1.0.0 (versionCode 1)
- 图标：Python PIL 程序化自绘（脚本 ../tools/draw_icon.py），512×512

## 十个游戏
2048、贪吃蛇、扫雷（5×6，5雷）、记忆翻牌（4×4）、打地鼠（30秒）、反应力测试、猜数字（1~100）、骰子对决（vs熊喵喵）、井字棋（vs AI）、颜色记忆（Simon）。

## 构建
```bash
npm install
npm run build    # 调试包 dist/*.debug.*.rpk
npm run release  # 签名发布包 dist/*.release.*.rpk（需 sign/release/ 证书）
```

## 安装到手环
用 AstroBox 连接小米手环 10，导入 release 的 .rpk 安装。若提示签名冲突，先卸载旧版本再装。

## 模拟器验证
aiot-toolkit 自带 Linux 模拟器：`aiot initEmulatorEnv` 下载镜像后创建 xiaomi_band_10 skin（212×520）的 VVD，无窗口模式启动，用 adb push + `pm install` + `am start com.xiongmaomiao.games10` 运行，`adb emu screenrecord screenshot` 截图。
