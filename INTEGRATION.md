# INTEGRATION - evoreview -> 代码审查自动化

来源: linuslin-cto/evoreview (Rust + Python, Apache-2.0)

## 是什么
自进化 AI 代码审查：GitLab / GitHub / Gitea webhook 触发，行级评论写回 PR/MR，通知 IM（钉钉 / 企微 / 飞书），
带 Dashboard（:5002）与本地 CLI（push 前自审）。差异化在 Harness²：prompt overlay、precision bias、lesson library 随审查结果自我改进。
多模型：DeepSeek / 智谱 / OpenAI / Anthropic / Qwen / Ollama。

## 和 Neo 现有工作的结合点
1. NeoHou-sudo 名下已有 30+ 仓库（globeabc、ontoz-ops、workbuddy-skills 等），但多数没有 CI review。
   evoreview 可以挂在这些仓库上做自动 review，并推飞书 / 企微通知（两个 connector 都已连接）。
2. 它的小时级自进化（lesson library）和 Sculpt 同源，可用来验证「skill 越用越准」在代码审查上是否成立。
3. 私有化部署 + Ollama 可选：代码不外发。

## 注意
- 需要配 `.env`（LLM key、Git token）。真实启用前要先确认仓库可见性与私有化边界。
- 与 xiezhi 是同一作者前后两代产品，新上选 evoreview。
