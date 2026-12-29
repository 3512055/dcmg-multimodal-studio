# 极简全栈实战计划（对标视频 2《全栈篇》· 面向 Python 开发者）

> **对标视频**：躺平超人《别再看面经了，我来教你点真东西 - 全栈篇》（以生产级系统演进讲透前端工程化与全栈协同）
> **策略**：后端继续用你擅长的 **Python `FastAPI`**，前端用最轻量的 **`React + TypeScript + Vite`**，把视频 2 讲的 5 个核心生产级概念逐一变成你项目里可演示、可讲透的工程细节。

---

## 视频 2 核心能力 → 本仓库落地映射

| 视频 2 章节能力 | 为什么面试官会问 | 在 `dcmg-multimodal-studio` 中的最小落地方式 |
| :--- | :--- | :--- |
| **类型与打包（Webpack vs Vite）** | 考察是否理解开发态 ESM 按需编译与生产态 Bundle 构建的差异 | `frontend/` 使用 `Vite + TypeScript` 初始化，对比记录 dev 冷启动与 `vite build` 产物分包体积 |
| **首屏渲染与性能补救** | 多模态图像对比页若直接加载原图易阻塞首屏（LCP 差） | 对 RGB/IR 样例图做懒加载、尺寸压缩与骨架屏占位，在浏览器 DevTools 测前后首屏耗时 |
| **API 网关与 BFF（Backend For Frontend）** | 避免前端直接耦合多个底层推理/评测接口 | 在 `backend/` 用 FastAPI 做轻量聚合层（BFF），把推理结果 + 退化告警 + 消融指标聚合成一次响应 |
| **微前端 / 大仓库（Monorepo）协同** | 理解多团队工程目录划分与共享类型契约 | 用清晰的前后端目录 + OpenAPI 自动生成 TypeScript 类型契约，防止前后端字段对不上 |
| **前端监控** | 线上白屏、接口报错不能靠用户截图反馈 | 增加最小全局错误捕获（`window.onerror` / `unhandledrejection`）+ 接口耗时与 `TraceID` 上报演示 |

---

## 3 周最小实战清单

### Week 1：后端 BFF 聚合契约
- [ ] 在 `backend/` 用 `FastAPI` 提供 2 个聚合接口：样例 RGB/IR 元数据与推理结果、消融实验对比 JSON（透传 `X-Trace-Id` 响应头）。

### Week 2：Vite + React 交互与首屏优化
- [ ] 初始化 `frontend/`（`React + TypeScript + Vite`），实现 RGB/IR 卷帘对比滑块 + `< 0.02` 光照退化阈值实时指示灯。
- [ ] 验证图片懒加载前后的首屏加载耗时变化，记录在 `README.md`。

### Week 3：前端异常监控与 Playwright E2E 联调
- [ ] 添加最小全局错误与接口耗时日志面板，并配合 `dcmg-qa-benchmark-suite` 跑通 1 条 Playwright 上传→展示 E2E 回归用例。
