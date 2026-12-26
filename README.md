# dcmg-multimodal-studio

> **职业定位**：全栈 / 前端开发（Python `FastAPI` 后端 + 轻量 `React / TypeScript / Vite` 交互层）
> **核心理念**：多模态检测效果（尤其是夜间低照度融合 vs 单模态对比）仅靠终端日志难以直观评估；用轻量 Web 工作台直观呈现 **RGB/IR 卷帘对比、退化阈值滑块与消融实验看板**。

---

## 目录结构

```text
dcmg-multimodal-studio/
├── README.md
├── LEARNING_PLAN.md
├── .gitignore
├── backend/
│   └── README.md    # 复用 dcmg-inference-service 的 FastAPI 接口或静态 Mock 数据
└── frontend/
    └── README.md    # React + TypeScript + Vite 交互面板规划
```

---

## 为什么放在 P2 优先级
先集中精力用你最擅长的 Python 做实前 3 个核心仓库（测试 → Agent → FastAPI 后端），再快速搭建本工作台作为作品集可视化门面，并供 `dcmg-qa-benchmark-suite` 的 Playwright E2E 回归测试使用。
