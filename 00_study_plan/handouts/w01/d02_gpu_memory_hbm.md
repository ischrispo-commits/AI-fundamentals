# W01D02｜GPU 記憶體層級與 HBM：為什麼顯存決定推理能跑多大

| 項目     | 內容                                                                                                                                                                                                                                         |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 週／日   | 第 1 週・第 2 天（2026-11-17）                                                                                                                                                                                                                |
| 核心問題 | 資料在 GPU 裡從哪一層走到哪一層？HBM 憑什麼用較低的時脈換到更高的頻寬？                                                                                                                                                                        |
| 預計時間 | 70 分鐘（含課後提取測驗）                                                                                                                                                                                                                     |
| 先修     | W01D01-K2（warp 為什麼是 32）、W01D01-K4（block 不跨 SM）                                                                                                                                                                                     |
| 來源文章 | [GPU 記憶體](../../../01_hardware_architecture/nvidia/understand_gpu_architecture/02_gpu_memory.md)、[HBM 演進](../../../01_hardware_architecture/performance/01_hbm_evolution.md)、[A100 架構實例 §2、§4](../../../01_hardware_architecture/nvidia/understand_gpu_architecture/07_a100_architecture.md) |
| 今日受眾 | 二 工程師                                                                                                                                                                                                                                     |

## 0. 先想再讀（3 題，不要翻資料，各寫一兩句）

1. 一張 GPU 上，哪一層快取是所有 SM 共用的？資料從主機搬進來時，第一站落在哪裡？
2. 「RTX 5090 顯存頻寬 1.79 TB/s，A100 是 2.0 TB/s，差不多。」這兩個數字能直接拿來比嗎？少看了什麼？
3. HBM 的時脈遠低於 GDDR，為什麼總頻寬反而更高？

## 1. 今天的情境

一家做企業文件問答的新創，CTO 在採購會議上說：「我查過了，RTX 5090 的顯存頻寬 1.79 TB/s，A100 80GB 才 2.0 TB/s，只差 14%。價錢差那麼多，為什麼要買資料中心卡？」

他的 ML 工程師接著補刀：「而且我上週用 `cudaMemcpy` 實測 A100，只量到 818 GB/s，連規格的一半都不到，規格根本灌水。」

兩個人都拿到了真實數字，結論卻都錯了。CTO 只比了一個峰值，沒看位寬、容量和快取沒命中時的行為；工程師的量法本身就量不到 HBM 的真實頻寬。今天要搞清楚的就是：GPU 的資料怎麼一層層走，HBM 的頻寬從哪裡來，以及怎麼量才對。

## 2. 核心概念（具體 → 抽象）

### 2.1 記憶體層級：由近到遠

先看一個 SM 手邊有什麼：V100 的每個 SM 有 65536 個 4-byte 暫存器（`02_gpu_memory.md:11`）；A100 也是 65536 × 32-bit，外加 128 KB 可配置的 L1／shared memory（`07_a100_architecture.md:44-46`）。所有 SM 共用一塊 L2：V100 是 6 MB，A100 擴大到 40 MB（`01_hbm_evolution.md:123-124`）。

```mermaid
flowchart TD
    R["Register file<br/>每 SM 65536 個 4-byte 暫存器"] --> L1["L1 cache 與 shared memory<br/>同一塊物理記憶體，比例可調"]
    L1 --> L2["L2 cache<br/>唯一被所有 SM 共享，A100 40 MB"]
    L2 --> G["Global memory<br/>HBM 或 GDDR，含 local、texture、constant 區"]
    P["PCIe 或 NVLink 進出 device 的資料"] --> L2
```

*圖：GPU 記憶體由近到遠，主機資料先進 L2（來源 `02_gpu_memory.md:32,46-48,63-65`）*

定義：暫存器 → L1／shared memory（同一塊物理記憶體）→ L2（唯一全 SM 共享）→ global memory。local、texture、constant 都是 global 裡的特殊區域（`02_gpu_memory.md:46-48,63-65`）。和 CPU 相比，GPU 除了共享 L2 之外沒有更多層快取，總快取量比 CPU 小（`02_gpu_memory.md:15`）。和 W01D01-K2 相連：register file 分 32 個 bank，一個 warp 的 32 個 thread 各占一個 bank（`02_gpu_memory.md:46`）。

### 2.2 L2 是資料進出 device 的關口

資料經 PCIe 或 NVLink 進出 GPU 時，都要經過 L2，進來的資料再從 L2 進入 global memory（`02_gpu_memory.md:32,63`）。L2 與 HBM 頻寬的比例逐代變化：V100 6 MB 配 900 GB/s，A100 40 MB 配 2039 GB/s，H100 50 MB 配 3350 GB/s，RTX 5090 則是 96 MB 配 1792 GB/s（`01_hbm_evolution.md:123-127`）。

定義：L2 越大，越能掩蓋 HBM 延遲，中等大小的矩陣可以整個留在快取裡做完（`01_hbm_evolution.md:131`）。但 L2 只在命中時有用：RTX 5090 的 GDDR7 在 L2 命中時約 1341 GB/s，一旦要讀 DRAM，窄位寬立刻成為瓶頸（`01_hbm_evolution.md:140`）。

### 2.3 HBM vs GDDR：位寬換頻率

A100 的 HBM2e 是 5120-bit、1593 MHz；RTX 5090 的 GDDR7 是 512-bit、14001 MHz。位寬差 10 倍，頻率差 8.8 倍，相乘後 A100 的理論頻寬只高 14%（`01_hbm_evolution.md:74-78`）。

定義：HBM 走位寬優先，每個堆疊 1024-bit 起跳，時脈 1.2～3.2 GHz；GDDR 走頻率優先，32-bit 介面，14～28 GHz（`01_hbm_evolution.md:25-27`）。HBM 每 bit 功耗約 3.5 pJ，GDDR 約 7 pJ（`01_hbm_evolution.md:29`）。能做到這麼寬，靠的是物理結構：DRAM die 以 TSV 垂直堆疊，和 GPU 一起放在矽中介層上，訊號路徑約 1 mm；GDDR 走 PCB 要 20～30 mm（`01_hbm_evolution.md:111-113`）。消費卡用 GDDR 是因為成本敏感（`01_hbm_evolution.md:34`）。

### 2.4 HBM 代際與頻寬公式

代入 A100：5 個堆疊 × 1024 bits × 1.593 GHz × 2（DDR）÷ 8 = 2039 GB/s（`01_hbm_evolution.md:55`）。

```mermaid
timeline
    title HBM 代際與代表 GPU 的總頻寬
    HBM2 : V100 4 堆疊 900 GB/s
    HBM2e : A100 5 堆疊 2039 GB/s
    HBM3 : H100 6 堆疊 3.35 TB/s
    HBM3e : H200 8 堆疊 4.8 TB/s : B200 8 堆疊 8.0 TB/s
```

*圖：堆疊數與每堆疊頻寬一起往上走（來源 `01_hbm_evolution.md:42-46`）*

定義：總頻寬 = 堆疊數 × 每堆疊頻寬；DDR 的 ×2 已經算在每堆疊頻寬裡，不要重複乘（`01_hbm_evolution.md:50`）。A100 對 V100 的 2.3 倍，來自位寬 +25%（4 → 5 堆疊）乘上每 pin 數據率 +81%（1.76 → 3.19 Gbps）（`01_hbm_evolution.md:62-67`）。原文指出，這和 NVLink 3.0「減少每條鏈路的信號線、增加鏈路數」是同一個設計邏輯（`01_hbm_evolution.md:60`）。

### 2.5 為什麼顯存頻寬決定推理，以及怎麼量才對

估一個例子：序列長度 32K、hidden size 8192、單層、FP16 存 K 和 V，KV Cache 約 1.07 GB，在 A100 上讀一遍約 0.5 ms，而且這個時間隨層數線性放大（`01_hbm_evolution.md:17`）。原文用 2039 GB/s ÷ 312 TFLOPS ≈ 6.5 bytes／千 FLOP 說明頻寬與算力的比例（`01_hbm_evolution.md:12-14`）。這個 312 是 dense 還是稀疏口徑，repo 內兩篇說法不同，明天 W01D03 會細談。

量法也會騙人。同一張 A100，用 `cudaMemcpy` 走 Copy Engine 只到約 818 GB/s（40%），用 SM 驅動的 kernel 讀寫才到約 1453 GB/s（71%）（`01_hbm_evolution.md:79-82`）。情境裡工程師量到的 818，是量法的上限，不是 HBM 的上限。

定義：資料留在 HBM 裡最划算。A100 的 HBM2e 2039 GB/s 對比 PCIe Gen4 的約 28 GB/s，差 73 倍（`01_hbm_evolution.md:137`）。

## 3. 數字與口徑

| 項目 | 數值 | 單位 | 口徑（單向／雙向・dense／sparsity・卡規格／系統可用・廠商／實測・日期） | 來源 file:line |
| ---- | ---- | ---- | ---------------------------------------------------------------------- | -------------- |
| 每 SM 暫存器數：V100／A100 | 65536 | 個 4-byte | 卡規格 | 02_gpu_memory.md:11；07_a100_architecture.md:46 |
| L2 容量：V100／A100／H100／RTX 5090 | 6／40／50／96 | MB | 卡規格；B200 的 96 MB 為第三方微基準口徑，非官方 | 01_hbm_evolution.md:123-129 |
| HBM 總頻寬：V100／A100／H100／H200／B200 | 900／2039／3350／4800／8000 | GB/s | 理論峰值，廠商規格；表中為代表 GPU 的實際配置，非 JEDEC 上限 | 01_hbm_evolution.md:42-48 |
| 位寬與時脈：A100 對 RTX 5090 | 5120-bit 1593 MHz／512-bit 14001 MHz | bit、MHz | 卡規格 | 01_hbm_evolution.md:76-77 |
| 每 bit 功耗：HBM／GDDR | 約 3.5／約 7 | pJ/bit | 原文概略值，非單一型號實測 | 01_hbm_evolution.md:29 |
| 訊號路徑長度：HBM／GDDR | 約 1／20～30 | mm | 原文概略值，說明物理原因 | 01_hbm_evolution.md:113 |
| A100 實測頻寬：Copy Engine／kernel 讀寫 | 約 818／約 1453 | GB/s | 實測，1 GB 資料，分別為理論值 40%／71% | 01_hbm_evolution.md:79-80 |
| HBM 對 PCIe Gen4 | 2039 對約 28 | GB/s | HBM 為理論峰值；28 為原文的 PCIe Gen4 概略值，速查表 x16 單向理論約 31.5 | 01_hbm_evolution.md:137；05_pcie_nvlink_speed_reference.md:16 |
| 單層 KV Cache 例子 | 約 1.07 GB，A100 讀一遍約 0.5 ms | GB、ms | 估算：32K 序列、hidden 8192、FP16、K 加 V、單層 | 01_hbm_evolution.md:17 |

## 4. 常見誤區（3 條）

| 誤區 | 為什麼錯 | 正確說法 |
| ---- | -------- | -------- |
| 「5090 頻寬 1.79 TB/s，A100 2.0 TB/s，差不多，所以等價」 | 只比了峰值。位寬差 10 倍，L2 沒命中時窄位寬就成瓶頸，功耗也約兩倍 | 頻寬峰值接近，但大資料流、功耗與容量都不同（`01_hbm_evolution.md:29,74-78,139-140`） |
| 「`cudaMemcpy` 只量到 818 GB/s，規格灌水」 | Copy Engine 本身只能到約 40% 峰值 | 要用 SM 驅動的 kernel 量，A100 約 1453 GB/s（`01_hbm_evolution.md:79-82`） |
| 「HBM 時脈低，所以比 GDDR 慢」 | HBM 用位寬換頻率，每堆疊 1024-bit | 總頻寬 = 位寬 × 數據率，A100 理論 2039 GB/s 仍高於 5090（`01_hbm_evolution.md:25-27,55`） |

## 5. 四種職缺口徑

- **30 秒・CxO 版**：推理服務能同時接多少使用者、能讀多長的文件，取決於顯存裝得下多少、搬得多快。資料中心卡的顯存是把記憶體晶片直接疊在處理器旁邊，路徑短、通道寬、每 bit 耗電約一半。消費卡在峰值數字上看起來接近，但資料一大就跟不上，而且耗電更高。對您的決策：先估要放多少資料，再談卡的價錢。
- **3 分鐘・工程師版**：GPU 記憶體是 register → L1／shared → L2 → HBM，L2 是唯一全 SM 共享的層，也是 PCIe／NVLink 進出的關口。HBM 用位寬換頻率：A100 五個堆疊共 5120-bit，5 × 1024 × 1.593 GHz × 2 ÷ 8 = 2039 GB/s；GDDR7 是 512-bit 拉到 14 GHz，峰值 1792 GB/s。差別在 L2 沒命中時：窄位寬撐不住大資料流。量測時注意口徑，`cudaMemcpy` 走 Copy Engine 只到約 40%，kernel 讀寫約 71%。邊界：若資料能整塊留在 L2，大 L2 的 5090 可以很快。來源 `01_hbm_evolution.md:25-82,123-140`。
- **TAM・排障問法**：客戶說「我們量 A100 頻寬只有規格的四成，要退貨」。先問三件事：一，用什麼工具量的？若是 `cudaMemcpy` 或 Copy Engine，上限本來就在約 40%。二，資料量多大？太小會落在 L2，量到的是快取不是 HBM。三，是單向搬運還是讀加寫？口徑要對上規格。驗證：跑 repo 附的 `03_hbm_bandwidth_bench.cu`，同時比 Copy Engine 與 kernel 兩種量法。說法：「卡是好的，是量法只能量到四成，我們換 kernel 量法一起再跑一次。」
- **Evangelist・Demo 點**：先讓觀眾猜：「同一張 A100，換一種量法，頻寬會差幾倍？」然後跑 `03_hbm_bandwidth_bench.cu`，畫面上先出現 Copy Engine 約 818 GB/s，再出現 kernel 約 1453 GB/s。讓觀眾自己發現：工具決定你看到的數字。失敗備案：秀 `01_hbm_evolution.md:74-82` 的實測表。

## 6. 精緻化提問（寫下你的答案再往下）

1. 為什麼 HBM 一定要用 3D 堆疊加矽中介層，才能做到 1024-bit？如果改走 PCB，哪個物理量會先出問題？
2. 連回 W01D01-K2：warp 是 32、register file 是 32 個 bank、cache line 是 32 × 4 B。記憶體系統為什麼也圍繞 32 設計？
3. 如果推理的 batch 很大、上下文很短，第 2.5 節「頻寬是瓶頸」的結論會怎麼變？（第 5 天會回答，先猜）

## 7. 課後提取測驗（閉卷，填信心 1～5）

| #   | 題型 | 題目 | 我的答案 | 信心 |
| --- | ---- | ---- | -------- | ---- |
| 1   | FR   | 由近到遠寫出 GPU 記憶體層級，標出哪一層是全 SM 共享、哪兩層在同一塊物理記憶體 |          |      |
| 2   | SA   | HBM 和 GDDR 各自用什麼換什麼？HBM 能做到這麼寬的物理原因是什麼？ |          |      |
| 3   | CA   | V100 的 HBM2：4 個堆疊、每堆疊 1024-bit、每 pin 1.76 Gbps。算出總頻寬（GB/s），寫出步驟、單位與口徑 |          |      |
| 4   | TJ   | 「客戶用 `cudaMemcpy` 只量到規格的四成，代表這張卡的顯存有問題。」判斷對錯並說理 |          |      |
| 5   | OR   | 用 60 秒對一位後端工程師解釋：為什麼 L2 在 GPU 裡的角色比在 CPU 裡特別 | （錄音檔名） |      |

## 8. 可測知識點（K 點）

```text
W01D02-K1 | 1 | GPU 記憶體由近到遠：register file → L1／shared memory（同一塊物理記憶體）→ L2（唯一被所有 SM 共享的 cache）→ global memory（HBM 或 GDDR）；local、texture、constant 是 global 的特殊區域 | 02_gpu_memory.md:36-75 | 工程師
W01D02-K2 | 2 | L2 cache 位於資料經 PCIe／NVLink 進出 device 的路徑上，進來的資料先經 L2 再到 global memory | 02_gpu_memory.md:29-31,64 | 工程師
W01D02-K3 | 2 | HBM 位寬優先：單堆疊 1024-bit、1.2～3.2 GHz、3D 堆疊 + Si interposer、約 3.5 pJ/bit；GDDR 頻率優先：32-bit 介面、14～28 GHz、PCB 平面排布、約 7 pJ/bit；消費卡用 GDDR 是成本考量 | 01_hardware_architecture/performance/01_hbm_evolution.md:21-35 | CxO、工程師
W01D02-K4 | 1 | HBM 代際與代表 GPU：V100 HBM2 4 堆疊 900 GB/s；A100 HBM2e 5 堆疊 5120-bit 2039 GB/s；H100 HBM3 6 堆疊 3.35 TB/s；H200 HBM3e 8 堆疊 4.8 TB/s；B200 HBM3e 8 堆疊 8.0 TB/s | 01_hbm_evolution.md:38-47 | 工程師
W01D02-K5 | 3 | 總頻寬 = 堆疊數 × 每堆疊頻寬；A100：5 × 1024 bits × 1.593 GHz × 2（DDR）÷ 8 = 2039 GB/s | 01_hbm_evolution.md:50-56 | 工程師
W01D02-K6 | 2 | A100 對 V100：位寬 +25%（4 → 5 堆疊）、每 pin 數據率 +81%（1.76 → 3.19 Gbps/pin），相乘得 2.3× 頻寬；設計邏輯是「減少每鏈路信號線、增加鏈路數」，與 NVLink 3.0 一脈相承 | 01_hbm_evolution.md:58-70 | 工程師、CxO
W01D02-K7 | 1 | V100 每個 SM 有 65536 個 4-byte 暫存器；register file 分 32 個 bank 對應 warp 的 32 個 thread | 02_gpu_memory.md:9-11,48 | 工程師
W01D02-K8 | 2 | 同一張 A100 量顯存頻寬：cudaMemcpy 走 Copy Engine 約 818 GB/s（理論 40%），SM 驅動的 kernel 讀寫約 1453 GB/s（71%）；量法決定看到的數字 | 01_hbm_evolution.md:79-82 | TAM、Demo
```

## 來源索引

| 檔案 | 用到的章節／行 | 關鍵內容 |
| ---- | -------------- | -------- |
| `01_hardware_architecture/nvidia/understand_gpu_architecture/02_gpu_memory.md` | 11、15、32、46-48、63-65 | 暫存器數、CPU 與 GPU 快取比較、L2 是進出關口、各類記憶體定義 |
| `01_hardware_architecture/performance/01_hbm_evolution.md` | 12-17、25-34、42-67、74-82、111-113、123-140 | 頻寬算力比、KV Cache 例子、HBM vs GDDR、代際與公式、實測兩種量法、3D 封裝、L2 表、編程啟示 |
| `01_hardware_architecture/nvidia/understand_gpu_architecture/07_a100_architecture.md` | 44-46 | A100 每 SM 的 L1／shared 與暫存器 |
| `01_hardware_architecture/performance/05_pcie_nvlink_speed_reference.md` | 16 | PCIe Gen4 x16 單向理論頻寬 |

<details>
<summary>第 7 節參考答案</summary>

1. register file → L1 與 shared memory → L2 → global memory（HBM 或 GDDR）。L2 是唯一全 SM 共享的層；L1 與 shared memory 在同一塊物理記憶體，比例由應用設定。來源 `02_gpu_memory.md:46-48,63-65`。常見錯因：把 shared memory 放在 L2 後面。
2. HBM 用「寬」換「頻率」：每堆疊 1024-bit、1.2～3.2 GHz；GDDR 用「高頻」換「窄」：32-bit、14～28 GHz。物理原因是 3D 堆疊加矽中介層，訊號路徑約 1 mm，GDDR 走 PCB 要 20～30 mm。來源 `01_hbm_evolution.md:25-27,111-113`。常見錯因：只答「HBM 比較貴所以比較快」。
3. 4 × 1024 = 4096 bits；× 1.76 Gbps = 7208.96 Gbit/s；÷ 8 ≈ 901 GB/s，約等於規格的 900 GB/s。口徑：V100 32 GB HBM2，理論峰值，廠商規格。注意 1.76 Gbps 是每 pin 數據率，DDR 的 ×2 已含在內，不要再乘 2。來源 `01_hbm_evolution.md:42,62-67`。常見錯因：再乘一次 2，得到約 1800 GB/s。
4. 錯。Copy Engine 走 DMA，上限約為理論值的 40%；改用 SM 驅動的 kernel 讀寫，A100 約可到 71%。來源 `01_hbm_evolution.md:79-82`。常見錯因：直接答「對，請換卡」，沒先問量法。
5. 評分要素：GPU 只有一塊共享 L2，CPU 每核有私有快取加共享 L3；L2 位於 PCIe 與 NVLink 進出的路徑上；A100 把 L2 從 6 MB 擴到 40 MB，是為了少讀 HBM。來源 `02_gpu_memory.md:15,32`、`01_hbm_evolution.md:123-124`。自評用 `00_study_plan/02_assessment_spec.md` 第 7.1 節。

</details>
