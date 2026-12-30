# 模組一精華版：硬體與系統（第 1～3 週，15 天）

| 項目     | 內容                                                                                                   |
| -------- | ------------------------------------------------------------------------------------------------------ |
| 給誰     | 準備 TMM／PMM／TAM／Evangelist 面試的自學者，以及需要對客戶講技術的 BD                                 |
| 涵蓋     | 第 1 週 GPU 本體、第 2 週節點內互連與資料路徑、第 3 週機架級系統與競品地圖                             |
| 每頁結構 | 一句話 → 重點 → 關鍵數字與口徑 → BD 說法 → 面試要點                                                    |
| 怎麼讀   | 每天一頁約 15 分鐘。先只看標題，闔上書寫下一句話和三個數字，再對照內容。隔 3 天、7 天各重看一次        |
| 資料截至 | repo 2026-11-10 版本。規格為廠商口徑，B300 系統可用顯存為初步規格，對外引用前請再複核                  |
| 出處寫法 | 括號內是 repo 檔名與行號，完整路徑見書末出處索引                                                       |

<div class="pb"></div>

## 模組地圖：從一張卡到一整櫃

```mermaid
flowchart LR
    W1["第 1 週 晶片<br/>SM、warp、HBM<br/>代際與口徑"] --> W2["第 2 週 節點<br/>PCIe、NVLink<br/>GPUDirect、CXL"]
    W2 --> W3["第 3 週 機架與競品<br/>NVL72、延遲金字塔<br/>TPU、NPU、資料中心"]
```

| 日     | 主題                                   | 一句話                                                     |
| ------ | -------------------------------------- | ---------------------------------------------------------- |
| W01D01 | GPU vs CPU、SIMT、warp、SM             | GPU 把晶片面積給了運算，適合可平行的工作                   |
| W01D02 | 記憶體層級與 HBM                       | 推理能跑多大，看顯存裝多少、搬多快                         |
| W01D03 | 代際、精度、MIG、三個 B300 數字        | 每一代同時升級顯存、互連、低精度算力                       |
| W01D04 | 規格表素養                             | 同一張卡有好幾個正確數字，差在口徑                         |
| W01D05 | 情境整合與延遲量級                     | 把資料留在近的那層，是所有優化的起點                       |
| W02D01 | PCIe 基礎                              | PCIe 是通用高速公路，約每 3～4 年翻倍                      |
| W02D02 | PCIe 拓撲、Switch 與 Bridge、NUMA      | 卡插在哪、經過幾層、離哪顆 CPU 近，決定延遲                |
| W02D03 | NVLink、NVSwitch、NVLink-C2C           | GPU 之間的專用快車道，以及 CPU 與 GPU 的縫合線             |
| W02D04 | GPUDirect 與 DMA                       | 讓裝置直接讀寫顯存，不再繞道 CPU 記憶體                    |
| W02D05 | 拓撲判讀與 CXL                         | 先看 `nvidia-smi topo -m`，再談效能                        |
| W03D01 | GB300 NVL72                            | 一整個機架成了新的「一台電腦」                             |
| W03D02 | 延遲金字塔                             | 每往上一層，慢 1～2 個數量級                               |
| W03D03 | TPU 101                                | 用 systolic array 與編譯器換掉通用性                       |
| W03D04 | GPGPU vs NPU、AMX、昇騰 950            | 對手在不同取捨上押注，比較前先對齊口徑                     |
| W03D05 | 資料中心市場                           | 算力最後要落在電力和機房上                                 |

<div class="pb"></div>

## W01D01｜GPU vs CPU：為什麼「5120 個核心」不等於 5120 個 CPU 核心

> **一句話**
>
> AI 是同一個動作對海量資料重複做。GPU 把晶片面積幾乎都給了運算單元，CPU 給了控制邏輯和快取。

### 重點

1. **面積分配**：GPU 運算單元多、總記憶體頻寬高；CPU 指令處理複雜、時脈高、快取大。GPU 每一排運算單元只配一個控制單元，所以只適合可高度平行的工作（`01_gpu_characteristics.md:9-37`）。
2. **核心不同層級**：一個 CUDA core 像 CPU 向量單元裡的一條通道，真正對應 CPU 核心的是 SM。V100 的 5120 = 80 SM × 64，A100 的 6912 = 108 × 64（`07_a100_architecture.md:11-14`、`01_gpu_characteristics.md:121`）。
3. **warp 是 32 個 thread**：硬體把 CUDA core 固定 32 個一組，cache line 也是 32 × 4 B = 128 B，一次剛好餵滿一個 warp（`01_gpu_characteristics.md:191-200`、`02_gpu_memory.md:28-30`）。
4. **SIMT 能跑分支，但有代價**：同一個 warp 裡 if 和 else 兩路是輪流執行，另一半 thread 在等（`01_gpu_characteristics.md:147-153`）。
5. **block 不跨 SM**：kernel 的 block 數少於 SM 數，整張卡就用不滿（`01_gpu_characteristics.md:243-247`）。

### 關鍵數字

| 項目                               | 數值              | 口徑                     | 出處                          |
| ---------------------------------- | ----------------- | ------------------------ | ----------------------------- |
| 單精度峰值：Xeon 8280／RTX 5000／V100 | 4.3／11.2／15.7 Tflop/s | FP32 理論峰值，非實測    | `01_gpu_characteristics.md:99` |
| SM 數：V100／A100／T4              | 80／108／40       | 卡規格；T4 為實機輸出    | `07_a100_architecture.md:13`、`01_device_query.md:54` |
| warp 大小                          | 32 thread         | 所有 NVIDIA GPU 相同     | `01_gpu_characteristics.md:193` |

> **BD 說法**
>
> 30 秒：「AI 是同一個動作對海量資料重複做，GPU 就是為這種事設計的，所以不能拿它的核心數和 CPU 直接比。同年代的 V100 單精度峰值約是 Xeon 8280 的 3.6 倍，前提是程式能大量平行。」
>
> 客戶說「5120 個核心才快 3.6 倍，是不是灌水？」你回：「兩邊的核心不同層級，V100 對應 CPU 核心的單位是 80 個。我們用您的工作負載實測一次。」

> **面試要點**
>
> 問：*Why do we use GPUs rather than many-core CPUs for AI training?*
>
> 答題要素：面積分配、SIMT 與 warp、高記憶體頻寬；再主動講邊界：分支多、block 太少時優勢消失。常見誤區：拿 CUDA core 數直接比 CPU core 數。

<div class="pb"></div>

## W01D02｜記憶體層級與 HBM：為什麼顯存決定推理能跑多大

> **一句話**
>
> 推理服務能同時接多少人、能讀多長的文件，取決於顯存裝得下多少、搬得多快。HBM 用「寬」換「快」。

### 重點

1. **層級由近到遠**：暫存器 → L1 與 shared memory（同一塊物理記憶體）→ L2（唯一全 SM 共享）→ HBM 或 GDDR。資料經 PCIe 或 NVLink 進出 GPU 時，第一站是 L2（`02_gpu_memory.md:32,46-48,63-65`）。
2. **HBM 位寬優先**：每堆疊 1024-bit、1.2～3.2 GHz、約 3.5 pJ/bit；GDDR 頻率優先：32-bit、14～28 GHz、約 7 pJ/bit。HBM 立體堆疊在矽中介層上，訊號路徑約 1 mm（`01_hbm_evolution.md:25-29,111-113`）。
3. **頻寬公式**：總頻寬 = 堆疊數 × 每堆疊頻寬。A100：5 × 1024 bits × 1.593 GHz × 2 ÷ 8 = 2039 GB/s（`01_hbm_evolution.md:50-55`）。
4. **峰值接近，其他差很多**：A100 5120-bit、RTX 5090 512-bit，理論頻寬只差 14%；但 L2 沒命中時窄位寬撐不住（`01_hbm_evolution.md:74-78,140`）。
5. **量法決定數字**：A100 用 `cudaMemcpy` 走 Copy Engine 約 818 GB/s，用 kernel 讀寫約 1453 GB/s（`01_hbm_evolution.md:79-82`）。

### 關鍵數字

| 項目                                  | 數值                          | 口徑                    | 出處                         |
| ------------------------------------- | ----------------------------- | ----------------------- | ---------------------------- |
| HBM 頻寬：V100／A100／H100／H200／B200 | 0.9／2.04／3.35／4.8／8.0 TB/s | 理論峰值，廠商規格      | `01_hbm_evolution.md:42-46`  |
| L2：V100／A100／H100／RTX 5090        | 6／40／50／96 MB              | 卡規格                  | `01_hbm_evolution.md:123-127` |
| HBM 對 PCIe Gen4                      | 2039 對約 28 GB/s，差 73 倍   | 28 為原文概略值         | `01_hbm_evolution.md:137`    |

> **BD 說法**
>
> 30 秒：「推理服務能接多少人、讀多長的文件，看的是顯存。資料中心卡把顯存疊在處理器旁邊，通道寬、每 bit 耗電約一半。消費卡頻寬峰值看起來接近，但容量和通道寬度差很多。」
>
> 客戶說「我們量 A100 只有規格四成」，你回：「`cudaMemcpy` 的上限本來就約四成，我們換 kernel 量法一起重測。」

> **面試要點**
>
> 問：*HBM versus GDDR: why does every datacenter GPU pay for HBM?*
>
> 答題要素：位寬換頻率、立體堆疊、每 bit 功耗約一半、容量；邊界是資料能整塊放進 L2 時，大 L2 的消費卡也很快。常見誤區：說「HBM 時脈低所以比較慢」。

<div class="pb"></div>

## W01D03｜A100 到 B300：代際、精度、MIG 與三個 B300 數字

> **一句話**
>
> 每一代資料中心 GPU 同時升級顯存、卡間互連和低精度算力。最常見的錯，是拿錯口徑的數字。

### 重點

1. **A100 對 V100**：SM 80 → 108、L2 6 → 40 MB、HBM2e 2039 GB/s、NVLink 600 GB/s、PCIe Gen4、7 nm，新增 MIG 與 2:4 稀疏（`07_a100_architecture.md:9-25`）。
2. **TF32**：FP32 的 8-bit 指數加 FP16 的 10-bit 尾數，共 19 bits；範圍同 FP32，訓練不用改程式；吞吐是 FP16 的一半，156 對 312 TFLOPS（`07_a100_architecture.md:60-71`）。
3. **精度與稀疏**：以 FP32 19.5 TFLOPS 為 1 倍，TF32 8 倍、FP16 16 倍、INT8 32 倍、INT4 64 倍；「with sparsity」再翻倍，一般工作要除以 2（`07_a100_architecture.md:77-86,163-171`）。
4. **MIG 是硬體切分**：最多 7 份，每份有專屬 SM、L2 分片、顯存與頻寬；開了 MIG 卻沒建實例，CUDA 會找不到這張卡（`mig_hands_on.md:17,116`）。
5. **三個 B300 數字**：卡規格 288 GB；HGX B300 整機可用 270 GB；GB300 NVL72 整機可用 279 GB。規格表用 288，容量規劃用 270 或 279（`05_pcie_nvlink_speed_reference.md:65`）。

### 關鍵數字

| 項目                          | 數值                                | 口徑                    | 出處                                     |
| ----------------------------- | ----------------------------------- | ----------------------- | ---------------------------------------- |
| 顯存：H100／H200／B200        | 80／141／192 GB                     | 卡規格                  | `05_pcie_nvlink_speed_reference.md:53-55` |
| HGX B300 八卡顯存             | 2304 GB（按 288）對 2160 GB（按 270） | 由上列相乘，差 144 GB   | `05_pcie_nvlink_speed_reference.md:65`   |
| GB300 對 GB200：FP4／網路     | 15 對 9 PFLOPS／800 對 400 Gb/s     | 廠商口徑，網路為單向    | `nvidia_gb300.md:29-30`                  |

> **BD 說法**
>
> 30 秒：「請每家供應商都用整機可用顯存和 dense 算力報價。規格表的顯存是裸卡數字，整機會少幾個 GB；算力常標稀疏數字，一般工作要打對折。」
>
> 客戶說「規格寫 288，怎麼只看到 270？」你回：「288 是裸卡，HGX 整機可用是 270，GB200 也有 192 對 186 的差。我們把規劃基準改成 270 重算。」

> **面試要點**
>
> 問：*The B300 spec says 288 GB. Your TAM colleague's capacity plan uses 279 GB. Who is right?*
>
> 答題要素：兩者都對但口徑不同；說出 288、270、279 的來源與「初步規格」的風險。常見誤區：把 MIG 當成時間切片。

<div class="pb"></div>

## W01D04｜規格表素養：單位、方向、精度與形態

> **一句話**
>
> 同一張卡可以有好幾個「正確」數字。讀規格表的第一件事，是問單位、方向、精度、稀疏和形態。

### 重點

1. **Gbps 對 GB/s、單向對雙向**：網路業界報單向 Gbps，400G 網卡是單向 400 Gbps，也就是 50 GB/s；系統匯流排常報雙向加總的 GB/s（`nvlink_intro.md:183-190`）。
2. **NVLink 總頻寬 = link 數 × 單向速率 × 2**：B200 為 18 × 50 GB/s × 2 = 1.8 TB/s（`nvlink_intro.md:192-199`）。
3. **PCIe 單向 = GT/s × 編碼效率 × lane 數 ÷ 8**：Gen5 x16 單向約 63 GB/s、雙向約 126 GB/s；Gen6 改用 PAM-4 與 FLIT，效率約 0.945（`05_pcie_nvlink_speed_reference.md:7-23,106-122`）。
4. **同一規格，不同口徑**：PCIe 5.0 x16 雙向，速查表寫約 126（計入編碼效率），NVLink 文寫 128（未計入）。不是誰錯，引用時要標明（`05_pcie_nvlink_speed_reference.md:17`、`nvlink_intro.md:67`）。
5. **近存與片間不能比**：HBM 是 GPU 到自己顯存的頻寬，PCIe 和 NVLink 是晶片之間的頻寬（`05_pcie_nvlink_speed_reference.md:46`）。

### 關鍵數字

| 項目                                    | 數值                               | 口徑                         | 出處                                      |
| --------------------------------------- | ---------------------------------- | ---------------------------- | ----------------------------------------- |
| NVLink：V100／A100／H100／B200          | 300／600／900 GB/s／1.8 TB/s       | 每 GPU 雙向加總              | `05_pcie_nvlink_speed_reference.md:29-35` |
| NVLink 6.0                              | 3.6 TB/s 對 3.0 TB/s               | GTC 2025 宣傳對官網 2026-11  | `05_pcie_nvlink_speed_reference.md:38`    |
| NVLink 5.0 對 PCIe Gen5 x16             | 約 14 倍                           | 兩者皆雙向                   | `05_pcie_nvlink_speed_reference.md:124-137` |

> **BD 說法**
>
> 30 秒：「我們報價單上的每個頻寬數字都會標單向或雙向、每個算力數字都標精度和是否稀疏。請把其他家的數字也換成同一種口徑，比較才公平。」
>
> 客戶說「你們寫 1.8 TB/s，我們量只有 900」，你回：「1.8 是兩個方向加總，單向就是 900，您量到的是正確的。」

> **面試要點**
>
> 問：*Which numbers on a GPU datasheet would you never put on a slide without a footnote?*
>
> 答題要素：單向或雙向、Gbps 或 GB/s、dense 或 sparse、卡規格或系統可用、宣傳或官網口徑與日期。常見誤區：只會背數字，講不出怎麼算出來。

<div class="pb"></div>

## W01D05｜情境整合：延遲量級、NVLink 什麼時候必要

> **一句話**
>
> 把資料留在近的那層，是所有效能優化的起點。推理小 batch 時受頻寬限制，所以顯存常比算力更重要。

### 重點

1. **延遲量級**：運算小於 1 ns；L1 15～30 ns；HBM 250～350 ns；NVLink 單跳 80～250 ns；PCIe 往返 1～3 µs；kernel 啟動 5～15 µs（`ai_latency_pyramid.md:116-130`）。
2. **估算公式**：傳輸時間 = 延遲 + 資料量 ÷ 頻寬。小資料看延遲，大資料看頻寬（`ai_latency_pyramid.md:134-139`）。
3. **推理看頻寬**：decode 在小 batch、長上下文時受記憶體頻寬限制；batch 很大時可能轉成受算力限制（`01-kv-cache-basics/syllabus.md:51`）。
4. **NVLink 必要的場景**：張量並行每層都要 all-reduce、MoE 要 all-to-all、模型超過單卡顯存。不必要的場景：單卡推理、資料並行、小模型 LoRA（`nvlink_intro.md:217-229`）。
5. **MIG 用在多租戶推理**：一張 A100-80GB 可切成 7 份 1g.10gb，避免多個服務搶同一張卡（`07_a100_architecture.md:142-149`）。

### 關鍵數字

| 項目                  | 數值            | 口徑         | 出處                             |
| --------------------- | --------------- | ------------ | -------------------------------- |
| GPUDirect RDMA        | 2～4 µs         | 典型延遲     | `ai_latency_pyramid.md:125`      |
| AllReduce             | 50 µs～5 ms     | 單機到多機   | `ai_latency_pyramid.md:129`      |
| 磁碟 I/O              | 0.1～10 ms      | NVMe 到 HDD  | `ai_latency_pyramid.md:130`      |

> **BD 說法**
>
> 30 秒：「先問客戶是訓練還是推理、要不要多卡一起跑。推理看顯存，多卡訓練看 NVLink，單卡推理和資料並行不一定需要 NVLink。」
>
> 客戶說「我們只做單卡推理，也要買 NVLink 機型嗎？」你回：「單卡推理沒有跨卡通訊，可以先看顯存夠不夠，不必為 NVLink 多付錢。」

> **面試要點**
>
> 問：*Training versus inference: when would you insist on NVLink?*
>
> 答題要素：張量並行、MoE、超過單卡顯存；並說明資料並行的瓶頸通常在節點之間的網路。常見誤區：說「所有 AI 都需要 NVLink」。

<div class="pb"></div>

## W02D01｜PCIe 基礎：代際、lane、編碼與樹狀拓撲

> **一句話**
>
> PCIe 是伺服器裡所有裝置共用的通用高速公路，約每 3～4 年速率翻倍。它相容、開放，但對多 GPU 協作不夠快。

### 重點

1. **代際**：每代約 3～4 年、頻寬翻倍。Gen3 8 GT/s、Gen4 16、Gen5 32、Gen6 64、Gen7 128（`01_pcie_comprehensive_guide.md:29-41`）。
2. **編碼**：Gen1、Gen2 用 8b/10b，效率 80%；Gen3～Gen5 用 128b/130b，約 98.5%；Gen6 起改 PAM-4 加 FLIT 與 FEC，開銷約 5～6%（`01_pcie_comprehensive_guide.md:43-49`）。
3. **Link 與 lane**：一條 link 由 1～32 條 lane 組成，每條 lane 有發送與接收兩對差分線，所以是全雙工（`01_pcie_comprehensive_guide.md:122-124`）。
4. **樹狀拓撲**：Root Complex 在 CPU 內，是樹根；Switch 一個上游埠、多個下游埠；Endpoint 是 GPU、NVMe、網卡（`01_pcie_comprehensive_guide.md:126-131`）。
5. **分層**：事務層包 TLP 並做流量控制；資料鏈結層用 CRC 與 ACK/NAK 重傳保證完整；物理層負責鏈路訓練與編碼（`01_pcie_comprehensive_guide.md:181-190`）。

### 關鍵數字

| 項目                            | 數值                       | 口徑               | 出處                                     |
| ------------------------------- | -------------------------- | ------------------ | ---------------------------------------- |
| x16 頻寬：Gen4／Gen5／Gen6／Gen7 | 31.5／63.0／121／242 GB/s  | 單向，已扣編碼開銷 | `01_pcie_comprehensive_guide.md:36-39`   |
| Gen5 x16 雙向                   | 約 126 GB/s                | 雙向加總           | `05_pcie_nvlink_speed_reference.md:17`   |
| 空閒時鏈路狀態                  | 降到 Gen1 省電             | 負載下才恢復       | `02_single_gpu_topology_analysis.md:12`  |

> **BD 說法**
>
> 30 秒：「PCIe 是伺服器裡所有卡共用的高速公路，Gen5 x16 單向約 63 GB/s。它夠插網卡和硬碟，但 GPU 之間要大量交換資料時，就要靠 NVLink。」
>
> 客戶說「我們插的是 Gen5 卡，怎麼只跑到 Gen1？」你回：「GPU 空閒時會把鏈路降速省電，請在負載下再看一次鏈路狀態。」

> **面試要點**
>
> 問：*Explain lanes, links and why PCIe Gen6 changed its encoding.*
>
> 答題要素：lane 是一對收發差分線，link 由多條 lane 組成；Gen6 頻率太高，改用 PAM-4 一次傳 2 bit，需要 FLIT 與 FEC 糾錯。常見誤區：把 x16 的單向和雙向數字混用。

<div class="pb"></div>

## W02D02｜PCIe 拓撲：Switch、Bridge 與 NUMA

> **一句話**
>
> GPU 插在哪個插槽、經過幾層橋接、離哪顆 CPU 近，決定了它的延遲，也決定它能不能和其他裝置直接溝通。

### 重點

1. **四層模型**：Root Complex → Root Port → Switch 或 Bridge → Endpoint。Switch 和 Bridge 的 class code 都是 0x060400，差別在下游裝置數（`06_pcie_topology_hierarchy.md:7-26`）。
2. **Bridge 對 Switch**：Bridge 是 1 對 1 透明轉發，每跳數十 ns；Switch 一上 N 下，每個埠約 100～200 ns，多個裝置共用上行頻寬（`07_pcie_switch_vs_bridge.md:13-24`）。
3. **實測**：GPU 獨占一個 Bridge 時，主機到 GPU 實測 56.3 GB/s，約 Gen5 x16 的 89%（`07_pcie_switch_vs_bridge.md:146`）。
4. **多個根**：Sapphire Rapids 每顆 CPU 有多個 RC stack，裝置分散在不同 bus 號段（`04_pcie_domain_numa.md:14-18`）。
5. **跨 NUMA**：GPU 存取另一顆 CPU 下的 NVMe 要經 UPI，延遲約 2 倍；跨 host bridge 的 P2P 要看韌體，雲端環境可能受限（`04_pcie_domain_numa.md:115,135`）。

### 關鍵數字

| 項目                  | 數值             | 口徑                 | 出處                                    |
| --------------------- | ---------------- | -------------------- | --------------------------------------- |
| Switch 每埠延遲       | 約 100～200 ns   | 原文概略值           | `07_pcie_switch_vs_bridge.md:20`        |
| GPU 獨占 Bridge 的 H2D | 56.3 GB/s        | 實測，Gen5 x16       | `07_pcie_switch_vs_bridge.md:146`       |
| NUMA distance         | 21 對 10         | 跨 socket 對本地     | `04_pcie_domain_numa.md:115`            |

> **BD 說法**
>
> 30 秒：「同樣八張卡，插法不同效能可以差很多。我們出貨前會確認每張 GPU 和網卡、硬碟的拓撲，讓需要互傳資料的裝置在同一顆 CPU 底下。」
>
> 客戶說「兩台配置一樣的伺服器，跑起來速度不一樣」，你回：「先比兩台的 `nvidia-smi topo -m`，看 GPU 和網卡是不是掛在同一顆 CPU 下。」

> **面試要點**
>
> 問：*What's the difference between a PCIe switch and a bridge, and when does it matter?*
>
> 答題要素：埠數、延遲、頻寬共享、對 P2P 的影響；舉出跨 NUMA 約 2 倍延遲。常見誤區：以為 class code 能分辨兩者。

<div class="pb"></div>

## W02D03｜NVLink、NVSwitch 與 NVLink-C2C

> **一句話**
>
> NVLink 是 GPU 之間的專用快車道，NVSwitch 把它變成全互連的交換網，NVLink-C2C 則把 CPU 和 GPU 縫進同一顆超級晶片。

### 重點

1. **用減法做加法**：每代減少每條 link 的訊號線、提高單線速率。V100 每 link 8 對、A100 4 對、H100 2 對加 PAM-4；B200 的 SerDes 到 224 Gbps，單 link 才翻倍到 50 GB/s（`nvlink_intro.md:75-90`）。
2. **不只是快**：Flit 有效載荷 94% 以上；支援 Load/Store 記憶體語意和原生原子操作，可以直接讀寫別張卡的顯存（`nvlink_intro.md:31,96-103`）。
3. **NVSwitch**：全互連、非阻塞。第 1 代在 DGX-2 連 16 顆 GPU，第 4 代在 GB200 NVL72 連 72 顆，每顆 switch 7.2 TB/s（`nvlink_intro.md:140-150`）。
4. **SHARP**：在 switch 裡直接做加總，集合通訊快 2～3 倍；NVL72 機架內用 5000 多根銅纜（`nvlink_intro.md:160-174`）。
5. **NVLink-C2C**：GH200 的 CPU 與 GPU 之間 900 GB/s 雙向，約 PCIe Gen5 x16 的 7 倍，1.3 pJ/bit，支援硬體一致性。但「能存取」不等於「存取得快」，仍要看資料放哪（`nvlink_c2c.md:60,68-69,238`）。

### 關鍵數字

| 項目                     | 數值                     | 口徑               | 出處                         |
| ------------------------ | ------------------------ | ------------------ | ---------------------------- |
| 通訊延遲：PCIe 對 NVLink | 約 20 µs 對約 2 µs       | 原文常見量級       | `nvlink_intro.md:212`        |
| NVSwitch 第 3 代         | 64 埠，3.2 TB/s          | 每顆晶片，雙向     | `nvlink_intro.md:148`        |
| NVLink-C2C（GH200）      | 900 GB/s                 | 雙向，每方向 450   | `nvlink_c2c.md:68`           |

> **BD 說法**
>
> 30 秒：「NVLink 讓多張 GPU 像一張大卡在工作：頻寬是 PCIe 的十倍以上，還能直接讀寫彼此的顯存。訓練大模型、跑 MoE 模型時，它是必要條件。」
>
> 客戶說「NVLink 是不是只是比較快的 PCIe？」你回：「不只是快。它能直接讀寫別張卡的顯存、在交換器裡做加總，延遲也低一個量級。」

> **面試要點**
>
> 問：*Why did NVIDIA halve the signal pairs per link from V100 to A100?*
>
> 答題要素：晶片腳位有限，每 link 線少一半就能多一倍 link，總頻寬翻倍；和 HBM2e 加堆疊的邏輯一樣。常見誤區：以為 NVLink 只是「更快的 PCIe」。

<div class="pb"></div>

## W02D04｜GPUDirect 與 DMA：讓資料走直達車

> **一句話**
>
> GPUDirect 讓網卡、硬碟和其他 GPU 直接讀寫顯存，不再繞到 CPU 記憶體。省下的是一次拷貝、CPU 負擔和延遲。

### 重點

1. **傳統路徑**：GPU 顯存 → 系統記憶體 → 網卡，資料在 PCIe 上來回，CPU 要管緩衝區（`01_gpudirect_technology.md:19-31`）。
2. **GPUDirect RDMA**：網卡等 PCIe 裝置經 BAR 直接讀寫 GPU 顯存。前提是 IOMMU 關閉或設成 1:1 passthrough（`01_gpudirect_technology.md:13,41`）。
3. **GPUDirect Storage**：儲存到 GPU 直通，避開 bounce buffer。傳統路徑讓資料在 PCIe 上走兩次；不支援直通時會自動回退（`01_gpudirect_technology.md:132,166`）。
4. **GPUDirect P2P**：GPU 到 GPU 一跳。PCIe Switch 若開了 ACS，流量被迫繞回 Root Complex，有效頻寬減半（`02_gpudirect_p2p.md:96-104,274`）。
5. **DMA 不等於零拷貝**：zero-copy 指去掉 CPU 的中轉緩衝區，DMA 搬運仍然存在（`01_dma_engine.md:13,130`）。

### 關鍵數字

| 項目                    | 數值           | 口徑                     | 出處                       |
| ----------------------- | -------------- | ------------------------ | -------------------------- |
| A100 NVLink P2P         | 239.28 GB/s    | 實測，64 MB，單向        | `01_dma_engine.md:117`     |
| A100 經 CPU 中繼        | 11.76 GB/s     | 實測，每方向等效         | `01_dma_engine.md:118`     |
| GDS 直通頻寬            | 至少 2 倍      | 官方對硬體路徑的口徑     | `01_gpudirect_technology.md:174` |

> **BD 說法**
>
> 30 秒：「GPUDirect 讓資料走直達車，不用先下車到 CPU 記憶體再上車。同一台 A100，GPU 直連約 239 GB/s，繞道 CPU 只有約 12 GB/s，差約 20 倍。」
>
> 客戶說「我們開了 GDS 但沒變快」，你回：「GDS 有幾個前提：ACS、IOMMU 設定、裝置在同一個 Root Complex 下。我請工程師一起檢查是不是回退到相容模式。」

> **面試要點**
>
> 問：*Walk me through what changes in the data path when GPUDirect RDMA is enabled.*
>
> 答題要素：少一次系統記憶體拷貝、CPU 只管控制面、BAR 映射、IOMMU 與 ACS 前提。常見誤區：說「GDS 一定繞過 CPU、一定快兩倍」。

<div class="pb"></div>

## W02D05｜拓撲判讀與 CXL

> **一句話**
>
> 判斷一台 GPU 伺服器，先看 `nvidia-smi topo -m`。CXL 則是下一代把記憶體變成可共享資源的介面。

### 重點

1. **拓撲代碼由近到遠**：NV#（NVLink）→ PIX（同一 bridge）→ PXB（多層 bridge）→ PHB（經 CPU Root Complex）→ NODE → SYS（跨 CPU socket）。SYS 不支援 GPUDirect P2P（`02_single_gpu_topology_analysis.md:106-114`、`02_gpudirect_p2p.md:266`）。
2. **單卡也要看拓撲**：跨 NUMA 存取系統記憶體約多 2 倍延遲；執行緒要綁在 GPU 所在的 NUMA 節點（`02_single_gpu_topology_analysis.md:11,169-173`）。
3. **CXL 解決什麼**：PCIe 不一致、DDR 腳位效率低。Gen5 x16 用 64 根訊號腳給 64 GB/s 每方向，DDR5-6400 用約 200 根只給 50 GB/s（`08_cxl_interconnect_overview.md:16-18`）。
4. **代價**：CXL 每腳頻寬約 DDR 的 8 倍，但空閒延遲約 DDR 的 2 倍（`08_cxl_interconnect_overview.md:159`）。
5. **演進與定位**：CXL 2.0 做資源池化，3.0 擴到 4096 個端點；適合機架級，不是資料中心級（`08_cxl_interconnect_overview.md:74,161`）。

### 關鍵數字

| 項目                     | 數值               | 口徑         | 出處                                      |
| ------------------------ | ------------------ | ------------ | ----------------------------------------- |
| CXL 埠內往返延遲         | 21 ns／25 ns       | 共同時脈／獨立時脈，論文實測 | `08_cxl_interconnect_overview.md:86` |
| CXL 3.0 規模             | 4096 個端點        | 規格上限     | `08_cxl_interconnect_overview.md:74`      |
| 跨 socket 延遲           | 約 2 倍            | 原文概略值   | `02_single_gpu_topology_analysis.md:11`   |

> **BD 說法**
>
> 30 秒：「看一台 GPU 伺服器，我會先秀 `nvidia-smi topo -m`：GPU 之間是 NVLink、同一個 switch，還是要跨 CPU，一眼就知道多卡效能的上限。」
>
> 客戶說「CXL 會不會取代 NVLink？」你回：「兩者層級不同。CXL 主要做記憶體擴充與共享，NVLink 是 GPU 之間的高速互連，現在是分層搭配使用。」

> **面試要點**
>
> 問：*How would you read `nvidia-smi topo -m` for an 8-GPU server?*
>
> 答題要素：說出代碼由近到遠的順序、SYS 代表跨 socket、和 NUMA 綁核的關係。常見誤區：以為 PIX 和 NUMA 是同一件事。

<div class="pb"></div>

## W03D01｜GB300 NVL72：一個機架就是一台電腦

> **一句話**
>
> GB300 NVL72 把 72 顆 GPU 和 36 顆 CPU 放進一個機架、連成單一 NVLink 域。採購的單位，從「一台伺服器」變成「一整櫃」。

### 重點

1. **組成**：72 顆 Blackwell Ultra GPU（B300）經 NVLink 5 與 NVSwitch 連成單一域；36 顆 Grace CPU 各自經 NVLink-C2C 連本地 GPU（`nvidia_gb300.md:9`）。
2. **晶片**：Blackwell 是雙晶片封裝，2080 億電晶體，兩個 die 之間 10 TB/s（`nvidia_gb300.md:13`）。B300 最多 160 個 SM、640 個第五代 Tensor Core；NVFP4 讓顯存占用約降 1.8 倍（`nvidia_gb300.md:17-19`）。
3. **CPU 與 GPU**：每顆 Grace 經兩條 C2C 各連一顆 GPU，單條 450 GB/s 雙向，一個 Superchip 合計 900 GB/s；兩顆 CPU 之間用 Clinks，約 150 GB/s（`nvidia_gb300.md:52-58,178-184`）。
4. **實測**：主機到 GPU 單卡約 210.7 GB/s，是單向理論 225 的 93%；對照 PCIe Gen5 x16 單卡約 56 GB/s（`nvidia_gb300.md:158-172`）。
5. **對 GB200**：FP4 算力 15 對 9 PFLOPS、每 GPU 網路 800 對 400 Gb/s（`nvidia_gb300.md:29-30`）。

### 關鍵數字

| 項目                       | 數值              | 口徑                     | 出處                       |
| -------------------------- | ----------------- | ------------------------ | -------------------------- |
| C2C：單條／每 Superchip    | 450／900 GB/s     | 雙向                     | `nvidia_gb300.md:52-53`    |
| H2D 實測：C2C 對 PCIe Gen5 | 約 210 對約 56 GB/s | 單卡實測，nvbandwidth   | `nvidia_gb300.md:158,172`  |
| 每 GPU 可用顯存            | 279 GB            | NVL72 系統可用，初步規格 | `nvidia_gb300.md:28,33-37` |

> **BD 說法**
>
> 30 秒：「NVL72 是把一整櫃當一台電腦賣：72 顆 GPU 在同一個 NVLink 域裡，可以像一張超大的卡一起跑。客戶買的不再是伺服器數量，而是機架、電力和散熱一起規劃。」
>
> 客戶說「900 GB/s 是每張 GPU 的嗎？」你回：「不是，是一顆 CPU 帶兩顆 GPU 的合計，每顆 GPU 到 CPU 是 450 GB/s 雙向。」

> **面試要點**
>
> 問：*What does the 900 GB/s NVLink-C2C figure actually mean in a GB300 system?*
>
> 答題要素：900 是 Superchip 合計，每條 450 雙向、單向 225；實測 210 約 93%。常見誤區：把 900 當成每張卡的單向頻寬。

<div class="pb"></div>

## W03D02｜延遲金字塔：每往上一層，慢一到兩個數量級

> **一句話**
>
> 晶片內是奈秒，顯存與互連是百奈秒，網路是微秒，儲存是毫秒。好的系統設計，是讓資料盡量待在下層。

### 重點

1. **速算口訣**：1 個 GPU 週期約 0.5 ns，把 1 ns 想成 1 公尺（`ai_latency_pyramid.md:13-17`）。
2. **第 1 層・晶片內**：暫存器約 0.5 ns、L1 15～30 ns、L2 100～120 ns；L2 已比暫存器慢 200 倍（`ai_latency_pyramid.md:66-74`）。
3. **第 2 層・顯存與互連**：HBM3 250～350 ns；NVLink 直連 80～120 ns、經 NVSwitch 150～250 ns；PCIe Gen5 往返 1～3 µs（`ai_latency_pyramid.md:78-87`）。
4. **第 3 層・網路**：InfiniBand RDMA 1.5～2 µs；kernel 啟動 5～15 µs，用 CUDA Graphs 可降到 3～5 µs；跨機比機內慢 10～100 倍（`ai_latency_pyramid.md:94-101`）。
5. **第 4 層・儲存**：NVMe 隨機讀 80～120 µs；物件儲存 30～100 ms；I/O 是計算的 10,000 倍以上（`ai_latency_pyramid.md:105-112`）。

### 關鍵數字

| 項目                              | 數值                         | 口徑                  | 出處                          |
| --------------------------------- | ---------------------------- | --------------------- | ----------------------------- |
| 以 1 ns ≈ 1 m 換算：HBM／PCIe 往返 | 約 300 m／1～3 km            | 由上列延遲換算        | `ai_latency_pyramid.md:17,80,86` |
| Ring AllReduce                    | 2(N−1)/N ×（延遲 + 量 ÷ 頻寬） | 簡易估算模型          | `ai_latency_pyramid.md:142-143` |
| 每跨一層                          | 慢 1～2 個數量級             | 原文總結              | `ai_latency_pyramid.md:156`   |

> **BD 說法**
>
> 30 秒：「如果 GPU 讀顯存是走 300 公尺，經 PCIe 回 CPU 就是走 1 到 3 公里，讀硬碟要上百公里。所以我們設計時會讓資料盡量留在 GPU 和 NVLink 這一層。」
>
> 客戶說「GPU 一直在等資料」，你回：「多半是資料掉到了上層，例如每一步都從儲存或 CPU 記憶體讀。我們先找出資料卡在哪一層。」

> **面試要點**
>
> 問：*Estimate how long moving 1 GB over PCIe Gen5 x16 takes. What dominates?*
>
> 答題要素：1 GB ÷ 約 63 GB/s ≈ 16 ms，延遲只有微秒級，所以頻寬主導；小資料則相反。常見誤區：小訊息也只看頻寬。

<div class="pb"></div>

## W03D03｜TPU 101：用專用換通用

> **一句話**
>
> TPU 押注「AI 約等於大規模矩陣乘」，用 systolic array 和編譯器換掉 GPU 的通用性。甜蜜區是大規模規則計算，短板是不規則與小 batch。

### 重點

1. **根本假設**：訓練與推理約等於大規模矩陣乘加，加上少量逐元素運算（`tpu_101.md:34`）。
2. **MXU**：固定規模的 systolic array，v6e 與 TPU7x 是 256 × 256，此前是 128 × 128。資料像心跳一樣在陣列裡推進，幾乎沒有指令調度（`tpu_101.md:74-84`）。
3. **資料流不同**：GPU 是「讀 → 算 → 寫」反覆循環；TPU 是「讀一次 → 流過陣列 → 累加」，資料進陣列後不再耗外部頻寬（`tpu_101.md:104-116`）。
4. **系統優先**：v1 是 PCIe 推理卡；v3 組成 Pod，v4 引入 3D torus 與光交換；Pod 以 2D／3D torus 經 ICI 相連（`tpu_101.md:148,154`）。
5. **甜蜜區與短板**：適合大模型訓練、高吞吐批量推理、規則的密集運算；不適合不規則稀疏計算、大量分支、小 batch（`tpu_101.md:350-362`）。

### 關鍵數字

| 項目                 | 數值                       | 口徑              | 出處              |
| -------------------- | -------------------------- | ----------------- | ----------------- |
| MXU 陣列：v6e 以後   | 256 × 256                  | 官方架構頁        | `tpu_101.md:74`   |
| MXU 陣列：v6e 以前   | 128 × 128                  | 官方架構頁        | `tpu_101.md:74`   |
| Pod 拓撲             | 2D／3D torus               | 經 ICI 互連       | `tpu_101.md:154`  |

> **BD 說法**
>
> 30 秒：「TPU 是為大規模、規則的矩陣運算量身打造的，配合 Google 的編譯器效率很高；GPU 的優勢是通用和成熟的軟體生態。選哪個，看工作負載夠不夠規則、團隊願不願意走 TPU 的軟體路線。」
>
> 客戶說「Google 都用 TPU，我們是不是也該考慮？」你回：「先看三件事：模型是不是規則的大矩陣運算、batch 大不大、團隊能不能接受換軟體框架。」

> **面試要點**
>
> 問：*Compare GPU Tensor Cores and TPU MXUs in one minute.*
>
> 答題要素：指令調度對資料流、開發者控制權對編譯器、單卡優先對系統優先；講出各自甜蜜區。常見誤區：說 TPU「就是更快的 GPU」。

<div class="pb"></div>

## W03D04｜GPGPU vs NPU、CPU AMX、昇騰 950

> **一句話**
>
> 對手晶片不是「比較慢的 GPU」，而是在不同取捨上押注：NPU 押專用與能效，CPU 的 AMX 押小 batch 與低延遲。比較之前，先對齊精度口徑。

### 重點

1. **NPU 的取捨**：Cube 單元做矩陣、Vector 單元做向量；靜態圖優化、量化友好；動態圖和 FP32 訓練支援有限（`GPGPU_vs_NPU_大模型推理训练对比.md:159-164`）。
2. **H100 對昇騰 910B**：FP16 dense 989.5 TFLOPS 對 INT8 320 TOPS，精度不同不能直接比；顯存 80 對 32 GB、頻寬 3.35 對 1.2 TB/s；互連 NVLink 900 對 HCCS 400 GB/s。910B 數字為非官方口徑（`GPGPU_vs_NPU_大模型推理训练对比.md:170-175`）。
3. **CPU AMX**：Sapphire Rapids 起的矩陣指令。BF16 估算每顆 CPU 106～130 TFLOPS，RTX 5090 為 209.5 dense。小 batch、即時性要求高時用 AMX，大 batch 和訓練用 GPU（`03_amx_vs_tensorcore.md:9,41,54`）。
4. **昇騰 950**：AI Core 是 1 個 Cube 加 2 個 Vector，Cube 每週期 4096 FMA；L2 5 TB/s 是晶片上頻寬，不是 HBM（`Ascend950_微架构速查.md:9-10,15-22`）。
5. **資料缺口**：昇騰 950 稀疏注意力 prefill 410 TFLOPS、峰值 95%，為廠商自報；HBM、功耗、互連在公開資料裡都沒有（`Ascend950_微架构速查.md:49-50`）。

### 關鍵數字

| 項目                    | 數值                     | 口徑                  | 出處                                         |
| ----------------------- | ------------------------ | --------------------- | -------------------------------------------- |
| 同為 INT8 的能效：H100  | 約 5.65 TOPS/W           | 3958 TOPS ÷ 700 W     | `GPGPU_vs_NPU_大模型推理训练对比.md:173`     |
| TDP：H100 對 910B       | 700 對 310 W             | 廠商規格              | `GPGPU_vs_NPU_大模型推理训练对比.md:258`     |
| AMX 延遲對 GPU          | 微秒級對 10～50 µs       | GPU 含 PCIe 與 kernel 啟動 | `03_amx_vs_tensorcore.md:162`           |

> **BD 說法**
>
> 30 秒：「比較不同晶片時，第一步是對齊口徑：同一種精度、同樣是 dense。INT8 的 TOPS 和 FP16 的 TFLOPS 不能直接比。對齊之後，再比顯存、互連和軟體生態。」
>
> 客戶說「國產卡的每瓦算力比較好看」，你回：「先確認是哪種精度、是不是稀疏數字。同為 INT8 時，H100 約 5.65 TOPS/W，我們用同口徑一起看。」

> **面試要點**
>
> 問：*A prospect says NPUs beat GPUs on efficiency. How do you respond?*
>
> 答題要素：先承認在特定場景成立；再對齊精度與稀疏口徑；補上顯存、互連、生態三個維度；最後提議用客戶模型實測。常見誤區：直接否認對手的數字。

<div class="pb"></div>

## W03D05｜資料中心市場：算力最後要落在電力和機房上

> **一句話**
>
> GPU 要有電、有機房才能上線。中國市場是「高空置」與「AI 容量短缺」並存的雙速市場；美國卡電力，中國卡晶片。

### 重點

1. **規模**：SemiAnalysis 逐棟建模 60 多家營運商、1000 多座設施，估計中國已交付容量超過 24 GW（`china-dc-boom-semianalysis.md:9`）。
2. **雙速市場**：2026 上半年，兩家美股上市房東合計簽下約 1.3 GW 批發訂單，零售不到 10 MW。舊的低密度機櫃空著，新建的 AI 整棟樓很快填滿（`china-dc-boom-semianalysis.md:19-21`）。
3. **瓶頸鏡像**：美國卡電力，包括並網排隊和變壓器交期；中國卡晶片（`china-dc-boom-semianalysis.md:70`）。
4. **交付速度**：100 MW 設施的標準交期，從雲端時代約 18 個月壓到 AI 時代約 12 個月（`china-dc-boom-semianalysis.md:72`）。
5. **讀數字的口徑**：24 GW 等數字是模型估算與媒體報導的上限，不是公司揭露；已營運、已簽約、已規劃是三種狀態（`china-dc-boom-semianalysis.md:149`）。

### 關鍵數字

| 項目                          | 數值              | 口徑          | 出處                                |
| ----------------------------- | ----------------- | ------------- | ----------------------------------- |
| 五家超大規模業者合計容量      | 約 6 GW → 約 21 GW | 2023 底到 2030，模型預測 | `china-dc-boom-semianalysis.md:143` |
| 年新增容量                    | 約 1 GW → 每年 3～4 GW | 雲端時代到 2026～2027 | `china-dc-boom-semianalysis.md:144` |
| 電力、冷卻、PUE               | 待補              | repo 無原文，讀外部書目 T3、T6 | `01_syllabus.md` 第 4.2 節 |

> **BD 說法**
>
> 30 秒：「GPU 交貨只是第一步，機房和電力常是更長的路徑。報價時我會一起問：電力和機櫃準備好了沒有、每櫃能供多少電、散熱用氣冷還是液冷。」
>
> 客戶說「GPU 到了就能上線吧？」你回：「要看機房。整櫃系統對電力和散熱的要求很高，我們先確認場地條件，避免設備到了卻沒地方放。」

> **面試要點**
>
> 問：*What constrains AI datacenter build-out in the US versus China?*
>
> 答題要素：美國卡電力與許可，中國卡晶片；交期約 12 個月；所有市場數字要標「模型估算」。常見誤區：把模型估算當成公司揭露的數字。

<div class="pb"></div>

## 模組一自我檢測（15 題）

閉卷作答，每題寫一兩句，填上 1～5 的信心分數。做完翻到下一頁對答案。

| #   | 題目                                                                             | 我的答案 | 信心 |
| --- | -------------------------------------------------------------------------------- | -------- | ---- |
| 1   | V100 的 5120 個 CUDA core，該拿哪個數字和 CPU 核心數比？是多少？                  |          |      |
| 2   | HBM 和 GDDR 各用什麼換什麼？A100 的 2039 GB/s 怎麼算出來？                        |          |      |
| 3   | B300 的 288、270、279 各是什麼？容量規劃用哪個？                                 |          |      |
| 4   | B200 的 NVLink 1.8 TB/s 怎麼算？單向是多少？                                     |          |      |
| 5   | 哪三種情況一定需要 NVLink？哪兩種情況不一定需要？                                |          |      |
| 6   | PCIe Gen5 x16 單向約多少？Gen6 為什麼改編碼方式？                                 |          |      |
| 7   | PCIe Switch 和 Bridge 差在哪？跨 NUMA 大約多慢？                                  |          |      |
| 8   | NVLink 除了快，還有哪兩個 PCIe 沒有的能力？                                       |          |      |
| 9   | A100 上 GPU 直連和經 CPU 中繼，實測各約多少？ACS 開啟會怎樣？                    |          |      |
| 10  | `nvidia-smi topo -m` 的代碼由近到遠怎麼排？哪一個不支援 GPUDirect P2P？           |          |      |
| 11  | GB300 的 900 GB/s C2C 頻寬指的是什麼範圍？                                       |          |      |
| 12  | 延遲金字塔四層各是什麼量級？                                                     |          |      |
| 13  | TPU 的甜蜜區和短板各是什麼？                                                     |          |      |
| 14  | 比較 H100 和昇騰 910B 的算力前，要先對齊什麼？                                   |          |      |
| 15  | 美國和中國建 AI 資料中心的主要瓶頸各是什麼？                                     |          |      |

<div class="pb"></div>

## 自我檢測參考答案

1. 比 SM 數。V100 有 80 個 SM，5120 = 80 × 64。（W01D01）
2. HBM 用寬位寬換低時脈，GDDR 用高時脈換窄位寬。5 × 1024 bits × 1.593 GHz × 2 ÷ 8 = 2039 GB/s。（W01D02）
3. 288 是卡規格；270 是 HGX B300 整機可用；279 是 GB300 NVL72 整機可用。規劃用 270 或 279，並註明初步規格。（W01D03）
4. 18 條 link × 50 GB/s 單向 × 2 = 1.8 TB/s，單向是 900 GB/s。（W01D04）
5. 一定需要：張量並行、MoE、模型超過單卡顯存。不一定需要：單卡推理、資料並行。（W01D05）
6. 約 63 GB/s。Gen6 速率高到要改用 PAM-4 一次傳 2 bit，並靠 FLIT 與 FEC 糾錯。（W02D01）
7. Bridge 1 對 1 轉發、每跳數十 ns；Switch 一上 N 下、每埠約 100～200 ns、共用上行頻寬。跨 NUMA 延遲約 2 倍。（W02D02）
8. Load/Store 記憶體語意，可以直接讀寫別張卡的顯存；原生原子操作。另可答 NVSwitch 的 SHARP 網內加總。（W02D03）
9. 直連約 239 GB/s，經 CPU 中繼約 12 GB/s。ACS 開啟會讓 P2P 流量繞回 Root Complex，有效頻寬減半。（W02D04）
10. NV# → PIX → PXB → PHB → NODE → SYS。SYS 跨 CPU socket，不支援 GPUDirect P2P。（W02D05）
11. 一顆 Grace CPU 帶兩顆 GPU 的合計，每條 450 GB/s 雙向。（W03D01）
12. 晶片內奈秒、顯存與互連百奈秒、網路微秒、儲存毫秒。（W03D02）
13. 甜蜜區：大模型訓練、批量推理、規則的密集運算。短板：不規則稀疏、大量分支、小 batch。（W03D03）
14. 同一種精度，以及同樣是 dense 或同樣是稀疏。910B 的數字還是非官方口徑。（W03D04）
15. 美國卡電力與許可，中國卡晶片。（W03D05）

**計分**：答對 12 題以上，進入模組二。「高信心但答錯」的題回到對應頁重讀，三天後再測一次。

<div class="pb"></div>

## 出處索引與待查清單

本書所有數字都來自 AI-fundamentals repo，行號以 2026-11-10 的版本為準。上游文章為簡體中文。

| 檔名                                         | 完整路徑                                                          |
| -------------------------------------------- | ----------------------------------------------------------------- |
| `01_gpu_characteristics.md`                  | `01_hardware_architecture/nvidia/understand_gpu_architecture/`    |
| `02_gpu_memory.md`、`07_a100_architecture.md` | `01_hardware_architecture/nvidia/understand_gpu_architecture/`    |
| `mig_hands_on.md`                            | `01_hardware_architecture/nvidia/`                                |
| `01_hbm_evolution.md`、`ai_latency_pyramid.md` | `01_hardware_architecture/performance/`                         |
| `05_pcie_nvlink_speed_reference.md`          | `01_hardware_architecture/performance/`                           |
| `02_single_gpu_topology_analysis.md`、`03_amx_vs_tensorcore.md`、`04_pcie_domain_numa.md` | `01_hardware_architecture/performance/` |
| `01_pcie_comprehensive_guide.md`、`06_pcie_topology_hierarchy.md`、`07_pcie_switch_vs_bridge.md`、`08_cxl_interconnect_overview.md` | `01_hardware_architecture/pcie/` |
| `nvlink_intro.md`                            | `01_hardware_architecture/nvlink/`                                |
| `nvlink_c2c.md`、`nvidia_gb300.md`           | `01_hardware_architecture/superchips/`                            |
| `01_gpudirect_technology.md`、`02_gpudirect_p2p.md` | `01_hardware_architecture/gpudirect/`                      |
| `01_dma_engine.md`                           | `01_hardware_architecture/dma/`                                   |
| `tpu_101.md`                                 | `01_hardware_architecture/tpu/`                                   |
| `GPGPU_vs_NPU_大模型推理训练对比.md`          | `01_hardware_architecture/nvidia/`                                |
| `Ascend950_微架构速查.md`                     | `01_hardware_architecture/ascend/`                                |
| `01_device_query.md`                         | `03_ai_cluster_ops/01_gpu_ops/`                                   |
| `china-dc-boom-semianalysis.md`              | `03_ai_cluster_ops/05_datacenter/`                                |
| `01-kv-cache-basics/syllabus.md`             | `10_ai_related_course/kv_cache_course/`                           |

**待查，請勿寫進對外文件**：

- repo 一篇說 A100 的 FP32 吞吐可達 V100 兩倍，但同篇的 19.5 TFLOPS 對不上這個說法。
- repo 兩篇對 A100 的 BF16 312 TFLOPS 是 dense 還是稀疏口徑說法不同。
- 昇騰 910B 的規格為非官方口徑；昇騰 950 的 HBM、功耗、互連沒有公開資料。
- 資料中心的電力、冷卻、PUE 與 SuperPOD 參考架構，repo 沒有原文，請讀課綱指定的外部書目 T3、T6。

查證路徑：NVIDIA Ampere 架構白皮書、A100 datasheet、各廠商官方規格頁。
