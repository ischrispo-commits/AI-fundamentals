# 模組三精華版：LLM 理論、訓練與推理系統（第 8～10 週，15 天）

| 項目     | 內容                                                                                                   |
| -------- | ------------------------------------------------------------------------------------------------------ |
| 給誰     | 準備 TMM／PMM／TAM／Evangelist 面試的自學者，以及需要對客戶講技術的 BD                                 |
| 涵蓋     | 第 8 週 LLM 基礎與架構演進、第 9 週訓練並行與推理引擎核心、第 10 週推理經濟學與容量規劃                |
| 每頁結構 | 一句話 → 重點 → 關鍵數字與口徑 → BD 說法 → 面試要點                                                    |
| 怎麼讀   | 每天一頁約 15 分鐘。先只看標題，闔上書寫下一句話和三個數字，再對照內容。隔 3 天、7 天各重看一次        |
| 資料截至 | repo 2026-11-10 版本。價格與市場數字多為 2026-08～10 口徑，變動很快，對外引用前務必複核               |
| 出處寫法 | 括號內是 repo 檔名與行號，完整路徑見書末出處索引                                                       |

<div class="pb"></div>

## 模組地圖：從一個 token 到一門生意

```mermaid
flowchart LR
    W8["第 8 週 模型<br/>Transformer、Scaling<br/>MoE、量化"] --> W9["第 9 週 引擎<br/>KV Cache、分頁<br/>排程、PD 分離"]
    W9 --> W10["第 10 週 經濟<br/>Token 工廠、單位經濟<br/>Goodput、容量規劃"]
```

| 日     | 主題                                 | 一句話                                                       |
| ------ | ------------------------------------ | ------------------------------------------------------------ |
| W08D01 | Transformer 與 Token                 | 訓練能平行，推理仍要一字一字生                               |
| W08D02 | Embedding 與位置編碼                 | 生成用與檢索用的向量不一樣；RoPE 是現在的標準                |
| W08D03 | Scaling Laws 與架構演進              | 參數與資料同比例長，推理時多想成了第三條軸                   |
| W08D04 | MoE 與量化                           | 都在壓低顯存與頻寬需求，所以 FP8、FP4 是硬體賣點             |
| W08D05 | 檔案格式、評測與幻覺                 | 存要安全、評要避陷阱、幻覺要靠流程管                         |
| W09D01 | 訓練並行、SFT 與 RL                  | 張量並行要 NVLink，資料並行可以跨節點                        |
| W09D02 | KV Cache                             | 推理為什麼是記憶體問題                                       |
| W09D03 | PagedAttention 與前綴快取            | 換一種存法，同樣的卡多擠出併發                               |
| W09D04 | Chunked Prefill、推測解碼、CUDA Graph | 三招處理排程與啟動開銷                                       |
| W09D05 | PD 分離與 KV 傳輸                    | 拆開各取所需，代價是 KV 要搬                                 |
| W10D01 | Token 經濟                           | 從算力房東變成產品製造商                                     |
| W10D02 | 單位經濟                             | 一張卡一年能賺多少、口徑是什麼                               |
| W10D03 | Goodput 與品質承諾                   | 能賣的是體驗達標的 token                                     |
| W10D04 | 容量規劃                             | 併發上限由 KV 池決定                                         |
| W10D05 | B300 部署實務與 HBF                  | 最便宜的每 GB，可能是最貴的每 token                          |

<div class="pb"></div>

## W08D01｜Transformer 與 Token：為什麼推理是一字一字生

> **一句話**
>
> Transformer 讓每個 token 一次看見所有 token，所以訓練可以完全平行。代價是推理仍要一個字一個字生，注意力成本隨長度平方成長。

### 重點

1. **為什麼取代 RNN**：RNN 一步接一步算，序列越長越慢，遠距離資訊會衰減；Transformer 的自注意力讓每個 token 直接查詢所有 token（`transformer_architecture.md:15-34`）。
2. **多頭注意力**：多個頭在各自的低維子空間平行計算，總計算量和單頭相同；每頭維度 = 模型維度 ÷ 頭數，例如 512 ÷ 8 = 64（`transformer_architecture.md:88-99`）。
3. **得到與犧牲**：訓練完全平行化；但推理仍是自回歸串行，每步注意力是 O(n²)，KV Cache 隨序列長度線性成長（`transformer_architecture.md:233-242`）。
4. **現代配方**：Decoder-only、SwiGLU、Pre-LN 或 RMSNorm、RoPE、移除偏置項、32～64 個頭（`transformer_architecture.md:248-255`）。
5. **Token 是計價單位**：token 可能是詞、子詞、字元或標點；1 個漢字約 1～1.5 個 token；不同分詞器切中文的粗細差很多（`llm_token_intro.md:7-12,91-92`、`入门级/讲稿.md:28`）。

### 關鍵數字

| 項目                    | 數值                   | 口徑             | 出處                          |
| ----------------------- | ---------------------- | ---------------- | ----------------------------- |
| 上下文長度：GPT-3／現今主流 | 2,048／128K token    | 模型規格         | `llm_token_intro.md:20`       |
| 中文換算                | 1 個漢字約 1～1.5 個 token | 概略值，依分詞器而異 | `入门级/讲稿.md:28`        |
| 每頭維度例子            | 512 ÷ 8 = 64           | 原始 Transformer | `transformer_architecture.md:97` |

> **BD 說法**
>
> 30 秒：「大模型的計價、計算和計時都以 token 為單位。訓練時可以一次算很多字，但回答時只能一個字接一個字生，所以推理服務比的是每秒能吐多少 token、第一個字多快出來。」
>
> 客戶說「為什麼同一段中文，各家算出來的 token 數不一樣？」你回：「每家分詞器切中文的粗細不同。報價時我們用您的實際文本算一次，比用平均值準。」

> **面試要點**
>
> 問：*Why did Transformers replace RNNs, and what did they give up?*
>
> 答題要素：平行訓練、任意距離一步可達；代價是推理仍串行、注意力 O(n²)、KV Cache 線性成長，這三點正是推理系統優化的方向。常見誤區：說「Transformer 推理也是平行的」。

<div class="pb"></div>

## W08D02｜Embedding 與位置編碼：向量與順序

> **一句話**
>
> Embedding 把文字變成向量。LLM 內部的 embedding 服務「生成」，獨立 embedding 模型服務「檢索」。位置編碼補上注意力看不到的順序，RoPE 是現在的標準。

### 重點

1. **兩種 embedding**：LLM 的 Embedding 層是為生成服務的內部零件；獨立 embedding 模型是專注理解與檢索的成品（`embedding.md:9`）。
2. **怎麼選**：獨立模型典型 300～1024 維、推理成本極低，適合檢索與聚類；LLM 內部 4096 維以上，要跑完整的 Transformer，成本極高（`embedding.md:213-222`）。
3. **代表模型**：早期 Word2Vec、GloVe、FastText；現代 SBERT、BGE、E5（`embedding.md:23-29`）。
4. **為什麼要位置編碼**：注意力對順序不敏感，打亂輸入結果不變；「我打你」和「你打我」它分不出來（`positional_encoding.md:3-5`）。
5. **RoPE**：把位置「旋轉」進 Q 和 K，點積後只剩相對位置；LLaMA、Qwen、DeepSeek、Mistral 幾乎都用（`positional_encoding.md:75,106-114`）。

### 關鍵數字

| 項目                    | 數值                     | 口徑               | 出處                              |
| ----------------------- | ------------------------ | ------------------ | --------------------------------- |
| 直接外推                | 4K → 8K，困惑度急升      | 原文定性描述       | `positional_encoding.md:122`      |
| 線性插值（PI）          | 4K → 32K，困惑度基本持平 | 原文定性描述       | `positional_encoding.md:123`      |
| YaRN                    | 4K → 128K                | 多數開源模型首選   | `positional_encoding.md:125`      |

> **BD 說法**
>
> 30 秒：「做 RAG 時，找資料用的是專門的 embedding 模型，又小又便宜；回答問題才用大模型。把兩件事分開，可以用很少的算力做大量檢索。」
>
> 客戶說「為什麼不直接用大模型算向量？」你回：「可以，但每次都要跑完整的大模型，成本高很多。檢索用專門模型，效果通常也更好。」

> **面試要點**
>
> 問：*Why do RAG systems use a separate embedding model instead of the LLM's own embeddings?*
>
> 答題要素：訓練目標不同（檢索相似度對語言建模）、維度與推理成本、效果；再補一句 RoPE 讓長上下文成為可能。常見誤區：以為 embedding 越大越好。

<div class="pb"></div>

## W08D03｜Scaling Laws 與架構演進：參數、資料、推理

> **一句話**
>
> 算力固定時，參數和資料要同比例成長，每個參數約配 20 個 token。MoE 讓總參數和每次動用的參數脫鉤；推理時多想一會兒，成了第三條擴展軸。

### 重點

1. **兩代定律**：Kaplan（2020）主張參數優先；Chinchilla（2022）修正為參數與資料同比例成長，每參數約 20 個訓練 token（`scaling_laws.md:25-47`）。
2. **證據**：70B 的 Chinchilla 用 1.4T token，在幾乎所有基準上勝過 280B、用 300B token 的 Gopher（`scaling_laws.md:55`）。
3. **比例持續上升**：每參數訓練 token 數，GPT-3 約 1.7、Chinchilla 20、LLaMA 2 為 28.6、LLaMA 3 超過 37（`scaling_laws.md:59-65`）。
4. **MoE 與資料牆**：DeepSeek-V3 總參數 671B，每次只啟用 37B；10T 參數的模型需約 200T token，但高品質網路文本估計只有 100T～300T（`scaling_laws.md:73,94`）。
5. **推理時擴展**：o1、DeepSeek-R1 讓模型在推理時寫長思考鏈；做法分採樣、拉長、搜尋、迭代四類，代價是延遲與 token 用量（`scaling_laws.md:98`、`test_time_scaling.md:25-30`）。

### 關鍵數字

| 項目                       | 數值                         | 口徑           | 出處                                    |
| -------------------------- | ---------------------------- | -------------- | --------------------------------------- |
| LLaMA 標準配方             | RMSNorm、SwiGLU、RoPE、去偏置 | 架構慣例       | `llm_architecture_evolution.md:43-48`   |
| LLaMA 2 70B                | GQA，8 個 KV 頭              | 模型規格       | `llm_architecture_evolution.md:50`      |
| 上下文翻倍                 | 自注意力計算量翻四倍         | O(n²)          | `llm_architecture_evolution.md:67`      |

> **BD 說法**
>
> 30 秒：「現在的模型越來越會『想』，一題可能寫幾千個思考 token。這讓推理用量大增：同樣的使用者，需要的算力和顯存都會上升，這是推理基礎設施需求持續成長的原因之一。」
>
> 客戶說「推理模型為什麼這麼慢？」你回：「它在回答前會先寫很長的思考過程，token 用量和延遲都會上升。需要低延遲的場景，可以搭配一般模型分流。」

> **面試要點**
>
> 問：*What changed between Kaplan and Chinchilla scaling, and why does it matter for infrastructure buyers?*
>
> 答題要素：從參數優先到同比例、20:1 經驗法則、資料牆；再連到 MoE 讓顯存需求與計算量脫鉤、推理擴展讓推理算力需求上升。常見誤區：以為參數越大一定越強。

<div class="pb"></div>

## W08D04｜MoE 與量化：為什麼 FP8、FP4 是硬體賣點

> **一句話**
>
> MoE 讓模型很大、但每次只動一小部分；量化讓每個參數用更少位元存。兩者都在壓低顯存與頻寬需求，這就是 FP8、FP4 成為硬體賣點的原因。

### 重點

1. **MoE 的構成**：多組專家（本質仍是前饋網路）加一個路由器。專家學到的是特定語境下的 token，不是「心理學」「生物學」這種領域（`mixture_of_experts_moe_visual_guide.zh-CN.md:16-31`）。
2. **稠密對稀疏**：稠密模型每次啟用全部參數；現在說的 MoE 通常指稀疏 MoE，只啟用部分專家（`mixture_of_experts_moe_visual_guide.zh-CN.md:53-65,127`）。
3. **負載均衡**：用 KeepTopK 路由加輔助損失，避免 token 都湧向少數熱門專家（`mixture_of_experts_moe_visual_guide.zh-CN.md:157-161,185`）。
4. **量化省多少**：70B 模型用 FP32 光載入就要 280 GB。BF16 和 FP16 同樣是 16 位元，但 BF16 的數值範圍接近 FP32，所以深度學習常用（`visual_guide_to_quantization.md:67,105-111`）。
5. **方法**：訓練後量化（PTQ）是主流，分動態與靜態；4 位元有 GPTQ（全放 GPU）和 GGUF（可卸載部分層到 CPU）；BitNet 1.58 位元讓權重只取 −1、0、1（`visual_guide_to_quantization.md:268-306,314-315,489-493`）。

### 關鍵數字

| 項目                              | 數值                       | 口徑                           | 出處                                      |
| --------------------------------- | -------------------------- | ------------------------------ | ----------------------------------------- |
| 70B 權重：FP32／FP16／INT8／INT4  | 280／140／70／35 GB        | 只算權重；FP16 以下由 280 按位元換算 | `visual_guide_to_quantization.md:67` |
| Mixtral 8×7B                      | 啟用 2 個專家，成本約 12B  | 原文描述                       | `llm_architecture_evolution.md:73`        |
| DeepSeek-V3                       | 256 個路由專家 + 1 個共享，Top-8 | 模型規格                 | `llm_architecture_evolution.md:75`        |

> **BD 說法**
>
> 30 秒：「同一個模型，精度從 16 位元降到 8 位元，顯存需求就減半，能放的使用者和上下文就變多。所以新一代 GPU 都強調 FP8、FP4 的算力，因為客戶真正買的是能服務多少人。」
>
> 客戶說「量化會不會讓模型變笨？」你回：「會有一點損失，程度看方法和精度。我們建議先用您的評測集比較原始與量化版本，再決定上線精度。」

> **面試要點**
>
> 問：*Why are FP8 and FP4 such important hardware selling points?*
>
> 答題要素：權重與 KV 都按位元組計、推理受頻寬限制、位元減半約等於容量與頻寬需求減半；MoE 讓大模型也能用較少計算。常見誤區：只講「算力翻倍」，不講顯存。

<div class="pb"></div>

## W08D05｜檔案格式、評測與幻覺：交付前的三道檢查

> **一句話**
>
> 模型怎麼存、怎麼評、會不會亂講，是交付前的三道檢查：存要安全又快、評要避開跑分陷阱、幻覺要靠流程管。

### 重點

1. **safetensors**：純資料格式、不含可執行碼、可用 mmap 零拷貝載入；Hugging Face 預設推薦，載入比 pickle 快 10～100 倍（`llm_file_formats_complete_guide.md:59-67`）。
2. **GGUF**：由 GGML 演化而來，支援 2～8 位元量化，給 llama.cpp、Ollama 等在 CPU 上跑（`llm_file_formats_complete_guide.md:95-104`）。
3. **怎麼選格式**：生產 Web 服務用 safetensors 或 ONNX；CPU 本地部署用 GGUF；GPU 高效能推理用 TensorRT engine（`llm_file_formats_complete_guide.md:316-320`）。
4. **跑分三個陷阱**：資料污染（訓練資料裡有考題）、Prompt 敏感（換個說法分數差幾個百分點）、維度錯配（GSM8K 只測小學到國中的應用題）（`llm_evaluation.md:79-89`）。
5. **幻覺三類**：事實性（違背事實）、忠實性（偏離指令或上下文）、社會偏見（`llm_hallucination_and_mitigation.md:13-21`）。

### 關鍵數字

| 項目                     | 數值                | 口徑          | 出處                                         |
| ------------------------ | ------------------- | ------------- | -------------------------------------------- |
| safetensors 載入速度     | 比 pickle 快 10～100 倍 | 原文概略值 | `llm_file_formats_complete_guide.md:67`      |
| GGUF 量化位元            | 2～8 位元           | 格式支援範圍  | `llm_file_formats_complete_guide.md:97-98`   |
| 評測方法                 | 選擇題、規則比對、LLM 評審、人類盲評 | 四種範式 | `llm_evaluation.md:55-67`               |

> **BD 說法**
>
> 30 秒：「跑分高不等於在您的場景好用。我們建議用您自己的資料做一次小規模評測，比看榜單可靠；上線時用 safetensors 格式，安全又載入快。」
>
> 客戶說「這個模型在某某榜單第一名」，你回：「榜單有資料污染和 Prompt 敏感的問題。我們用您的 50 到 100 題真實問題做盲測，結果會更有參考價值。」

> **面試要點**
>
> 問：*A competitor claims SOTA on a benchmark. How do you evaluate the claim?*
>
> 答題要素：問基準測什麼、是否有污染檢查、Prompt 與評測方法、是否與客戶任務對齊；提議用客戶資料盲測。常見誤區：直接攻擊對手數字。

<div class="pb"></div>

## W09D01｜訓練並行、SFT 與 RL：訓練對互連的要求

> **一句話**
>
> 不同並行方式對互連的要求不同：張量並行每層都要通訊，必須留在 NVLink 域；資料並行可以跨節點走 IB。後訓練的 RL 還把推理引擎拉進了訓練流程。

### 重點

1. **誰需要 NVLink**：張量並行每層都要 all-reduce，對頻寬與延遲極敏感；MoE 需要 all-to-all。資料並行主要在反向傳播後同步梯度，瓶頸在節點之間的網路（`nvlink_intro.md:217-229`）。
2. **拓撲約束**：TP 組不跨節點、要在同一 NVSwitch 域；DP 跨節點走 IB 可以接受（`03_topology_aware_scheduling.md:92-94`）。
3. **訓練階段**：預訓練用 TB 級無標註文本、千卡規模、數週到數月；SFT 用 1 萬到 10 萬筆標註、單機 4～8 卡、數小時到數天；RLHF 數天到數週（`一文入门垂域模型SFT微调.md:32-36`）。
4. **微調方法**：全參數微調顯存高、慢；LoRA 中等、快；QLoRA 顯存低，適合超大模型（`一文入门垂域模型SFT微调.md:149-155`）。
5. **RL 的訓推對齊**：訓練用 BF16、推理用 FP8，同一份權重算出的機率會不同，讓 RL 不穩；推理引擎的數值選擇，已經是上游訓練的輸入（`miles-train-rollout-alignment.md:7-17,205-211`）。

### 關鍵數字

| 項目                       | 數值              | 口徑                         | 出處                                      |
| -------------------------- | ----------------- | ---------------------------- | ----------------------------------------- |
| 訓推 log-prob 分歧         | 100 步均值 0.0369 | GLM-5.2 參考運行，技術報告   | `miles-train-rollout-alignment.md:21`     |
| SFT 典型硬體               | 單機 4～8 卡      | A100／H100 等                | `一文入门垂域模型SFT微调.md:35`           |
| PP、EP 細節                | 待補              | repo 無完整原文，讀外部書目 T4 | `01_syllabus.md` 第 4.2 節            |

> **BD 說法**
>
> 30 秒：「訓練要不要買 NVLink，看用哪種並行。模型大到要切在多張卡上（張量並行）或是 MoE，就必須要；只是資料並行、或做 LoRA 微調，重點反而是節點之間的網路。」
>
> 客戶說「我們只做微調，需要買跟預訓練一樣的機器嗎？」你回：「多半不用。SFT 常見是單機 4 到 8 卡，用 LoRA 還能再省顯存。」

> **面試要點**
>
> 問：*Which parallelism strategies need NVLink, and which are fine over InfiniBand?*
>
> 答題要素：TP 與 MoE 要 NVLink、DP 可以跨節點；講出通訊頻率與資料量的差異。常見誤區：說「所有訓練都要 NVLink」。

<div class="pb"></div>

## W09D02｜KV Cache：推理為什麼是記憶體問題

> **一句話**
>
> 生成每個新字都要回頭讀所有舊字的 K 和 V。把它們存起來就是 KV Cache：它讓推理變快，也讓顯存和頻寬成了瓶頸。

### 重點

1. **為什麼要存**：沒有快取，每生成一個新 token，都要把所有舊 token 重新計算一次 K 和 V（`01_kv_cache_basics.md:15`）。
2. **為什麼不存 Q**：Q 只用一次。以 LLaMA-2 70B、4096 token 為例，KV 約 1.25 GB；若也存 Q 要多 5 GB，卻永遠不會再讀（`04_why_only_kv.md:39-52`）。
3. **兩行公式**：每 token 位元組 = 2 × 每元素位元組 × 層數 × KV 頭數 × 頭維度；總量再乘序列長度與 batch（`01-kv-cache-basics/syllabus.md:20-22`）。
4. **規模感**：Llama-3-8B 每 token 128 KiB，4K 上下文只要 0.5 GB，到 128K 要 16 GB，追平權重（`kv_cache_seven_charts.md:11`）。
5. **七年演進**：MHA → GQA → MLA → 滑動窗口 → 序列壓縮；每 token 從 GPT-3 的 4.5 MiB 降到 DeepSeek-V4.1-Flash 的 890 B，約 5000 倍（`kv_cache_seven_charts.md:7,15-35`）。

### 關鍵數字

| 項目                        | 數值                | 口徑                       | 出處                              |
| --------------------------- | ------------------- | -------------------------- | --------------------------------- |
| 每 token KV：7B MHA／70B GQA／671B MLA | 512／320／68 KiB | 訓練精度 2 位元組/元素 | `kv_cache_seven_charts.md:15-23` |
| 有快取時單步計算            | O(N)，受顯存頻寬限制 | decode 單步               | `01_kv_cache_basics.md:195-197`   |
| 每 token 七年降幅           | 約 5000 倍          | GPT-3 對 DeepSeek-V4.1-Flash | `kv_cache_seven_charts.md:7`    |

> **BD 說法**
>
> 30 秒：「模型回答問題時，要一直回頭看前面的內容，這份『記憶』就存在 GPU 顯存裡，對話越長越大。所以長對話和多人同時使用，吃的是顯存容量和頻寬，不只是算力。」
>
> 客戶說「為什麼聊越久越慢、越貴？」你回：「對話越長，模型每生一個字要讀的記憶越多。我們可以用快取、壓縮和分層儲存來控制成本。」

> **面試要點**
>
> 問：*Why is LLM inference memory-bound, and what does the KV cache have to do with it?*
>
> 答題要素：decode 每步只算一個 token 卻要讀全部 KV 與權重、算術強度低；KV 隨長度與 batch 線性成長；GQA、MLA 等如何降低每 token 成本。常見誤區：說「推理受算力限制」。

<div class="pb"></div>

## W09D03｜PagedAttention 與前綴快取：同樣的卡，多擠出併發

> **一句話**
>
> PagedAttention 把作業系統的分頁搬到 GPU 上，KV 不再預留一大塊；前綴快取讓開頭相同的請求不必重算。兩者都在不加卡的情況下多擠出併發。

### 重點

1. **預分配的兩種浪費**：按最大可能長度預留，實際用不到；短請求先結束，留下塞不進新請求的空洞（`02_paged_attention.md:47-49`）。
2. **怎麼做**：把 KV 切成固定大小的 block，用軟體實作的 block table 映射，用多少分配多少（`02_paged_attention.md:73-80`）。
3. **效果**：vLLM 論文中，舊系統 KV 有效利用率 20.4%～38.2%，PagedAttention 約 100%，同顯存下併發 2～4 倍（`02_paged_attention.md:148-155`）。
4. **前綴快取**：系統提示、範例、RAG 文件、多輪對話常重複；但必須從序列開頭連續匹配，一塊沒命中，後面全部重算（`02_prefix_caching.md:7-10,51-55`）。
5. **vLLM 內建快取的限制**：只在 GPU 顯存、實例之間不共享、重啟就丟，所以需要 LMCache 這類外部快取系統（`02_prefix_caching.md:197-203`）。

### 關鍵數字

| 項目                           | 數值                        | 口徑                    | 出處                              |
| ------------------------------ | --------------------------- | ----------------------- | --------------------------------- |
| 例子：Llama-2 70B、40 GB 給 KV | 預分配 16 路 → 分頁約 40 路 | 估算，平均長度 3000     | `02_paged_attention.md:159-171`   |
| 吞吐提升                       | 約 2.5 倍                   | 同上估算                | `02_paged_attention.md:173`       |
| 即使事先知道輸出長度           | 預留浪費仍占 61.8%          | vLLM 論文 Table 1       | `02_paged_attention.md:155`       |

> **BD 說法**
>
> 30 秒：「同樣的 GPU，只是換一種存記憶的方法，能同時服務的人數就能多兩到四倍。這是 vLLM 這類推理引擎的核心價值，也是我們建議客戶先調軟體、再加卡的原因。」
>
> 客戶說「我們的服務每個請求都帶很長的系統提示」，你回：「這正是前綴快取的甜蜜點。只要系統提示放在最前面、內容不變，就能跳過重算，首字延遲會明顯下降。」

> **面試要點**
>
> 問：*Explain PagedAttention to a CTO in 30 seconds.*
>
> 答題要素：預留浪費與碎片、借用作業系統分頁、利用率接近 100%、併發 2～4 倍；不出現 block table 這類詞。常見誤區：講成「壓縮 KV」，其實是改存法。

<div class="pb"></div>

## W09D04｜Chunked Prefill、推測解碼與 CUDA Graph

> **一句話**
>
> 三招都在處理推理排程的痛點：長 prompt 別一次算完卡住別人；讓小模型先猜幾個字；把一連串 kernel 錄成一張圖重播。

### 重點

1. **兩個階段性質相反**：prefill 一次處理全部輸入，受算力限制；decode 每步一個 token，受記憶體限制（`01_vllm_chunked_prefill.md:17-19`）。
2. **一次 prefill 的代價**：32K token 的 prompt 一次要占 2000 個 block，並阻塞其他請求的 decode，使用者盯著空白畫面等（`01_vllm_chunked_prefill.md:23-39`）。
3. **Chunked Prefill**：切成例如 2048 token 的小塊，和 decode 交替執行；chunk 大小要是 block 大小的整數倍（`01_vllm_chunked_prefill.md:43-53,112-119`）。
4. **推測解碼**：小模型一次猜 K 個 token，大模型一次驗證；猜錯的 token 已經寫入 KV，要回滾（`02_vllm_spec_decode.md:3,19-31`）。
5. **CUDA Graph**：把 kernel 啟動錄成靜態圖重播，decode 延遲降 20%～40%；但 block table 是動態的，vLLM 用 Full 與 Piecewise 兩條路調和（`01_vllm_cuda_graph.md:3,31-40`）。

### 關鍵數字

| 項目                       | 數值              | 口徑                 | 出處                              |
| -------------------------- | ----------------- | -------------------- | --------------------------------- |
| 32K prompt 的 block 數     | 2000 個           | block 大小 16        | `01_vllm_chunked_prefill.md:29`   |
| CUDA Graph 降 decode 延遲  | 20%～40%          | 原文概略值           | `01_vllm_cuda_graph.md:3`         |
| vLLM V1 預設模式           | FULL_AND_PIECEWISE | 純 decode 用 Full，混合用 Piecewise | `01_vllm_cuda_graph.md:40` |

> **BD 說法**
>
> 30 秒：「推理服務最常被抱怨的是『有人丟一份長文件進來，大家都變慢』。現在的引擎會把長文件切小塊、和其他人的回答交錯處理，再加上推測解碼和預錄執行圖，讓延遲更穩。」
>
> 客戶說「長文件一進來，其他使用者都卡住」，你回：「這是 prefill 一次算太多。開啟 chunked prefill 並調整每步的 token 預算，就能讓其他人的回答不中斷。」

> **面試要點**
>
> 問：*What problem does chunked prefill solve, and what does it cost?*
>
> 答題要素：避免長 prefill 阻塞 decode、平滑 block 分配高峰；代價是長 prompt 自己的 TTFT 可能變長、前綴快取只在第一塊查找。常見誤區：說它「讓 prefill 變快」。

<div class="pb"></div>

## W09D05｜PD 分離與 KV 傳輸：拆開的代價

> **一句話**
>
> Prefill 要算力、decode 要頻寬，拆到不同機器各取所需。代價是 KV 要跨機器搬，搬得慢就直接加在首字延遲上。

### 重點

1. **為什麼拆**：prefill 受算力限制、decode 受記憶體限制，綁在同一張卡上互相妥協：算力浪費在 decode 空轉，顯存被 prefill 的 KV 高峰撐滿（`01_disaggregated_prefill_kv_transfer.md:17-19`）。
2. **代價**：LLaMA-2 70B 每 token 320 KB，32K prompt 約 10 GB；經 PCIe 5.0 約 156 ms，經 400 Gbps RDMA 約 200 ms，都加在 TTFT 上（`01_disaggregated_prefill_kv_transfer.md:23-25`）。
3. **三個設計維度**：誰發起（Push 或 Pull）、何時傳（算完再傳、逐層流水、用時再拉）、傳什麼（完整或增量）。逐層流水最常用（`01_disaggregated_prefill_kv_transfer.md:31-58`）。
4. **三種實作**：vLLM KV Connector 只定義介面、可插拔；LMCache 用 Push；Mooncake 用 Pull 加快取、全域排程，適合數十節點的大規模（`01_disaggregated_prefill_kv_transfer.md:127-134`）。
5. **交接優化四條軸**：壓縮（少傳）、重疊（藏進計算）、複用（不傳）、隔離（不干擾計算），另有容錯軸（`02_pd_state_handoff_optimization_map.md:21-29`）。

### 關鍵數字

| 項目                     | 數值           | 口徑                          | 出處                                          |
| ------------------------ | -------------- | ----------------------------- | --------------------------------------------- |
| 32K prompt 的 KV         | 約 10 GB       | LLaMA-2 70B，FP16             | `01_disaggregated_prefill_kv_transfer.md:23`  |
| 傳輸時間：PCIe 5.0／RDMA | 約 156／200 ms | 理論，RDMA 以 400 Gbps 網卡計 | `01_disaggregated_prefill_kv_transfer.md:23`  |
| 最常用策略               | 逐層流水       | 傳輸部分被計算隱藏            | `01_disaggregated_prefill_kv_transfer.md:54`  |

> **BD 說法**
>
> 30 秒：「PD 分離是把『讀題』和『作答』分給不同的機器，各自用最適合的硬體。好處是兩邊都不浪費，但中間要搬大量資料，所以必須搭配高速網路，否則第一個字會變慢。」
>
> 客戶說「PD 分離一定比較好嗎？」你回：「不一定。長輸入、高併發時收益明顯；短對話或沒有 RDMA 網路時，搬運成本可能吃掉好處，我們先用您的流量估算。」

> **面試要點**
>
> 問：*When does prefill-decode disaggregation pay off?*
>
> 答題要素：長 prompt、高併發、兩階段資源錯配明顯；需要 RDMA；傳輸要逐層流水藏進計算。常見誤區：把它當成一律開啟的最佳實踐。

<div class="pb"></div>

## W10D01｜Token 經濟：從算力房東到產品製造商

> **一句話**
>
> 單價三年跌約 140 倍、用量兩年漲約 1400 倍。資料中心從「算力房東」變成「產品製造商」，賺錢只靠兩件事：把產能做上去、讓 token 更值錢。

### 重點

1. **剪刀差**：每百萬 token 的輸出單價三年約跌 140 倍；中國日均 token 消耗兩年約漲 1400 倍（`talk-illustrated.md:29`）。
2. **房東對製造商**：賣 GPU 小時，利用率 30%～50%、毛利 20%～30%、回本 3～5 年；賣 token，利用率 80% 以上、毛利 40%～50%、回本約 2 年（`talk-illustrated.md:51`）。
3. **收入公式**：年產出 = 卡數 × 單卡吞吐 × 時間 × 利用率，收入 = 年產出 × 單價。卡數和時間是錢能解決的，吞吐和單價才是本事（`talk-illustrated.md:61`）。
4. **成本結構**：以 128 節點 H20 白皮書為例，折舊 60%、電費 8%、網路 10%、人力頻寬 10%、軟體 10%。AI 工廠不吃電，吃折舊（`talk-illustrated.md:62`）。
5. **用量反彈**：OpenAI 降價 80%，兩週調用量 14 倍、收入 +34%；Agent 一件事要調用模型 10～20 次，token 用量是一般對話的 5～30 倍（`talk-illustrated.md:126`）。

### 關鍵數字

| 項目                        | 數值                         | 口徑                        | 出處                          |
| --------------------------- | ---------------------------- | --------------------------- | ----------------------------- |
| 價格瀑布                    | GPT-4 $60 → Qwen3.8-Flash $0.43 | 每百萬 token，2023-03～2026-08 | `talk-illustrated.md:110`  |
| 全市場平均成交價            | 每百萬 token 0.97 美元       | Silicon Data 指數           | `talk-illustrated.md:114`     |
| 數據口徑                    | 2026 年 8～9 月              | 廠商宣傳口徑已在原文標註    | `talk-illustrated.md:152`     |

> **BD 說法**
>
> 30 秒：「token 價格一直在跌，但用量漲得更快，整個市場是變大的。賺錢的關鍵有兩個：同一張卡產出更多 token，以及做出更值錢的 token，例如更長的上下文、更穩的服務品質。」
>
> 客戶說「價格戰這麼兇，做推理還能賺錢嗎？」你回：「能，關鍵在單卡吞吐和利用率。成本裡折舊占六成，同一張卡多產出一倍，單位成本就砍半。」

> **面試要點**
>
> 問：*Walk me through the unit economics of selling tokens versus selling GPU hours.*
>
> 答題要素：收入四個乘數、成本以折舊為主、利用率是第一槓桿、用量的傑文斯效應；所有數字標日期。常見誤區：以為電費是主要成本。

<div class="pb"></div>

## W10D02｜單位經濟：一張卡一年能賺多少

> **一句話**
>
> 用 DeepSeek 官方數據拆帳，一張卡一年收入約 33 萬美元，扣折舊和電費後單卡營運利潤率約 93%～96%。但這只是單卡層面，不是公司淨利。

### 重點

1. **官方生產參數**：prefill 每卡 60K tps、含快取命中 1.5M tps，命中率 96%，平均輸入 77K token；decode 每卡 14K tps；P:D 約 1:1；平均每卡每小時收入 38 美元（谷價）（`deepseek_inference_cluster_unit_economics.md:17-28`）。
2. **單卡帳**：38 美元 × 8,760 小時 ≈ 33 萬美元／年（`deepseek_inference_cluster_unit_economics.md:87`）。
3. **成本假設**：全棧 capex 每卡 3～4 萬美元；4 年折舊利潤率約 96%，2 年約 93%（`deepseek_inference_cluster_unit_economics.md:90-95`）。
4. **口徑**：93%～96% 只扣折舊與電費，不含銷售、研發、管理，也不是淨利；而且前提是長輸入、高命中、滿載（`deepseek_inference_cluster_unit_economics.md:9,106`）。
5. **API 成本估算**：輸入成本 = 輸入 token × [命中率 × 命中單價 + (1 − 命中率) × 未命中單價]，再加輸出與搜尋費用（`llm_api_pricing_analysis.md:185-190`）。

### 關鍵數字

| 項目                       | 數值                         | 口徑                             | 出處                                 |
| -------------------------- | ---------------------------- | -------------------------------- | ------------------------------------ |
| H100 每百萬 token 硬體成本 | 輸入約 7.89 ¥、輸出約 12.63 ¥ | 理想峰值、利用率 55%，邊際成本下限 | `llm_api_pricing_analysis.md:319-329` |
| 硬體成本假設               | 每卡每月 ¥45,000             | H100 預留實例折中值              | `llm_api_pricing_analysis.md:309`    |
| 牌價減半                   | 利潤率約降到 86%             | 用量不變的敏感性分析             | `deepseek_inference_cluster_unit_economics.md:140` |

> **BD 說法**
>
> 30 秒：「把推理做好，一張卡的收入可以是它成本的十幾倍以上。關鍵前提是高利用率和高快取命中率，所以我們賣的不只是卡，還有讓卡跑滿、命中率拉高的軟體與調校。」
>
> 客戶說「對手的加速卡便宜 40%」，你回：「卡價只是成本的一部分。我們一起算每百萬 token 的成本：吞吐、利用率和命中率差一點，單位成本差的就不只 40%。」

> **面試要點**
>
> 問：*A customer says the competitor's accelerator is 40% cheaper. How do you reframe?*
>
> 答題要素：從卡價轉到每百萬合格 token 成本；列出吞吐、利用率、命中率、軟體成熟度四個變數；提議用客戶負載實測。常見誤區：直接降價。

<div class="pb"></div>

## W10D03｜集群產能：Goodput 與品質承諾

> **一句話**
>
> 能賣的不是原始吞吐，而是「成功且體驗達標」的 token。品質承諾決定產能上限，再換算成老闆看得懂的四個數。

### 重點

1. **SLO Goodput**：每秒「成功且體驗達標」的請求所產出的輸出 token。原始吞吐還在漲、Goodput 卻轉跌，就是容量見頂的訊號（`cluster-capacity-measurement.md:30-35`）。
2. **跨模型只比錢**：比較兩個模型或叢集，用「每百萬合格 token 成本」，不用 token 數（`cluster-capacity-measurement.md:40`）。
3. **品質承諾全用 P99**：TTFT 依請求長度分檔、字間隔 ITL 的 P99 小於 100 ms、成功率至少 99.95%、達標率至少 99%，都是示例量級（`cluster-capacity-measurement.md:44-52`、`talk-illustrated.md:68`）。
4. **可售產能**：品質承諾剛好守住的那個工作點上的 Goodput，對應的請求到達率記作 λ_slo_max（`cluster-capacity-measurement.md:65-69`）。
5. **給老闆的四個數**：單卡產能、叢集日上限（× 卡數 × 86400）、日產值、能支撐的業務量（`cluster-capacity-measurement.md:79-82`）。

### 關鍵數字

| 項目               | 數值                          | 口徑                 | 出處                                  |
| ------------------ | ----------------------------- | -------------------- | ------------------------------------- |
| ITL 承諾           | P99 小於 100 ms               | 示例量級，按業務調整 | `cluster-capacity-measurement.md:49`  |
| 達標率             | 至少 99%，逐檔承諾            | 示例量級             | `cluster-capacity-measurement.md:52`  |
| 壓測工具           | NVIDIA AIPerf（Apache 2.0）   | 開源                 | `cluster-capacity-measurement.md:88`  |

> **BD 說法**
>
> 30 秒：「我們對外賣的是一個承諾：您的每個請求都快而穩；對內考核的是一個數字：守住承諾的前提下，每天能產出多少合格 token。硬灌流量刷出來的吞吐，是正在流失的使用者。」
>
> 客戶說「你們說一台能跑多少 token？」你回：「我會給您在 P99 延遲承諾下的數字，而不是極限吞吐。這個數字才能直接換算成您能服務多少使用者。」

> **面試要點**
>
> 問：*How would you define and measure sellable capacity for an inference cluster?*
>
> 答題要素：Goodput 的定義、P99 承諾、λ_slo_max、換算成四個商業數字、用 AIPerf 壓測。常見誤區：報極限吞吐。

<div class="pb"></div>

## W10D04｜容量規劃：KV 池、ROI 與記憶體分層

> **一句話**
>
> 併發上限由 HBM 裡的 KV 池決定，不是由算力決定；上下文翻倍，併發減半。KV 快取與分層能多撐併發，但每種方案都有先決條件。

### 重點

1. **公式**：併發數 ≤ KV 池總 token 數 ÷ 平均序列長度（輸入加輸出）（`01_hbm_kv_pool_concurrency.md:27-29`）。
2. **例子**：Llama-3-70B 每 token 320 KiB；每卡留 60 GiB 給 KV 約 19 萬 token，TP8 共約 157 萬 token。32K 上下文約 48 路、128K 只剩 12 路（`01_hbm_kv_pool_concurrency.md:21`）。
3. **MLA 省很多**：DeepSeek-V3 每 token 約 68.6 KiB，一個 128K 請求約 9 GB（`01_hbm_kv_pool_concurrency.md:23`）。
4. **KV 快取的 ROI**：TTFT 大幅降低、prefill 成本大降、實際可承載併發約 2 倍以上；代價是系統複雜度顯著增加。數字來自 LMCache 官方 benchmark（`02_kv_cache_roi.md:40-54`）。
5. **分層與系統**：LMCache 分 L1 GPU 與 CPU、L2 點對點、L3 本地磁碟與 GDS、L4 遠端共享；Mooncake 在 Kimi 生產環境多處理 107%～115% 請求（`01_lmcache_overview.md:15-28`、`01_mooncake_architecture.md:12`）。

### 關鍵數字

| 項目                          | 數值               | 口徑                      | 出處                                     |
| ----------------------------- | ------------------ | ------------------------- | ---------------------------------------- |
| 上下文翻倍                    | 併發減半           | 估算，預留比例因部署而異  | `01_hbm_kv_pool_concurrency.md:21`       |
| Mooncake 有效容量提升         | 59%～498%          | 論文，真實 trace，對比基線 | `01_mooncake_architecture.md:11`        |
| 記憶體分層四種拆法            | 去搬運、挪計算、並帳本、重排調度 | 四篇論文自測，基線各異 | `01_memory-tiering-overview.md:13-16,25` |

> **BD 說法**
>
> 30 秒：「要買幾張卡，先問兩個問題：上下文多長、同時幾個人。顯存裡能放的記憶總量是固定的，上下文翻倍，能同時服務的人就減半。快取和分層儲存可以再多撐一些，但要搭配對的軟體。」
>
> 客戶說「我們要 2000 人同時用 70B 模型，要幾張卡？」你回：「請給我平均上下文長度和輸出長度。我用 KV 池的公式算出每卡併發，再乘上 85% 的運維安全係數。」

> **面試要點**
>
> 問：*A customer wants to serve a 70B model to 2,000 concurrent users. Sketch the sizing logic.*
>
> 答題要素：權重記憶體、每 token KV、每卡可用 KV 池、平均序列長度、運維係數；再談 GQA、MLA、FP8 KV 與快取如何改變答案。常見誤區：只用 TFLOPS 估算。

<div class="pb"></div>

## W10D05｜B300 部署實務與 HBF：新硬體與新介質

> **一句話**
>
> 新硬體上線先過三道門檻；容量規劃用可用值。新介質 HBF 便宜在容量、貴在頻寬：最便宜的每 GB，可能是最貴的每 token。

### 重點

1. **三道門檻**：B300 是 SM103，`sm_100a` 編出的程式不能直接跑；B300 不支援 INT8，量化只能走 FP8 或 NVFP4；vLLM 映像標籤在 v0.20.0 前後意義相反（`b300-deployment-and-kv-cache.md:22-34`）。
2. **顯存口徑**：288 是卡規格、279 是 NVL72 可用、270 是 HGX 可用；vLLM 的 `gpu_memory_utilization` 預設 0.92，分母是總顯存（`b300-deployment-and-kv-cache.md:246-261`）。
3. **KV 量化**：官方推薦 `fp8_e4m3`；FP4 比 BF16 多放約 3.56 倍 token。反量化若沒和 attention kernel 融合，會慢到抵消收益（`b300-deployment-and-kv-cache.md:269-280`）。
4. **HBF 是什麼**：3D NAND 像 HBM 一樣堆疊、和計算晶片同封裝。同成本下，HBM 方案 288 GB、22 TB/s，全 HBF 方案 4,096 GB、12.8 TB/s；每 GB 分到的頻寬 HBM 是 HBF-G2 的 25 倍（`hbf-vs-hbm.md:13,33-35`）。
5. **成本公式**：記憶體成本 = 每 GB 單價 × max（容量需求，頻寬需求 ÷ 每 GB 頻寬）。HBF 只贏在低頻寬需求的區間，例如小 batch 的 MoE（`hbf-vs-hbm.md:45-55,272-273`）。

### 關鍵數字

| 項目                          | 數值                          | 口徑                          | 出處                                        |
| ----------------------------- | ----------------------------- | ----------------------------- | ------------------------------------------- |
| GB300 每卡 KV 池              | 約 176 GB                     | 實測，DeepSeek-R1 NVFP4       | `b300-deployment-and-kv-cache.md:523`       |
| 136K 快取 token 的併發        | 約 40 路／卡，85% 運維 36 路  | 實測；GB200 約 24 路          | `b300-deployment-and-kv-cache.md:524-526`   |
| HBF 結論                      | 是容量點，不是便宜的 HBM      | Hot Chips 2026 tutorial       | `hbf-vs-hbm.md:19`                          |

> **BD 說法**
>
> 30 秒：「新卡到貨前，我們會先確認三件事：程式有沒有為新架構編譯、量化格式支不支援、映像版本對不對。容量規劃一律用整機可用值，不用卡規格。」
>
> 客戶說「HBF 很便宜，是不是可以取代 HBM？」你回：「HBF 便宜在容量，頻寬只有 HBM 的一小部分。推理需要大量頻寬時，買便宜容量反而會更貴，它適合低頻寬需求的特定場景。」

> **面試要點**
>
> 問：*Is HBF a cheaper HBM? Answer with the cost formula.*
>
> 答題要素：成本由 max（容量，頻寬 ÷ α）決定；頻寬受限時會買到大量死容量；只在低頻寬需求區間划算。常見誤區：只比每 GB 單價。

<div class="pb"></div>

## 模組三自我檢測（15 題）

閉卷作答，每題寫一兩句，填上 1～5 的信心分數。做完翻到下一頁對答案。

| #   | 題目                                                                       | 我的答案 | 信心 |
| --- | -------------------------------------------------------------------------- | -------- | ---- |
| 1   | Transformer 得到了什麼、犧牲了什麼？                                       |          |      |
| 2   | 為什麼 RAG 用獨立的 embedding 模型？RoPE 解決什麼問題？                    |          |      |
| 3   | Chinchilla 的經驗法則是什麼？DeepSeek-V3 的總參數與啟用參數各多少？        |          |      |
| 4   | 70B 模型的權重在 FP32、FP16、INT8、INT4 下各約多少 GB？                    |          |      |
| 5   | 跑分的三個陷阱是什麼？                                                     |          |      |
| 6   | 哪些並行方式需要 NVLink？哪些可以跨節點？                                   |          |      |
| 7   | 為什麼只快取 K 和 V，不快取 Q？KV 的兩行公式是什麼？                       |          |      |
| 8   | PagedAttention 解決哪兩種浪費？效果約多少？                                 |          |      |
| 9   | Chunked Prefill 解決什麼問題？                                             |          |      |
| 10  | PD 分離的主要代價是什麼？32K prompt 的 KV 約多大？                          |          |      |
| 11  | 賣 GPU 小時和賣 token，利用率、毛利、回本期各差多少？                       |          |      |
| 12  | DeepSeek 單卡營運利潤率 93%～96% 是什麼口徑？                               |          |      |
| 13  | 什麼是 SLO Goodput？給老闆的四個數是什麼？                                 |          |      |
| 14  | 併發上限的公式是什麼？上下文翻倍會怎樣？                                    |          |      |
| 15  | B300 上線的三道門檻是什麼？HBF 為什麼不是便宜的 HBM？                       |          |      |

<div class="pb"></div>

## 自我檢測參考答案

1. 得到：訓練完全平行、任意距離一步可達。犧牲：推理仍串行、注意力 O(n²)、KV Cache 線性成長。（W08D01）
2. 檢索用獨立模型維度低、成本極低、為相似度訓練；RoPE 把位置旋進 Q 與 K，讓模型知道相對位置，並能外推到更長上下文。（W08D02）
3. 參數與資料同比例，每參數約 20 個 token。DeepSeek-V3 總參數 671B，每次啟用 37B。（W08D03）
4. 約 280、140、70、35 GB，只算權重。（W08D04）
5. 資料污染、Prompt 敏感、維度錯配。（W08D05）
6. 張量並行與 MoE 需要 NVLink；資料並行可以跨節點走 IB。（W09D01）
7. Q 只用一次，K 與 V 每步都要重讀。每 token = 2 × 每元素位元組 × 層數 × KV 頭數 × 頭維度；總量再乘序列長度與 batch。（W09D02）
8. 預留浪費與外部碎片。利用率從 20%～38% 到約 100%，同顯存併發 2～4 倍。（W09D03）
9. 長 prompt 一次 prefill 會占用大量 block 並阻塞其他請求的 decode；切塊後與 decode 交替。（W09D04）
10. KV 要跨機器搬，搬運時間加在 TTFT 上。LLaMA-2 70B 的 32K prompt 約 10 GB。（W09D05）
11. GPU 小時：利用率 30%～50%、毛利 20%～30%、回本 3～5 年。Token：利用率 80% 以上、毛利 40%～50%、回本約 2 年。（W10D01）
12. 單卡層面，只扣折舊與電費，不含銷售研發管理，也不是淨利；前提是長輸入、高命中、滿載。（W10D02）
13. 每秒成功且體驗達標的請求產出的輸出 token。四個數：單卡產能、叢集日上限、日產值、支撐業務量。（W10D03）
14. 併發數 ≤ KV 池總 token 數 ÷ 平均序列長度。上下文翻倍，併發減半。（W10D04）
15. SM103 編譯目標、不支援 INT8、vLLM 映像標籤反轉。HBF 每 GB 分到的頻寬遠低於 HBM，頻寬受限時會買到大量死容量。（W10D05）

**計分**：答對 12 題以上，進入模組四。「高信心但答錯」的題回到對應頁重讀，三天後再測一次。

<div class="pb"></div>

## 出處索引與待查清單

本書所有數字都來自 AI-fundamentals repo，行號以 2026-11-10 的版本為準。上游文章為簡體中文。

| 檔名                                                                            | 完整路徑                                                                |
| ------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `transformer_architecture.md`                                                   | `06_llm_theory_and_fundamentals/llm_basic_concepts/transformer/`        |
| `llm_token_intro.md`                                                            | `06_llm_theory_and_fundamentals/llm_basic_concepts/token/`              |
| `embedding.md`                                                                  | `06_llm_theory_and_fundamentals/llm_basic_concepts/embedding/`          |
| `positional_encoding.md`                                                        | `06_llm_theory_and_fundamentals/llm_basic_concepts/positional_encoding/` |
| `scaling_laws.md`、`test_time_scaling.md`                                       | `06_llm_theory_and_fundamentals/llm_basic_concepts/scaling_laws/`       |
| `llm_architecture_evolution.md`、`kv_cache_seven_charts.md`                     | `06_llm_theory_and_fundamentals/llm_basic_concepts/architecture_evolution/` |
| `mixture_of_experts_moe_visual_guide.zh-CN.md`                                  | `06_llm_theory_and_fundamentals/llm_basic_concepts/moe/`                |
| `visual_guide_to_quantization.md`                                               | `06_llm_theory_and_fundamentals/llm_basic_concepts/quantization/`       |
| `llm_file_formats_complete_guide.md`、`llm_evaluation.md`、`llm_hallucination_and_mitigation.md` | `06_llm_theory_and_fundamentals/llm_basic_concepts/` 下各子目錄 |
| `入门级/讲稿.md`                                                                 | `10_ai_related_course/ai_infra_lecture/`                                |
| `01-kv-cache-basics/syllabus.md`                                                | `10_ai_related_course/kv_cache_course/`                                 |
| `nvlink_intro.md`                                                               | `01_hardware_architecture/nvlink/`                                      |
| `03_topology_aware_scheduling.md`                                               | `03_ai_cluster_ops/04_gpu_scheduling/`                                  |
| `一文入门垂域模型SFT微调.md`、`miles-train-rollout-alignment.md`                  | `05_model_training_and_fine_tuning/` 下各子目錄                         |
| `01_kv_cache_basics.md`、`02_paged_attention.md`、`04_why_only_kv.md`           | `09_inference_system/kv_cache/01_concepts/01_basic/`                    |
| `02_prefix_caching.md`                                                          | `09_inference_system/kv_cache/01_concepts/02_prefix_caching/`           |
| `01_vllm_chunked_prefill.md`、`02_vllm_spec_decode.md`                          | `09_inference_system/kv_cache/01_concepts/03_scheduling/`               |
| `01_vllm_cuda_graph.md`                                                         | `09_inference_system/kv_cache/01_concepts/04_execution/`                |
| `01_disaggregated_prefill_kv_transfer.md`、`02_pd_state_handoff_optimization_map.md` | `09_inference_system/kv_cache/01_concepts/08_pd_transfer/`         |
| `01_hbm_kv_pool_concurrency.md`、`02_kv_cache_roi.md`                           | `09_inference_system/kv_cache/01_concepts/10_capacity_planning/`        |
| `01_lmcache_overview.md`、`01_mooncake_architecture.md`                         | `09_inference_system/kv_cache/02_systems/` 下各子目錄                   |
| `01_memory-tiering-overview.md`                                                 | `09_inference_system/kv_cache/04_memory_tiering/`                       |
| `deepseek_inference_cluster_unit_economics.md`、`llm_api_pricing_analysis.md`   | `09_inference_system/cost_analysis/`                                    |
| `b300-deployment-and-kv-cache.md`                                               | `09_inference_system/deployment/`                                       |
| `hbf-vs-hbm.md`                                                                 | `09_inference_system/`                                                  |
| `talk-illustrated.md`、`cluster-capacity-measurement.md`                        | `99_misc/token_factory_talk/`                                           |
| `01_syllabus.md`                                                                | `00_study_plan/`                                                        |

**待查，請勿寫進對外文件**：

- 價格、市佔與用量數字（140 倍、1400 倍、0.97 美元、各家牌價）多為 2026-08～10 口徑，變動很快，投遞前請統一複核。
- DeepSeek 單卡利潤率的成本端是作者估算（capex 每卡 3～4 萬美元、谷價電），不是官方數字。
- LMCache、llm-d、Mooncake 的倍數多為廠商或論文自測，基線各不相同。
- 管線並行（PP）與專家並行（EP）的通訊細節，repo 沒有完整原文，請讀課綱外部書目 T4。
