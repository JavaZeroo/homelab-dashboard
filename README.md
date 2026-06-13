<div align="center">

# 🏠 Homelab Dashboard · 家庭服务器看板

**一个 Apple「液态玻璃」风格的家庭服务器单页看板**

实时系统遥测 · Docker · Clash 代理 · WireGuard · 服务健康 · 自动化任务

[![Made with HTML](https://img.shields.io/badge/Made%20with-HTML%20%2F%20JS-0a84ff)](#)
[![Style](https://img.shields.io/badge/Style-Liquid%20Glass-bf5af2)](#)
[![License](https://img.shields.io/badge/License-MIT-30c14e)](LICENSE)

![浅色模式](docs/cover-light.png)

</div>

---

## ✨ 特性

- **液态玻璃视觉** — 背景漂浮的彩色光球 + 实时折射的磨砂玻璃面板、镜面高光边、连续大圆角,SF 字体栈
- **浅色 / 深色双主题** — 一键切换,两套独立配色
- **三种强调色** — Apple 蓝 / 紫 / 绿
- **六大模块**
  | 模块 | 内容 |
  |---|---|
  | 📊 看板总览 | 所有模块汇总,支持拖拽重排、增删卡片 |
  | 🖥 系统详情 | CPU 历史曲线、16 核心负载、内存明细、进程 TOP、磁盘 |
  | 🌐 网络与代理 | 实时吞吐曲线、Clash 节点切换、WireGuard 对端 |
  | 📦 容器 | Docker 容器列表、资源占用、一键重启 |
  | 💚 服务监控 | 可用性热力条、延迟、事件日志 |
  | ⚙️ 自动化 | DDNS、计划任务执行 / 开关、运行记录 |
- **真实 URL 路由** — 每个页面有独立地址(`#/system`、`#/network`…),支持前进 / 后退 / 刷新 / 书签
- **可交互** — 拖拽卡片、切换节点、重启容器、执行任务、刷新 DDNS、开关 WireGuard,均带加载 / 完成动效
- **零依赖、纯前端单文件** — 一个 HTML 打开即用,无需构建、无需后端

> ⚠️ 当前所有数据为**前端模拟**(随机游走 + 静态样本),用于演示界面与交互。接入真实数据见 [对接真实数据](#-对接真实数据)。

---

## 🚀 快速开始

### 本地打开
直接双击 `HomeLab.dc.html` 即可在浏览器中运行(需联网加载字体)。

或用任意静态服务器:
```bash
# Python
python3 -m http.server 8080
# 然后访问 http://localhost:8080/HomeLab.dc.html

# 或 Node
npx serve .
```

### 部署到 GitHub Pages
1. push 到 `homelab-dashboard` 仓库
2. **Settings → Pages → Source** 选 `main` 分支、根目录
3. 访问 `https://<用户名>.github.io/homelab-dashboard/HomeLab.dc.html`

---

## 🗺 路由说明

这是纯前端单文件,使用 **hash 路由**(刷新安全、可分享):

| 页面 | 地址 |
|---|---|
| 主页 | `HomeLab.dc.html#/overview` |
| 系统 | `#/system` |
| 网络 | `#/network` |
| 容器 | `#/docker` |
| 服务 | `#/health` |
| 自动化 | `#/automation` |

> 想要干净的 `/system` 真路径(无 `#`),需要部署到带 rewrite 的服务器(Nginx / Caddy / Vercel),把所有路径回退到 `HomeLab.dc.html`。

---

## 🎨 截图

| 浅色 | 深色 |
|---|---|
| ![浅色](docs/cover-light.png) | ![深色](docs/cover-dark.png) |

---

## 🧩 技术说明

| 项目 | 说明 |
|---|---|
| 形式 | 单文件 `*.dc.html`(模板 + 逻辑类) |
| 运行时 | 同目录的 `support.js`(随文件一同分发,请勿删除) |
| 渲染 | 内联样式 + CSS 变量驱动主题,无外部 CSS |
| 字体 | 系统 SF Pro 字体栈(`-apple-system`),回退到 PingFang / 微软雅黑 |
| 状态 | 一个组件类,`renderVals()` 输出模板数据;定时器驱动模拟遥测 |

### 文件结构
```
homelab-dashboard/
├── HomeLab.dc.html      # 主文件(界面 + 逻辑)
├── support.js           # 运行时(必需,勿删)
├── docs/                # README 截图
│   ├── cover-light.png
│   └── cover-dark.png
├── README.md
├── LICENSE
└── .gitignore
```

---

## 🔌 对接真实数据

界面与数据是分离的 —— 所有展示值都来自逻辑类里的 `state` 与 `renderVals()`。要接真实数据,把 `HomeLab.dc.html` 逻辑类中 `tick()` 的随机游走替换为真实接口轮询即可,例如:

```js
async tick(){
  const sys  = await fetch('/api/system').then(r => r.json());
  const docker = await fetch('/api/docker/containers').then(r => r.json());
  this.setState({
    cpu: this.push(this.state.cpu, sys.cpu, 0, 100),
    mem: sys.memPct,
    temp: sys.temp,
    containers: docker,
    // …其余字段同理
  });
}
```

常见数据来源:
- **系统遥测** — [Glances](https://github.com/nicolargo/glances) (`/api/4/all`)、Netdata、node_exporter
- **Docker** — Docker Engine API (`/containers/json`) 或 Portainer
- **Clash** — Clash RESTful API (`/proxies`、`/connections`)
- **WireGuard** — `wg show` 解析
- **服务健康** — Uptime Kuma API

> 跨域请访问时记得在后端开 CORS,或用 Nginx 反代到同源 `/api`。

---

## 📄 License

[MIT](LICENSE) © 2026 JavaZeroo
