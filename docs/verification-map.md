# Verification map

本图列出本仓当前可执行的验证入口、正反例预期与尚未自动验证的边界，供改动前后定位回归范围。
它是文档，不改变行为合同；验收口径仍以 [`docs/acceptance.md`](acceptance.md)、[`docs/known-limitations.md`](known-limitations.md) 与 [`AGENTS.md`](../AGENTS.md) 为准。

## 1. 版本绑定

- 仓库：`reknottycat/qwen-briefing-starter`（public）
- 默认分支：`main`；本图绑定 head：`e54dd8506f9344f98e65de8f413aace1f9ef3396`（2027-01-01 UTC 采集）
- 适用性：`main` 变化，或 `briefing/**`、`cloud-gmail/**`、`qwen-skill/**`、`tests/**`、`requirements*.txt`、`.github/workflows/ci.yml` 变更时，重新核对本图并重跑。

## 2. 可执行验证（与 `.github/workflows/ci.yml` 对齐）

| 检查 | 命令 | 预期（绑定 head 实测 / CI 定义） | 说明 |
| --- | --- | --- | --- |
| Python API 与 worker | `.venv/bin/python -m pytest -q` | 571 passed，1 skipped | 唯一 skip 为 `tests/test_docker_config.py:39`（环境未安装 Docker Compose 解析器）；装了应解除 |
| Gmail 云端采集器 | `node --test tests/test_collector.cjs` | 37 pass / 0 fail | 使用合成邮件测试；不接触真实 Gmail |
| 管理页交互（离线 DOM） | `NODE_PATH=<jsdom 目录> node --test tests/test_management_ui.cjs` | 20 pass / 0 fail | CI 临时安装 `jsdom@26.1.0`（`--ignore-scripts`） |
| 独立 live 验收入口 | `.venv/bin/python scripts/verify_live.py --help` | exit 0 | 仅确认入口可调用；**不等于**已执行 live 验收或已部署 |
| 构建 wheel/sdist 并在仓外空目录安装校验 | CI：`python -m build`、`python -I scripts/verify_install.py` | 由 CI 执行 | 本图首次记录时未在本机重跑；用于防止 package data（如 policy/静态资源）遗漏 |
| Docker/Pi + 合成 HTTPS 模型 | CI `docker` job：`python scripts/verify_docker.py --output runtime/docker-smoke/report.json` | 由 CI 执行 | 合成模型与容器只证明该链路；**不是**千问平台、账号或眼镜设备验收 |

本地运行结果绑定第 1 节所列 head。测试命令与 CI 环境（Python 3.11 / Node 22）不同时，需在 CI 结果中单独确认。

## 3. 正例与负例

**正例（必须通过）**

- 来源策略、偏好与模型设置合法时，API/worker 正常返回缓存视图；`daily` / `learning` 与启用的 `work` 各自只读自己的缓存。
- 管理页可保存合法设置并在校验失败后保留已有可编辑状态；登出即使网络失败也清除本地 key。
- 采集器按来源策略处理合法邮件批次，并正确分类/排序。
- 新增/修改打包内容后，wheel 在仓库外空目录安装并运行 `scripts/verify_install.py` 成功（由 CI 验证）。

**负例（必须拒绝、拒绝回显敏感信息，或以安全状态恢复）**

- 非法来源、偏好、模型设置或越权视图 → 4xx/明确错误，且错误响应不回显 key 等敏感诊断。
- `catalog` 加载失败 → 管理页可重试，不阻断现有偏好表单。
- 重复、乱序或不符合邮件格式/来源策略的邮件 → 采集器去重/拒绝并报告，不静默纳入。
- 请求空缓存或未启用视图 → 返回空态/实际日期，不以旧稿、其他视图或编造内容顶替（详见 `docs/acceptance.md` 与测试）。
- 未完成部署或平台配置 → 不得把 HTTP/单测成功写成真实 Gmail、千问平台或眼镜已验收。

## 4. 未自动验证的边界（HOLD，需真实环境与明确授权）

- 真实 Gmail 账号、线上任务与 Apps Script；真实模型服务与 API key；千问开发者平台 HTTP 工具；目标眼镜上的完整朗读与 3 秒预算实测。
- 真实部署（Docker/Pi/服务器）与生产环境管理配置；`runtime/` 下的私有邮件、生成稿、偏好与回执。
- 新增仪表盘/视图的真实用户路径与长篇原文播放；仓库文档明确提示旧短样稿成功不能外推。
- Windows 常驻依赖（设计不要求）；本仓不承担音频播放器或第二调度器。

## 5. 维护

- 变更影响 `briefing/**`、`cloud-gmail/**`、管理静态资源、来源策略或测试时，先读 [`docs/known-limitations.md`](known-limitations.md)，在本图对应条目补充新入口/负例，并在精确提交上运行相关命令。
- 任何测试通过、CI 绿或合成容器成功都不能单独替代 [`docs/acceptance.md`](acceptance.md) 中的平台与设备验收。
- 维护者：仓库所有者也即主要维护人；本图由贡献者起草，经独立审核后随仓库维护。
