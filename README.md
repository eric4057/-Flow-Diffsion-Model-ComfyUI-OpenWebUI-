# 以 Open WebUI 的圖片功能串接 ComfyUI

依原議題紀錄，團隊先前使用的 Stable Diffusion WebUI 已停止更新，因此改由 ComfyUI 執行影像工作流程。使用者可在 Open WebUI 選取圖片工具，輸入文字生成圖片，或上傳參考圖並以文字描述要做的修改。

## 成果

以下為本次專案環境的測試結果。

| Open WebUI 版本 | 文生圖（Text-to-Image） | 圖生圖（Image-to-Image） |
| --- | --- | --- |
| `v0.8.10` | 通過 | 通過 |
| `v0.6.34` | 通過 | 此版本在本次測試環境中未支援 |

本次使用 FLUX.2 Klein 生成影像。依 Rex 的測試紀錄，工作流程可搭配 Qwen 處理中文提示詞；在 Open WebUI 端分別選用 `GPT-oss-120B` 與 `Llama-4-Maverick-17B-128E-Instruct-FP8` 時，皆能搭配圖片工具取得預期結果。原紀錄採定性描述。

### 延伸筆記

- [ComfyUI 與 FLUX.1 筆記](https://app.notion.com/p/Comfy-UI-Flux-1-2fd4cf38160a80a9b608c0f9728ca9ef)
- [ComfyUI、FLUX.1 與 Open WebUI 串接筆記](https://app.notion.com/p/ComfyUI-Flux-1-model-WebUI-2fe4cf38160a806d90e1c3feba64a526)
- [Img2Img 圖生圖工作流程](https://app.notion.com/p/Img2Img-Workflow-3104cf38160a80af8fc9fefa049aa681)

## 工作流程與節點設定

原議題先後以 `flux2_klein_text_to_image.json` 和 `flux2_klein_Text_to_Img.json` 記錄文生圖工作流程。下表為紀錄中的文生圖節點對照，供 Open WebUI 將輸入值寫入 ComfyUI 工作流程時使用。

| Open WebUI 參數 | ComfyUI 輸入欄位 | 節點 ID |
| --- | --- | ---: |
| Prompt（提示詞） | `text` | 92 |
| Model（模型名稱） | `unet_name` | 90 |
| Width（寬度） | `width` | 87 |
| Height（高度） | `height` | 88 |
| Steps（採樣步數） | `steps` | 82 |
| Seed（亂數種子） | `seed` | 89 |

原議題另列有圖生圖 API JSON、節點設定與輸出截圖。本次提供的文字未包含這些附件，也未列出圖生圖節點 ID。

## 輸入與輸出的資料流程

依原議題的設計圖，Open WebUI 接收提示詞與選用的參考圖，再依輸入選擇工作流程。文生圖從空白潛在表示開始；圖生圖會先上傳參考圖，並在送往 ComfyUI 的工作流程中引用該圖。兩條路徑都使用提示詞提供生成條件，最後將解碼後的影像顯示在對話中。

```mermaid
flowchart TD
    P["Open WebUI 接收提示詞"] --> D{"是否附上參考圖？"}
    D -->|無圖| T["送出文生圖工作流程"]
    D -->|有圖| U["透過圖片上傳 API 儲存參考圖"]
    U --> I["送出包含圖片引用的圖生圖工作流程"]
    T --> E["建立空白潛在表示"]
    I --> R["讀取參考圖作為生成條件"]
    E --> S["ComfyUI 採樣"]
    R --> S
    S --> V["VAE 解碼"]
    V --> O["Open WebUI 顯示結果"]
```

## 工作內容與驗收

- [x] 了解 Open WebUI 的圖片生成與編輯方式。
- [x] 在不同對話模型中選取並使用圖片工具。
- [x] 完成文生圖測試。
- [x] 完成圖生圖測試。
- [x] 啟用 Open WebUI 圖片功能，驗收文生圖與圖生圖兩條流程。

## 任務紀錄

| 項目 | 原議題紀錄 |
| --- | --- |
| 負責人 | Rex Chiang（@Rex） |
| 建立人／審核人 | 伯豪 許（@baronhsu） |
| 開始日期／截止日期 | 2026/03/05 至 2026/03/13 |
| 里程碑 | Sprint 2026Q1 03/18～04/01 |
| 最終狀態 | Closed · `Status::5-Done` · 5/5 項完成 |
| 成員標籤 | `Member::Rex`、`Member::baronhsu` |
| 相關資源 | Create & Edit Images |
| 關聯議題 | 原追蹤系統 #27「認識圖像生成模型的基礎：Flow / Diffusion Model 與 ComfyUI + OpenWebUI 的串接」（已結案） |
| 其他引用 | `llm-taskforce/devops-team/personal-scheduler/rex-scheduler#1` |

3 月 20 日，宜瑾 蔡記錄團隊正在補充輸入與輸出的資料流程，Rex 隨後補上流程圖。議題經過待辦、進行中與審核階段，最後由伯豪 許確認五項工作與驗收項目均已完成並結案。
