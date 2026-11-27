# rokid-personal-agent

用 Rokid Glasses 2 加蓝牙手柄，远程操作 Windows 电脑上的编程 Agent（Claude Code、Codex 等）。

> 状态：早期开发中，还没有可用的版本。

## 架构

```
蓝牙手柄 ─蓝牙─▶ 眼镜 App（手柄操作的菜单式 HUD，语音只用于输入文字）
                   │ CXR 蓝牙通道
                   ▼
            手机 App（中继：联网、重连、缓存）
                   │ 4G/5G + Tailscale
                   ▼
            Windows：桥接服务 + Codeg 服务端（无界面）──ACP──▶ Claude Code / Codex / …
```

- **眼镜端**：只负责显示和输入。用方向键移动焦点框，A 确认、B 返回，像在游戏里改设置一样。
- **手机端**：负责网络中继。眼镜不连 Wi-Fi，只通过蓝牙用手机的网络。
- **电脑端**：以 [Codeg](https://github.com/spacering-net/codeg) 作为 Agent 中枢，我们只维护一个对接它的适配模块。

## 目录（规划中）

```
pc/        Windows 桥接服务、安装程序
phone/     Android 中继 App
glasses/   眼镜端 App
docs/      公开文档
```

## 许可证

本项目使用 [Apache License 2.0](LICENSE)。

第三方组件（例如 Codeg）有各自的许可证。Claude Code、Codex 等 Agent 需要用户自行安装，本项目不会分发它们。
