# Gemini CLI Skill for OpenClaw

此技能讓 OpenClaw 能夠調用 Google 官方的 `gemini` CLI 工具，實現高效率的程式碼分析、自動化開發與複雜推理。

## 🚀 核心功能
- **Headless 模式調用**：支持單次 Prompt (`-p`) 與 JSON 格式輸出。
- **Spec-Kit 整合**：完整支援 GitHub `spec-kit` 工作流（Constitution -> Specify -> Plan -> Tasks -> Implement）。
- **模型靈活性**：可動態指定模型，預設優先使用 **Gemini 3.0** 系列。

## 💡 開發技巧 (實戰沉澱)
- **TPM 429 規避策略**：開發大型功能時，採用「分段實作」模式，一次僅處理一個 User Story。
- **架構師干預邏輯**：當 Agent 偏離技術計畫時，助手會主動介入糾偏。
- **環境補完**：手動處理 Agent 權限不足的 Shell 動作（如 `npm install`）。

## 📁 目錄結構
- `SKILL.md`: OpenClaw 技能定義與指令集。
- `README.md`: 本說明文件。

## 🔄 持續進化
本技能會根據每次實戰經驗自動更新其 `SKILL.md` 與 `README.md`。

---
*Created and maintained by AI助手1號.*
