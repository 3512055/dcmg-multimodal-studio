# 极简全栈实战计划（面向 Python 开发者）

## Week 1：后端静态数据契约
- [ ] 在 `backend/` 复用 `FastAPI` 提供 2 个轻量接口：获取样例图像对元数据、返回消融实验 JSON 指标。

## Week 2：Vite + React 最小交互页
- [ ] 初始化 `frontend/`（`React + TypeScript + Vite`）。
- [ ] 实现 2 个核心交互：RGB/IR 卷帘对比滑块 + 光照退化阈值（`< 0.02` 触发 `I_day_switch = 0`）实时指示灯。

## Week 3：联调与 E2E 回归
- [ ] 前后端联调，并配合 `dcmg-qa-benchmark-suite` 编写 1 条 Playwright 上传→展示端到端回归用例。
