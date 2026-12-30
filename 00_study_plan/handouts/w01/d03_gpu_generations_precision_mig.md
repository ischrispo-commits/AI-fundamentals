# W01D03｜從 A100 到 B300：代際、Tensor Core 精度、MIG，與「三個 B300 顯存數字」

| 項目     | 內容                                                                                                                                                                                                                                                                                                                                          |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 週／日   | 第 1 週・第 3 天（2026-11-18）                                                                                                                                                                                                                                                                                                                 |
| 核心問題 | 一代 GPU 升級了什麼？規格表上的算力與顯存數字，各是什麼口徑？                                                                                                                                                                                                                                                                                  |
| 預計時間 | 70 分鐘（含課後提取測驗）                                                                                                                                                                                                                                                                                                                      |
| 先修     | W01D01-K4（SM 與 warp 排程器）、W01D02-K4（HBM 代際）                                                                                                                                                                                                                                                                                          |
| 來源文章 | [A100 架構實例](../../../01_hardware_architecture/nvidia/understand_gpu_architecture/07_a100_architecture.md)、[MIG 實操](../../../01_hardware_architecture/nvidia/mig_hands_on.md)、[PCIe 與 NVLink 頻寬速查表 §3](../../../01_hardware_architecture/performance/05_pcie_nvlink_speed_reference.md)、[GB300 NVL72 §1](../../../01_hardware_architecture/superchips/nvidia_gb300.md) |
| 今日受眾 | 三 TAM                                                                                                                                                                                                                                                                                                                                         |

## 0. 先想再讀（3 題，不要翻資料，各寫一兩句）

1. TF32 有幾個 bit？它分別借了 FP32 和 FP16 的哪一部分？
2. 一張 B300 有多少顯存？先寫一個數字，再寫你是從哪裡看到的。
3. 「MIG 就是把 GPU 的時間切成 7 份輪流用。」這句話對嗎？

## 1. 今天的情境

你是一家推理平台客戶的 TAM，週一早上收到客戶架構師的兩封信。

第一封：「我們的容量規劃按規格表每卡 288 GB 算，一台 HGX B300 八卡共 2304 GB。上線後監控顯示每卡只有 270 GB 可用，整台少了 144 GB，KV Cache 的預留全部要重算。是不是出貨規格有問題？」

第二封：「我們在舊的 A100 機器上開了 MIG，準備做多租戶，結果 CUDA 程式回報找不到 GPU。MIG 是不是有 bug？」

兩件事都不是 bug。第一件是「卡規格」和「系統可用」兩種口徑混用；第二件是 MIG 的使用步驟少了一步。今天要把 A100 之後各代 GPU 的升級點、精度與稀疏的口徑、MIG 的機制一次講清楚，讓你能在一封回信裡說服客戶。

## 2. 核心概念（具體 → 抽象）

### 2.1 A100 的 SM 裡有什麼

GA100 的每個 SM 分成 4 個處理分區，每區有 1 個 warp 排程器、16 個 FP32 core、16 個 INT32 core、1 個第三代 Tensor Core，所以每 SM 有 4 個 Tensor Core；SM 另有 128 KB 可配置的 L1／shared memory 與 65536 個 32-bit 暫存器（`07_a100_architecture.md:37-46`）。

對 V100 的升級：SM 80 → 108、L2 6 → 40 MB、顯存 HBM2 900 GB/s → HBM2e 2039 GB/s、NVLink 300 → 600 GB/s、PCIe Gen3 → Gen4、12 nm → 7 nm，並新增 MIG 與 2:4 稀疏（`07_a100_architecture.md:9-25`）。和 W01D01-K4 相連：Volta 每 SM 4 個排程器，A100 一樣是 4 個分區各 1 個。

**查證練習**：原文說 A100 讓 INT32 路徑也能跑 FP32，使每 SM 的 FP32 吞吐可達 V100 兩倍（`07_a100_architecture.md:49`）。但同篇把 FP32 峰值寫成 19.5 TFLOPS（`07_a100_architecture.md:77`）。用 V100 篇的算法（每 core 每 cycle 2 flop，`03_tesla_v100.md:36`）代入：6912 core × 2 × 1.41 GHz ≈ 19.5 TFLOPS（時脈取 `07_a100_architecture.md:113`）。這只對得上每 SM 64 個 FP32 core，對不上「兩倍」。這句話待查，查證路徑是 NVIDIA Ampere 架構白皮書。寫白皮書的 TMM 每天都在做這種事。

### 2.2 TF32 與精度矩陣

TF32 由 FP32 的 8-bit 指數加 FP16 的 10-bit 尾數組成，共 19 bits。數值範圍和 FP32 相同，不會溢位，只截斷尾數。A100 上 TF32 吞吐是 FP16 的一半，156 對 312 TFLOPS（`07_a100_architecture.md:60-63`）。cuBLAS 在 compute capability 8.0 以上預設就走 TF32；cuDNN 需要顯式開啟；PyTorch、TensorFlow 由框架自己的開關控制（`07_a100_architecture.md:66-71`）。

```mermaid
xychart-beta
    title "A100 各精度吞吐，相對 FP32 19.5 TFLOPS，dense"
    x-axis ["FP64", "TF32", "FP16", "BF16", "INT8", "INT4"]
    y-axis "倍數" 0 --> 70
    bar [0.5, 8, 16, 16, 32, 64]
```

*圖：精度每減半，Tensor Core 吞吐約翻倍；帶 2:4 稀疏時再各翻一倍（來源 `07_a100_architecture.md:77-86`）*

定義：精度矩陣以 FP32 19.5 TFLOPS 為 1×，TF32 8×、FP16 與 BF16 16×、INT8 32×、INT4 64×，FP64 是 FP32 的一半（`07_a100_architecture.md:77-86`）。

### 2.3 2:4 結構化稀疏與「with sparsity」

每 4 個連續權重中最多 2 個為零，硬體直接跳過零值，有效吞吐翻倍；要搭配 cuSPARSELt 或 PyTorch 的稀疏功能，對推理特別有效（`07_a100_architecture.md:163-171`）。規格表上「with sparsity」的數字就是這樣來的，dense 要除以 2（`07_a100_architecture.md:77`）。

**口徑衝突**：HBM 演進篇把 A100 的 BF16 312 TFLOPS 標成稀疏口徑、dense 156（`01_hbm_evolution.md:12`）；A100 架構篇的精度矩陣卻是 BF16 16 × 19.5 = 312 dense（`07_a100_architecture.md:77-83`）。兩篇不能同時對。課程暫以架構篇為準，複核路徑是 NVIDIA A100 datasheet。對外引用任何 TFLOPS，都要先問一句：dense 還是 sparse？

### 2.4 MIG：硬體切分，不是時間切片

傳統共享 GPU 有三個問題：顯存不隔離，一個程式 OOM 會拖累別人；MPS 時間切片沒有故障隔離；QoS 只能靠排程優先級，保證不了延遲（`mig_hands_on.md:13-15`）。MIG 在硬體層把 GPU 分區，每個實例有專屬的 SM、L2 分片、顯存容量與頻寬切片和顯存控制器（`mig_hands_on.md:17`）。A100-80GB 的切法有 7 × 1g.10gb、3 × 2g.20gb、1 × 4g.40gb，最大單一實例 7g.80gb 只有 98 個 SM，不是 108（`07_a100_architecture.md:142-146`）。

```mermaid
flowchart LR
    A["客戶：開了 MIG 之後 CUDA 找不到 GPU"] --> B{"nvidia-smi 顯示 MIG 模式為 Enabled"}
    B -- "是" --> C{"有沒有建立 GPU Instance"}
    C -- "沒有" --> D["MIG 開啟但沒有 GI 時<br/>這張卡對 CUDA 完全不可見"]
    C -- "有" --> E["檢查 CUDA_VISIBLE_DEVICES<br/>是否指到 MIG 實例"]
    B -- "否" --> F["不是 MIG 的問題<br/>回頭查驅動與裝置"]
```

*圖：第二封信的排障路徑（來源 `mig_hands_on.md:111-116`）*

定義：MIG 開啟但沒建立任何 GPU Instance 時，這張 GPU 對 CUDA 應用完全不可見，必須先建立至少一個 GI（`mig_hands_on.md:116`）。適用多租戶推理、CI/CD 隔離、小模型並發推理；不適合需要整卡 SM 與顯存的大規模訓練（`mig_hands_on.md:36`）。

### 2.5 H100 到 B300，以及三個 B300 顯存數字

速查表的規格：H100 80 GB HBM3、3.35 TB/s、PCIe Gen5、NVLink 4.0 900 GB/s；H200 141 GB HBM3e、4.8 TB/s；B200 192 GB HBM3e、8.0 TB/s、NVLink 5.0 1.8 TB/s；B300（HGX 形態）270 GB、PCIe Gen6（`05_pcie_nvlink_speed_reference.md:53-56`）。GB300 對 GB200：FP4 15 對 9 PFLOPS、每 GPU 網路 800 對 400 Gb/s、CPU-GPU 的 NVLink-C2C 同為 900 GB/s（`nvidia_gb300.md:28-31`）。

B300 的三個數字：卡規格 288 GB；HGX B300 系統可用 270 GB；GB300 NVL72 系統可用 279 GB。後兩者來自 NVIDIA MIG 產品頁，標為初步規格；系統形態比裸卡少 6～9 GB 是慣例，GB200 也是 192 對 186（`05_pcie_nvlink_speed_reference.md:65`；`nvidia_gb300.md:33-37`）。讀規格表用 288，做容量規劃用 270 或 279。

另外兩個 TAM 常被問到的事實：GeForce RTX 從 40 系起不支援 NVLink（`05_pcie_nvlink_speed_reference.md:61`）；A100 對 RTX 5090，FP64 比例 2:1 對 64:1，ECC 預設開啟對選配，A100 支援 MIG 而 5090 不支援（`07_a100_architecture.md:181-184`）。

## 3. 數字與口徑

| 項目 | 數值 | 單位 | 口徑（單向／雙向・dense／sparsity・卡規格／系統可用・廠商／實測・日期） | 來源 file:line |
| ---- | ---- | ---- | ---------------------------------------------------------------------- | -------------- |
| A100 每 SM：分區／Tensor Core／L1 與 shared | 4／4／128 | 個、個、KB | 卡規格，L1 與 shared 比例可配置 | 07_a100_architecture.md:37-46 |
| A100 FP32 峰值 | 19.5 | TFLOPS | 資料表口徑，非 Tensor Core；「FP32 吞吐兩倍」說法待查 | 07_a100_architecture.md:49,77 |
| A100 TF32／FP16 Tensor Core | 156／312 | TFLOPS | dense，資料表折算；帶 2:4 稀疏各翻倍；另一篇把 312 標為稀疏，衝突待查 | 07_a100_architecture.md:63,77-83；01_hbm_evolution.md:12 |
| MIG 最多實例／最大單實例 SM | 7／98 | 個 | A100-80GB；非 MIG 整卡為 108 SM | 07_a100_architecture.md:142-146 |
| 顯存與頻寬：H100／H200／B200 | 80 GB 3.35 TB/s／141 GB 4.8 TB/s／192 GB 8.0 TB/s | GB、TB/s | 卡規格，廠商口徑 | 05_pcie_nvlink_speed_reference.md:53-55 |
| B300 顯存：卡規格／HGX 可用／NVL72 可用 | 288／270／279 | GB | 288 為官方博客卡規格；270、279 為 MIG 產品頁初步規格 | 05_pcie_nvlink_speed_reference.md:65；nvidia_gb300.md:33-37 |
| HGX B300 八卡顯存：按 288 算／按 270 算 | 2304／2160 | GB | 由上一列乘 8 推得，差 144 GB | 05_pcie_nvlink_speed_reference.md:65 |
| GB300 對 GB200：FP4／每 GPU 網路 | 15 對 9 PFLOPS／800 對 400 Gb/s | PFLOPS、Gb/s | 廠商口徑；網路為單向 Gb/s | nvidia_gb300.md:29-30 |
| FP64 對 FP32 比例：A100／RTX 5090 | 2:1／64:1 | 比例 | 卡規格 | 07_a100_architecture.md:181 |

## 4. 常見誤區（3 條）

| 誤區 | 為什麼錯 | 正確說法 |
| ---- | -------- | -------- |
| 「B300 有 288 GB，容量規劃就用 288」 | 288 是卡規格，系統形態要扣掉 6～9 GB | 規劃用 HGX 270 或 NVL72 279，並註明是初步規格（`05_pcie_nvlink_speed_reference.md:65`） |
| 「MIG 是時間切片，租戶共用 L2 與頻寬」 | MIG 是硬體分區 | 每個實例有專屬 SM、L2 分片、顯存與頻寬切片（`mig_hands_on.md:17`） |
| 「開了 MIG，GPU 不見了，是驅動 bug」 | 沒建立 GPU Instance 時，卡對 CUDA 本來就不可見 | 先建立至少一個 GI，再把 CUDA_VISIBLE_DEVICES 指到實例（`mig_hands_on.md:116`） |

## 5. 四種職缺口徑

- **30 秒・CxO 版**：每一代資料中心 GPU 都同時升級三件事：記憶體更大更快、跨卡連線更快、低精度算力更高。採購時最常見的誤會是拿錯數字：規格表上的顯存是裸卡數字，裝進整機後可用的會少幾個 GB；算力常標的是「稀疏」數字，一般工作負載要打對折。對您的決策：請供應商用整機可用值和 dense 算力報價，才能和別家公平比較。
- **3 分鐘・工程師版**：A100 每個 SM 4 個分區，各有 1 個排程器、16 FP32、16 INT32、1 個第三代 Tensor Core。TF32 是 8-bit 指數加 10-bit 尾數，範圍同 FP32，156 TFLOPS，是 FP16 312 的一半，dense 口徑；2:4 稀疏時再翻倍。MIG 是硬體分區，每個實例有自己的 SM、L2 分片與頻寬切片，最大單實例 98 SM。往後各代：H100 3.35 TB/s、H200 4.8 TB/s、B200 8.0 TB/s。B300 顯存 288 是卡規格，HGX 可用 270、NVL72 可用 279。邊界：「FP32 兩倍」和「312 是不是稀疏」兩處 repo 內有衝突，待查 datasheet。來源 `07_a100_architecture.md:37-86,142-146`、`05_pcie_nvlink_speed_reference.md:53-65`。
- **TAM・排障問法**：回第一封信前先問三件事：一，監控讀到的是 `nvidia-smi` 的 memory.total 還是框架回報的可用量？兩者口徑不同。二，機型是 HGX B300 還是 GB300 NVL72？可用值分別是 270 與 279。三，KV Cache 預留是按卡規格還是可用值算的？說法：「出貨沒有問題，288 是裸卡規格，整機可用是 270，我們一起把規劃表的基準改成 270，並保留初步規格的緩衝。」第二封信照第 2.4 節的流程圖走：確認 MIG 已開、建立 GI、再指定實例。
- **Evangelist・Demo 點**：先問觀眾：「一張 A100 開成 MIG 最大的一個實例，有幾個 SM？」多數人會答 108。接著秀 `nvidia-smi mig -lgip` 的 profile 清單，讓大家看到 7g.80gb 只有 98 SM。讓觀眾自己發現：硬體隔離是有代價的。失敗備案：秀 `07_a100_architecture.md:142-146` 的切法清單。

## 6. 精緻化提問（寫下你的答案再往下）

1. MIG 的最大實例只有 98 SM，另外 10 個 SM 去哪了？這個代價在什麼工作負載下值得付？
2. 連回 W01D02-K6：A100 的 HBM 與 NVLink 都用「減每鏈路信號線、加鏈路數」。今天的 SM 分區設計（4 個分區各有排程器）是不是同一種思路？
3. 如果客戶的推理服務只用 INT8，第 2.2 節的精度矩陣怎麼幫你估算他實際拿到的算力？要先確認哪個口徑？

## 7. 課後提取測驗（閉卷，填信心 1～5）

| #   | 題型 | 題目 | 我的答案 | 信心 |
| --- | ---- | ---- | -------- | ---- |
| 1   | FR   | 不看講義，寫出 A100 相對 V100 的五項升級，每項帶數字 |          |      |
| 2   | SA   | TF32 由哪些位元組成？為什麼訓練團隊不必改程式就能用？代價是什麼？ |          |      |
| 3   | CA   | 一台 GB300 NVL72 有 72 顆 GPU。分別按卡規格與系統可用值算總顯存，兩者差多少 GB？寫出口徑 |          |      |
| 4   | TJ   | 「A100 開了 MIG 之後，CUDA 程式回報找不到 GPU，這是驅動的 bug，要回報原廠。」判斷對錯並說理 |          |      |
| 5   | OR   | 用 60 秒對客戶架構師回覆第一封信：為什麼規格寫 288 GB，監控卻只看到 270 GB | （錄音檔名） |      |

## 8. 可測知識點（K 點）

```text
W01D03-K1 | 1 | A100 對 V100：SM 108 vs 80、L2 40 MB vs 6 MB、80 GB HBM2e 2039 GB/s、NVLink 12 × 25 = 600 GB/s、PCIe Gen4、TSMC 7nm、新增 MIG 與 2:4 結構化稀疏 | 07_a100_architecture.md:9-27 | 工程師
W01D03-K2 | 2 | TF32 = FP32 的 8-bit 指數 + FP16 的 10-bit 尾數 = 19 bits；數值範圍同 FP32、尾數截斷；訓練不必改 code；Tensor Core 吞吐為 FP16 的一半（156 vs 312 TFLOPS） | 07_a100_architecture.md:57-63 | 工程師、TAM
W01D03-K3 | 2 | A100 精度矩陣（相對 FP32 19.5 TFLOPS）：TF32 8×、FP16/BF16 16×、INT8 32×、INT4 64×、FP64 0.5×；帶 2:4 稀疏時 Tensor Core 各精度再翻倍 | 07_a100_architecture.md:75-88 | 工程師、PMM
W01D03-K4 | 3 | MIG 把一張 A100 切成最多 7 個實例，每個有專屬 SM、顯存、L2 與頻寬（如 7 × 1g.10gb、3 × 2g.20gb、1 × 7g.80gb）；適用多租戶推理與 CI/CD 隔離，訓練通常不用 | 07_a100_architecture.md:136-150 | TAM、CxO
W01D03-K5 | 1 | 主流資料中心 GPU 規格：H100 80 GB HBM3 3.35 TB/s、PCIe Gen5、NVLink 4.0 900 GB/s；H200 141 GB HBM3e 4.8 TB/s；B200 192 GB HBM3e 8.0 TB/s、NVLink 5.0 1.8 TB/s；B300（HGX）270 GB 可用、PCIe Gen6 | 01_hardware_architecture/performance/05_pcie_nvlink_speed_reference.md:48-62 | 工程師、PMM
W01D03-K6 | 3 | B300 顯存有三個數：卡規格 288 GB（官方博客口徑）、HGX B300 系統可用 270 GB、GB300 NVL72 系統可用 279 GB；讀規格表用 288，做容量規劃用 270／279，不可混用 | 05_pcie_nvlink_speed_reference.md:66-68；01_hardware_architecture/superchips/nvidia_gb300.md:33-39 | TMM、TAM
W01D03-K7 | 1 | GB300 對 GB200：FP4 算力 15 vs 9 PFLOPS（+66%）、每 GPU 網路 800 vs 400 Gb/s（CX-8 vs CX-7）、CPU-GPU NVLink-C2C 同為 900 GB/s | nvidia_gb300.md:25-31 | PMM
W01D03-K8 | 1 | 消費級 GeForce RTX 不支援 NVLink（40 系起全面移除）；只有資料中心 GPU 提供 | 05_pcie_nvlink_speed_reference.md:64 | TAM、業務
```

## 來源索引

| 檔案 | 用到的章節／行 | 關鍵內容 |
| ---- | -------------- | -------- |
| `01_hardware_architecture/nvidia/understand_gpu_architecture/07_a100_architecture.md` | 9-25、37-49、60-86、113、142-146、163-171、181-184 | V100 對 A100、SM 內部、TF32、精度矩陣、時脈、MIG 切法、2:4 稀疏、A100 對 RTX 5090 |
| `01_hardware_architecture/nvidia/mig_hands_on.md` | 13-17、36、111-116 | 共享 GPU 的三個問題、MIG 硬體分區、適用場景、沒有 GI 時 CUDA 看不到卡 |
| `01_hardware_architecture/performance/05_pcie_nvlink_speed_reference.md` | 53-56、61、65 | H100 到 B300 規格、消費卡無 NVLink、B300 三個顯存數字 |
| `01_hardware_architecture/superchips/nvidia_gb300.md` | 28-37 | GB300 對 GB200 規格、顯存口徑說明 |
| `01_hardware_architecture/nvidia/understand_gpu_architecture/03_tesla_v100.md` | 36 | 峰值算力公式：core 數 × 2 flop × 時脈 |
| `01_hardware_architecture/performance/01_hbm_evolution.md` | 12 | 把 A100 BF16 312 TFLOPS 標為稀疏口徑的說法 |

<details>
<summary>第 7 節參考答案</summary>

1. 任五項：SM 80 → 108；L2 6 → 40 MB；HBM2 900 → HBM2e 2039 GB/s；NVLink 300 → 600 GB/s（12 × 25）；PCIe Gen3 → Gen4；12 nm → 7 nm；新增 MIG 最多 7 實例；新增 2:4 結構化稀疏。來源 `07_a100_architecture.md:9-25`。常見錯因：NVLink 寫成 900，那是 H100。
2. 8-bit 指數（同 FP32）加 10-bit 尾數（同 FP16）共 19 bits。輸入保持 FP32，cuBLAS 在 CC 8.0 以上預設就走 TF32，框架另有開關。代價是尾數精度截斷，吞吐只有 FP16 的一半。來源 `07_a100_architecture.md:60-71`。常見錯因：以為要把資料轉成 FP16。
3. 卡規格 288 × 72 = 20736 GB；NVL72 系統可用 279 × 72 = 20088 GB；差 648 GB。口徑：288 為官方博客卡規格，279 為 MIG 產品頁的初步規格。來源 `05_pcie_nvlink_speed_reference.md:65`、`nvidia_gb300.md:33-37`。常見錯因：用 HGX 的 270 去算 NVL72。
4. 錯。MIG 開啟但還沒建立任何 GPU Instance 時，這張卡對 CUDA 應用本來就完全不可見；先建立至少一個 GI，再把 CUDA_VISIBLE_DEVICES 指到實例。來源 `mig_hands_on.md:111-116`。常見錯因：沒先確認 GI 是否存在就升級成原廠案件。
5. 評分要素：先說結論「不是出貨問題」；講清 288 是卡規格、270 是 HGX 整機可用值，系統形態少 6～9 GB 是慣例，GB200 也有 192 對 186；提醒 270 是初步規格；給下一步「把規劃基準改成 270 並重算 KV Cache 預留」。來源 `05_pcie_nvlink_speed_reference.md:65`、`nvidia_gb300.md:33-37`。自評用 `00_study_plan/02_assessment_spec.md` 第 7.1 節。

</details>
