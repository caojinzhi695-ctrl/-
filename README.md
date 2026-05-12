# 图片分块升级版

通过 ChatGPT 网页端将完整展板/海报拆分为多张分块图片，支持逐级分块和自动归档。

## 功能

将一张完整的竖版展板图片，经过 ChatGPT 网页端图像生成能力，拆分为多张独立的分块图片：

1. **Stage 1 — 上下分块**：上传完整展板 → ChatGPT 生成 4 张横向长条图片（顶部、上中、下中、底部）
2. **Stage 2 — 左右分块**：逐块上传 Stage 1 的 4 张图片 → 每块再分为左/右 2 张，共 8 张
3. **Stage 3 — 汇总清理**：所有分块图片集中到一个文件夹，清理临时文件

## 目录结构

```
.
├── SKILL.md                    # Skill 完整工作流定义
├── INSTALL.md                  # 安装说明
├── .gitignore
├── README.md
├── scripts/
│   ├── chatgpt-generate-save-images.js   # ChatGPT 网页操作脚本
│   └── prepare_ip_board_job.py           # IP 展板作业准备脚本
├── references/
│   ├── ip-board-workflow.md              # IP 展板工作流参考
│   ├── split-board-workflow.md           # 分块工作流详细参考
│   └── pitfalls.md                       # 常见问题
├── agents/
│   └── openai.yaml                       # OpenAI Agent 配置
├── stage1_generate.json                  # Stage 1 生成配置模板
├── stage1_export.json                    # Stage 1 导出配置模板
├── stage2_block_{1..4}.json              # Stage 2 逐块生成配置模板
├── stage2_block_{1..4}_export.json       # Stage 2 逐块导出配置模板
└── 从GPT会话保存_蜜_4张分块图/           # 示例输出
```

## 前置要求

- Windows 10/11
- Node.js（用于运行 Playwright 脚本）
- Playwright（`@playwright/cli`）
- Chrome 浏览器
- 已登录的 ChatGPT 账号（在 Playwright 持久化浏览器配置中）

## 快速开始

### 1. 安装依赖

```powershell
npm install -g @playwright/cli
```

### 2. 准备 ChatGPT 持久化浏览器

```powershell
playwright-cli open https://chatgpt.com/ --headed --persistent
```

登录 ChatGPT 后关闭窗口。配置文件保存在 `%USERPROFILE%\AppData\Local\ms-playwright\daemon\...\ud-default-chrome`。

### 3. 配置环境变量

```powershell
$env:PLAYWRIGHT_CHATGPT_PROFILE="C:\Users\Administrator\AppData\Local\ms-playwright\daemon\541ca920c10645c5\ud-default-chrome"
```

### 4. 运行分块流程

**Stage 1：上传完整展板 → 生成 4 张上下分块**

```powershell
node scripts\chatgpt-generate-save-images.js stage1_generate.json
```

然后从生成的会话 URL 导出最终图片：

```powershell
node scripts\chatgpt-generate-save-images.js stage1_export.json
```

**Stage 2：逐块生成左右分块**

对每个块（block1 ~ block4）重复：

```powershell
node scripts\chatgpt-generate-save-images.js stage2_block1.json
node scripts\chatgpt-generate-save-images.js stage2_block1_export.json
```

## 工作流说明

完整分块流程包含 5 个强制步骤，缺一不可：

| 步骤 | 说明 |
|---|---|
| Stage 1 | ChatGPT 生成 4 张上下分块图 |
| Stage 2 | 逐块生成 8 张左右分块图 |
| Stage 3 | 归档到桌面交付文件夹 |
| 汇总 | 所有 PNG 集中到一个文件夹 |
| 清理 | 删除临时文件夹 |

详见 `SKILL.md` 中的 Hard completion rule。

## 注意事项

- 分块依赖 ChatGPT 网页端的图像生成能力，不是本地裁切
- 生成的图片尺寸和精度取决于 ChatGPT 的输出，每次可能略有不同
- 如果 ChatGPT 返回图片数量不足，可以使用 prompt-less 导出模式从已有会话恢复
- 最终交付文件放在桌面 `{展板内容名}分块图片_汇总` 文件夹
