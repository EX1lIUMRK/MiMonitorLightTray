# v1.6.1

修复传统 Yeelight 后端启动崩溃，并修正 Windows CI 在较新 pip 下装依赖失败的问题。

**English.** Legacy Yeelight (and empty/unknown model fallback) no longer crashes on startup with `TypeError: unexpected keyword argument 'timeout'`. Windows CI installs pinned deps via `python -m pip` so pip 26.3.1 no longer blocks the lockfile.

**Русский.** Классический Yeelight (и откат при пустой/неизвестной модели) больше не падает при старте из‑за `timeout` в конструкторе. CI на Windows ставит lock через `python -m pip`, чтобы pip 26.3.1 не ломал установку.

## 🐛 修复

- **Yeelight `timeout` 不兼容** — 锁定的 python-miio 0.5.12 中 `Yeelight.__init__()` 不接受 `timeout`。配置传统灯具，或型号探测失败回退到 legacy 后端时，预构建 EXE 会在启动阶段崩溃。现改为构造后再写入底层通信超时（保留约 0.3s），未指定时沿用库默认值。致谢 [@Koce0](https://github.com/Koce0)。
- 新增离线回归测试，用真实 python-miio 设备类覆盖 legacy / 空型号 / 未知型号 / MIoT 路由及自定义超时

## 🧹 CI

- 不再先 `pip install --upgrade pip` 再装 lock：升级到 26.3.1 后，裸 `pip` 拒绝按 lock 回退到 `pip==26.3`，PowerShell 又继续执行，导致 `pytest` 未装上
- 安装步骤改为 `python -m pip install --require-hashes -r requirements/lock.txt`，失败即中断；测试 / ruff / bandit / pip-audit 走 `python -m …`

## ⚠️ 注意事项

- 对 **yeelink.light.lamp22**（MIoT）日常路径通常无感；主要影响传统 Yeelight 或型号为空/未知时的启动
- 尚未强制要求用真实传统灯具联机验证；已有单元测试覆盖构造路径

[v1.6.0 → v1.6.1 完整变更](https://github.com/EX1lIUMRK/MiMonitorLightTray/compare/v1.6.0...v1.6.1)
