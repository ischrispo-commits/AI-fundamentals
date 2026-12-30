# 模組二精華版：集群、網路與雲原生平台（第 4～6 週，15 天）

| 項目     | 內容                                                                                                   |
| -------- | ------------------------------------------------------------------------------------------------------ |
| 給誰     | 準備 TMM／PMM／TAM／Evangelist 面試的自學者，以及需要對客戶講技術的 BD                                 |
| 涵蓋     | 第 4 週 GPU 運維與切分、第 5 週 Scale-out 網路與排程、第 6 週雲原生平台與 AI 儲存                      |
| 每頁結構 | 一句話 → 重點 → 關鍵數字與口徑 → BD 說法 → 面試要點                                                    |
| 怎麼讀   | 每天一頁約 15 分鐘。先只看標題，闔上書寫下一句話和三個數字，再對照內容。隔 3 天、7 天各重看一次        |
| 資料截至 | repo 2026-11-10 版本。實測數字附測試環境；廠商宣稱的效能一律標「廠商口徑」                            |
| 出處寫法 | 括號內是 repo 檔名與行號，完整路徑見書末出處索引                                                       |

<div class="pb"></div>

## 模組地圖：從一張卡的健康，到一整個平台

```mermaid
flowchart LR
    W4["第 4 週 運維與切分<br/>利用率迷思、DCGM<br/>排障、虛擬化"] --> W5["第 5 週 網路與排程<br/>IB 與 RoCE、NCCL<br/>Gang、拓撲感知"]
    W5 --> W6["第 6 週 雲原生平台<br/>Device Plugin、HAMi<br/>LWS、llm-d、AI 儲存"]
```

| 日     | 主題                                 | 一句話                                                       |
| ------ | ------------------------------------ | ------------------------------------------------------------ |
| W04D01 | GPU 利用率迷思與 nvidia-smi          | 利用率 100% 只代表有程式在跑，不代表算力用滿                 |
| W04D02 | DCGM 監控與健康檢查                  | nvidia-smi 看當下，DCGM 看叢集與趨勢                         |
| W04D03 | 驅動排障、XID 與進程管理             | 先分類問題，XID 代碼是最快的線索                             |
| W04D04 | GPU 虛擬化四條路                     | 隔離越強越不靈活                                             |
| W04D05 | 切分選型與 TAM 案例結構              | 選型看隔離、粒度、硬體                                       |
| W05D01 | InfiniBand                           | 不丟包、繞過 CPU、集中算路由                                 |
| W05D02 | NCCL 演算法與效能模型                | 小資料看延遲，大資料看頻寬                                   |
| W05D03 | NCCL 基準測試                        | 頻寬曲線是叢集的體檢報告                                     |
| W05D04 | IB 對 RoCE 與乙太網                  | 都能做 RDMA，差在延遲、管理與成本                            |
| W05D05 | GPU 排程三個盲區                     | 碎片化、拓撲、全到齊才開跑                                   |
| W06D01 | Container Toolkit 與 Device Plugin   | 容器用 GPU 需要的兩根管子                                    |
| W06D02 | Kueue、HAMi、KAI                     | 誰排隊、誰切卡、誰做完整排程                                 |
| W06D03 | LWS 與 llm-d                         | 多機推理要成組啟停、要懂 KV Cache 的路由                     |
| W06D04 | AI 儲存                              | 訓練 I/O 與推理 KV Cache 是兩種壓力                          |
| W06D05 | 企業 GPU 平台參考架構                | 每一層都有預設方案與替代方案                                 |

<div class="pb"></div>

## W04D01｜GPU 利用率迷思：100% 不代表用滿

> **一句話**
>
> 「GPU 利用率 100%」只代表有 kernel 在跑，不代表算力被用滿。判斷 GPU 忙不忙，要看功耗、SM Active 和 MFU。

### 重點

1. **定義**：GPU 利用率是採樣週期內「有 kernel 在執行」的時間占比。它只看有沒有在跑，不看用了多少核心（`02_gpu_utilization_myth.md:27,37`）。
2. **真實案例**：調整後 GPU 利用率 100%，MFU 卻只有約 20%；LLM 訓練常見 MFU 是 35%～45%。改用融合 kernel 後，MFU 從 20% 到 38%，訓練快 4 倍（`02_gpu_utilization_myth.md:15-19,69`）。
3. **nvidia-smi 沒有 SM 利用率**：`utilization.gpu` 和預設的 GPU-Util 是同一個口徑。真正的 SM Active 要從 DCGM 的 Field 1002 取（`09_gpu_busy_check.md:9-11`）。
4. **假忙**：一直跑 memcpy 時，GPU-Util 顯示 100%，功耗和溫度卻不動；很短又很頻繁的 kernel 也會造成同樣假象（`09_gpu_busy_check.md:54-56`）。
5. **判讀三件套**：`utilization.gpu`、`utilization.memory` 加功耗。前者低、後者高，是受記憶體限制的訊號（`03_nvidia_smi_guide.md:117-123`）。

### 關鍵數字

| 項目                    | 數值              | 口徑                     | 出處                                 |
| ----------------------- | ----------------- | ------------------------ | ------------------------------------ |
| 案例 MFU：調整前／調整後 | 約 20%／38%       | 單一客戶案例，訓練快 4 倍 | `02_gpu_utilization_myth.md:19,69`   |
| LLM 訓練常見 MFU        | 35%～45%          | 原文引用的業界範圍       | `02_gpu_utilization_myth.md:19`      |
| SM Active               | DCGM Field 1002   | NVML 查不到              | `09_gpu_busy_check.md:67`            |

> **BD 說法**
>
> 30 秒：「利用率 100% 不代表機器用滿，它只表示有程式在跑。我們會幫您看功耗、SM Active 和 MFU，這三個數字才說明算力用了幾成。」
>
> 客戶說「GPU 利用率 100%，訓練卻很慢」，你回：「先看功耗和溫度有沒有跟著上來。常見原因是資料搬運卡住或 kernel 太小太碎，不一定要加卡。」

> **面試要點**
>
> 問：*A customer reports 100% GPU utilization but training is 3x slower than expected. Walk me through your first hour.*
>
> 答題要素：用功耗和溫度排除假忙、看 DCGM SM Active、用 nsys 看時間線找誰在等誰、算 MFU。常見誤區：直接建議加卡或換新卡。

<div class="pb"></div>

## W04D02｜DCGM 監控與三層健康檢查

> **一句話**
>
> nvidia-smi 看單機的當下，DCGM 看整個叢集與趨勢。健康檢查分三層，從 10 秒掃一眼到 5 分鐘以上的壓力測試。

### 重點

1. **DCGM 多了什麼**：SM Active 與 Occupancy、DRAM Active、PCIe 吞吐，以及原生的 Prometheus exporter（`05_dcgm_monitoring.md:9-18`）。
2. **常用 Field**：203 與 GPU-Util 同口徑；1002 是 SM Active；1003 是 Occupancy；1005 是 DRAM Active。204 高於 80% 而 SM Active 低，就是受記憶體限制（`05_dcgm_monitoring.md:86-96`）。
3. **三級診斷**：`dcgmi diag -r 1/2/3`，從快速冒煙到全力壓測。MIG 模式在各卡不一致時無法執行（`05_dcgm_monitoring.md:159-174`）。
4. **健康檢查三層**：L1 小於 10 秒，看溫度、功耗、顯存；L2 小於 1 分鐘，看 NVLink、ECC、MIG、PCIe；L3 超過 5 分鐘，跑 DCGM 診斷、NCCL 與 P2P 測試（`06_gpu_health_check.md:11-15`）。
5. **ECC 怎麼看**：Volatile 是本次載入以來的錯誤，Aggregate 是累計；Uncorrectable 大於 0 就嚴重。Ampere 起要看 Remapped Rows（`03_nvidia_smi_guide.md:145-147`）。

### 關鍵數字

| 項目                    | 數值              | 口徑                        | 出處                              |
| ----------------------- | ----------------- | --------------------------- | --------------------------------- |
| Aggregate ECC 正常範圍  | 單卡累計少於 100  | 原文經驗值，屬正常老化      | `03_nvidia_smi_guide.md:146`      |
| H100 滿載溫度           | 約 65～72°C       | 原文經驗值                  | `03_nvidia_smi_guide.md:137`      |
| 功耗等於上限            | 卡在功耗牆        | Power Draw 一直等於 Power Limit | `03_nvidia_smi_guide.md:137`  |

> **BD 說法**
>
> 30 秒：「我們交機前會跑完三層健康檢查，包括 DCGM 壓力診斷和 NCCL 頻寬測試，並附上報告。上線後用 DCGM 接 Prometheus，您能看到每張卡的趨勢，不只是當下的數字。」
>
> 客戶說「怎麼知道這批 GPU 是健康的？」你回：「看三層：溫度功耗、ECC 和 NVLink、壓力測試。我們可以把三層結果做成一頁驗收報告。」

> **面試要點**
>
> 問：*Prepare a QBR for a customer running 256 GPUs. Which health metrics go in?*
>
> 答題要素：ECC 與 XID 趨勢、NVLink 錯誤、SM Active 分布、功耗牆與溫度、診斷結果，再給擴容或汰換建議。常見誤區：只報 GPU-Util 平均值。

<div class="pb"></div>

## W04D03｜驅動排障、XID 與進程管理

> **一句話**
>
> GPU 出事時先分類：驅動沒載入、版本不符、GPU 掉線，還是應用自己的錯。XID 代碼是最快的線索。

### 重點

1. **現象速查**：「No devices were found」多半是驅動未載入或被 nouveau 占用；指令卡住就查 dmesg 裡的 XID；更新後版本不符，多半是 DKMS 編譯失敗或沒重開；lspci 看得到卻 nvidia-smi 看不到，可能是 PCIe AER 錯誤把卡隔離了（`08_gpu_driver_troubleshooting.md:11-17`）。
2. **XID 代碼**：31 是記憶體頁錯誤，多為應用問題；43 是應用觸發，GPU 仍健康；48 是雙位元 ECC 錯誤；79 是 GPU 從匯流排掉線，官方建議整機重啟並檢查插槽與供電（`03_nvidia_smi_guide.md:191-198`）。
3. **Compute Mode**：Default 可多進程共享；EXCLUSIVE_PROCESS 同時只允許一個進程；PROHIBITED 禁止使用（`07_gpu_process_management.md:23-28`）。
4. **共享方式**：Default 是時間片輪轉；MPS 讓多個進程的 kernel 真正並行，需 Volta 以上；MIG 是硬切分（`07_gpu_process_management.md:46-53`）。
5. **殘留的 context**：用 `fuser -v /dev/nvidia*` 找；先等約 30 秒自動回收，再考慮 GPU reset，失敗的兜底是重開機（`07_gpu_process_management.md:101-116`）。

### 關鍵數字

| 項目               | 數值                 | 口徑                 | 出處                                     |
| ------------------ | -------------------- | -------------------- | ---------------------------------------- |
| XID 79             | GPU 從匯流排掉線     | 官方 Xid 目錄，2026-11 | `03_nvidia_smi_guide.md:197`           |
| context 自動回收   | 通常少於 30 秒       | 原文經驗值           | `07_gpu_process_management.md:112`       |
| MPS 支援           | Volta 以上           | SM 7.0 起            | `07_gpu_process_management.md:53`        |

> **BD 說法**
>
> 30 秒：「客戶回報 GPU 異常時，我們第一步收三樣東西：XID 代碼、nvidia-smi 輸出、驅動版本。多數問題靠這三樣就能分成應用、驅動、硬體三類，處理時間會短很多。」
>
> 客戶說「GPU 一直報 XID 79」，你回：「XID 79 表示 GPU 從匯流排掉線，多半是 PCIe 鏈路或硬體。先整機重啟，再檢查插槽、供電與轉接卡，並跑 DCGM 診斷。」

> **面試要點**
>
> 問：*The fix needs a driver upgrade with downtime. How do you communicate this to the customer's VP?*
>
> 答題要素：先講影響與風險、給兩個維護時段、說明回退方案、承諾事後報告。常見誤區：只講技術細節，不講對業務的影響。

<div class="pb"></div>

## W04D04｜GPU 虛擬化：四條路

> **一句話**
>
> 一張 GPU 給多人用有四條路：整張透傳、vGPU、硬體切分的 MIG、軟體攔截。隔離越強，通常越不靈活。

### 重點

1. **痛點**：GPU 通常整卡分配，粒度太粗。小任務占一整張卡，推理服務的利用率普遍偏低（`01_basic_theory.md:236-258`）。
2. **透傳對 vGPU**：透傳獨占整卡，效能接近原生；vGPU 共享實體 GPU，有一定損失但支援多租戶。在 MLPerf Inference v3.0 測試中，透傳約為裸機的 97%～99%（`02_virtualization.md:317-335`）。
3. **硬體切分**：MIG 是硬體級完全隔離，開銷低於 5%。A100 換 MIG 配置要重置 GPU，H100 起支援動態重配置（`02_virtualization.md:753-765`）。
4. **用戶態攔截**：在應用和驅動之間插一層 CUDA API 攔截，用 LD_PRELOAD 載入，不必改核心、部署簡單，HAMi 是代表（`02_virtualization.md:3334-3342`）。
5. **技術堆疊**：應用層有 CUDA 流與 MPS；虛擬化層有用戶態、內核態、硬體級；最底下是實體 GPU（`03_resource_management.md:2484-2496`）。

### 關鍵數字

| 項目                     | 數值               | 口徑                      | 出處                                   |
| ------------------------ | ------------------ | ------------------------- | -------------------------------------- |
| 效能：透傳／vGPU         | 95%～99%／80%～95% | 相對原生，原文概略範圍    | `02_virtualization.md:320`             |
| MIG 開銷                 | 低於 5%            | 原文概略值                | `02_virtualization.md:755`             |
| 開銷：用戶態／內核態     | 5%～15%／2%～8%    | 原文概略值                | `03_resource_management.md:1039`       |

> **BD 說法**
>
> 30 秒：「一張卡要給多個團隊用，先問隔離要多強。要像兩台機器一樣互不影響，用 MIG；要切得很細、成本最低，用軟體切分；要整張卡的效能，就不要切。」
>
> 客戶說「虛擬化一定會很慢吧？」你回：「看方案。透傳接近原生，MIG 開銷低於 5%，軟體攔截約 5% 到 15%，差異主要在隔離強度。」

> **面試要點**
>
> 問：*Compare MIG, MPS, time-slicing and API interception for a multi-tenant inference platform.*
>
> 答題要素：比隔離強度、切分粒度、故障影響、硬體需求，再依客戶的 SLA 要求選一個。常見誤區：說「MIG 永遠最好」，忽略它的固定規格。

<div class="pb"></div>

## W04D05｜切分選型與 TAM 案例結構

> **一句話**
>
> 選切分方案看三件事：隔離要多強、粒度要多細、硬體是什麼。TAM 處理案例的骨架是「現象 → 假設 → 診斷 → 溝通」。

### 重點

1. **選型對照**：MIG 完全隔離、沒有額外開銷、規格固定、需要 A100 或 H100 等；用戶態切分是 API 級隔離、開銷 5%～15%、配置靈活、通用 GPU 都行；內核態開銷 2%～8%、部署較複雜（`03_resource_management.md:1036-1044`）。
2. **依場景選**：高安全要求選 MIG；成本敏感選用戶態；高效能要求選 MIG 或內核態；需要彈性的多租戶平台選內核態（`03_resource_management.md:1048-1070`）。
3. **CUDA 流對 MPS**：CUDA 流是單一進程內的並發；MPS 是多個進程共享一張卡，需要 Volta 以上（`03_resource_management.md:2471-2478`）。
4. **訓練不共享**：訓練對顯存和頻寬要求高，共享模式的效能損失無法接受（`04_gpu_sharing_scheduling.md:97`）。
5. **TAM 案例骨架**：現象 → 假設 → 診斷步驟（命令與指標）→ 溝通話術 → 事後報告範本。這是本課程作業 4 的規格（`01_syllabus.md:127`）。

### 關鍵數字

| 項目                 | 數值                       | 口徑              | 出處                                  |
| -------------------- | -------------------------- | ----------------- | ------------------------------------- |
| MIG 硬體需求         | A100／H100 等              | 原文列舉          | `03_resource_management.md:1041`      |
| 故障隔離             | MIG 完全、用戶態部分、內核態較好 | 原文定性比較 | `03_resource_management.md:1043`      |
| 成本                 | MIG 高、用戶態低、內核態中 | 原文定性比較      | `03_resource_management.md:1044`      |

> **BD 說法**
>
> 30 秒：「我們不會只推一種切分方案。金融、醫療這類要求嚴格隔離的客戶用 MIG；開發測試環境用軟體切分，成本最低；訓練叢集不切，讓每個作業獨占整卡。」
>
> 客戶說「工程師說不是 bug，可是我們的服務就是變慢了」，你回：「我先把現象、時間點和指標整理成一頁，讓雙方用同一份資料對焦，今天內給您下一步。」

> **面試要點**
>
> 問：*Engineering says it's not a bug; the customer says it is. What do you do?*
>
> 答題要素：先整理可重現的現象與數據、分開「是不是 bug」與「客戶受到什麼影響」、給暫行方案與時程、指定單一窗口。常見誤區：選邊站。

<div class="pb"></div>

## W05D01｜InfiniBand：不丟包、繞過 CPU、集中算路由

> **一句話**
>
> InfiniBand 是為叢集設計的專用網路：硬體信用流控讓它不丟包，RDMA 讓資料繞過 CPU，子網管理器統一計算路由。

### 重點

1. **頻寬代際**：x4 鏈路的有效頻寬，HDR 200 Gbps、NDR 400 Gbps、XDR 約 776 Gbps（`01_ib_network_theory.md:179-188`）。
2. **延遲**：端到端典型 1.6～3 µs；IB 交換機每埠約 100 ns，乙太網交換機約 230 ns（`01_ib_network_theory.md:150,306`）。
3. **不丟包**：每個虛擬通道有獨立的信用計數，發送方拿到接收方的信用才發送，所以緩衝區不會溢出（`01_ib_network_theory.md:379-381,485`）。
4. **集中管理**：子網管理器統一分配位址、計算全域最佳路由，故障時秒級重算；乙太網是分散式，收斂要分鐘級（`01_ib_network_theory.md:600-607`）。
5. **拓撲**：Fat Tree 適合 100 到 1 萬個節點的 HPC 與 AI 訓練；更大規模的超級電腦用 Torus（`01_ib_network_theory.md:561-562`）。

### 關鍵數字

| 項目              | 數值                    | 口徑                        | 出處                               |
| ----------------- | ----------------------- | --------------------------- | ---------------------------------- |
| NDR x4            | 400 Gbps，即 50 GB/s    | 單向有效頻寬，GB/s 由 ÷8 換算 | `01_ib_network_theory.md:187`    |
| 位元錯誤率        | 低於 10⁻¹⁵              | IBTA 規範                   | `01_ib_network_theory.md:151`      |
| 頻寬利用率        | 95% 以上                | 原文概略值                  | `01_ib_network_theory.md:293`      |

> **BD 說法**
>
> 30 秒：「InfiniBand 的價值不只是快：它在硬體層保證不丟包、讓 GPU 之間直接搬資料不經過 CPU，還有一個管理器統一算路由。訓練叢集越大，這三點越重要。」
>
> 客戶說「IB 為什麼比乙太網貴這麼多？」你回：「IB 是專為叢集設計的整套系統，延遲、丟包和管理都在硬體層處理好。規模大時，訓練效率的差距通常比設備價差更值錢。」

> **面試要點**
>
> 問：*Why do large training clusters often choose InfiniBand?*
>
> 答題要素：信用流控不丟包、原生 RDMA、集中式子網管理、低延遲與高頻寬利用率；再承認成本與人才門檻。常見誤區：只說「IB 比較快」。

<div class="pb"></div>

## W05D02｜NCCL：AllReduce 演算法與效能模型

> **一句話**
>
> 分散式訓練每一步都要做 AllReduce。NCCL 依資料量自動選 Tree 或 Ring：小資料看延遲，大資料看頻寬。

### 重點

1. **自動選演算法**：A100 8 卡的實測經驗值，小於 32 KB 用 Tree；32 KB 到 2 MB 用 Double Binary Tree；大於 2 MB 用 Ring，busbw 225 GB/s。這是經驗值，不是官方數字（`01_nccl_theory.md:11-20`）。
2. **Ring**：分 Reduce-Scatter 與 AllGather 兩階段，各走 N−1 輪。每張卡傳送 2(N−1)/N 倍資料量，8 卡約 1.75 倍；延遲隨 N 線性增加（`01_nccl_theory.md:24-29`）。
3. **Tree**：O(log₂N) 步，8 卡 3 步，Ring 要 14 步。在交換器內做加總的 SHARP 與 NVLS，需要第 3 代 NVSwitch，也就是 Hopper 世代起（`01_nccl_theory.md:33-37`）。
4. **效能模型**：通訊時間 = 啟動延遲 α + 每位元組時間 β × 訊息大小。A100 上 Tree 與 Ring 的實測拐點約在 2 MB（`01_nccl_theory.md:125-139`）。
5. **拓撲優先序**：節點內 NVLink > PCIe P2P > 經 CPU > 跨 socket；跨節點優先 IB，其次 RoCE，最後 TCP（`01_nccl_theory.md:98-113`）。

### 關鍵數字

| 項目                         | 數值                         | 口徑                    | 出處                         |
| ---------------------------- | ---------------------------- | ----------------------- | ---------------------------- |
| A100 7 卡 busbw：1 MB／1 GB   | 16.8 GB/s／225 GB/s          | 實測，Ring 飽和約 94%   | `01_nccl_theory.md:147,151`  |
| 缺 NVLink 的卡               | 225 → 約 28 GB/s             | 實測，退回經 CPU 中轉   | `01_nccl_theory.md:117`      |
| 8 卡步數：Tree 對 Ring       | 3 步對 14 步                 | 理論                    | `01_nccl_theory.md:35`       |

> **BD 說法**
>
> 30 秒：「多卡訓練每一步都要把所有卡的梯度加總。資料小時，瓶頸是啟動延遲；資料大時，瓶頸是頻寬。所以卡越多，越需要 NVLink 和 IB 這種又快又穩的網路。」
>
> 客戶說「為什麼 8 卡沒有比 4 卡快兩倍？」你回：「多出來的卡也帶來更多通訊。我們先量 AllReduce 的頻寬曲線，看瓶頸在延遲還是頻寬。」

> **面試要點**
>
> 問：*Explain ring versus tree AllReduce, and when NCCL picks each.*
>
> 答題要素：兩階段 Ring、對數步數的 Tree、α 與 β 的取捨、拐點約 2 MB；提到 SHARP 需要新一代 NVSwitch。常見誤區：說「Tree 永遠比較快」。

<div class="pb"></div>

## W05D03｜NCCL 基準測試：讀懂頻寬曲線

> **一句話**
>
> nccl-tests 的頻寬曲線就是叢集的體檢報告。大訊息要接近 NVLink 上限；遠低於期望，就是拓撲或鏈路出了問題。

### 重點

1. **工具**：`all_reduce_perf`、`all_gather_perf`、`reduce_scatter_perf`、`broadcast_perf`，分別對應資料並行的梯度同步與 ZeRO 的參數收集等場景（`04_nccl_benchmark.md:13-18`）。
2. **期望值**：A100 NVLink 單向 P2P 實測 239 GB/s，大訊息走 Ring 時 busbw 上限約 239 GB/s（`04_nccl_benchmark.md:64-68`）。
3. **H100 實測**：8 卡 NVLink，512 MB 時 busbw 約 316 GB/s，是理論 450 的 70%；停用 P2P 改走 PCIe 約 24 GB/s，差 13 倍（`06_nccl_path_benchmark.md:144-147,163`）。
4. **NVSwitch 抹平 NUMA**：跨 NUMA 和同 NUMA 的 NVLink 頻寬完全相同，TP 分組不必考慮 NUMA（`06_nccl_path_benchmark.md:161`）。
5. **異常對照**：任何大小都低於 10 GB/s，代表走了 PCIe；某張卡拖慢全組，代表那張卡的 NVLink 故障；小資料頻寬低是正常的，延遲主導（`04_nccl_benchmark.md:123-129`）。

### 關鍵數字

| 項目                        | 數值             | 口徑                              | 出處                                 |
| --------------------------- | ---------------- | --------------------------------- | ------------------------------------ |
| H100 NVLink 512 MB busbw    | 約 316 GB/s      | 實測，8×H100，2026-11-05          | `06_nccl_path_benchmark.md:7,146`    |
| 停用 P2P，走 PCIe           | 約 24 GB/s       | 實測，經 CPU 記憶體兩跳           | `06_nccl_path_benchmark.md:147`      |
| A100 NVLink 單向 P2P        | 239 GB/s         | 實測                              | `04_nccl_benchmark.md:64`            |

> **BD 說法**
>
> 30 秒：「交機時我們會附上 NCCL 頻寬曲線。8 張 H100 走 NVLink，大訊息應該在 300 GB/s 左右；如果只有二十幾，就是某個設定讓資料改走了 PCIe。」
>
> 客戶說「我們的 AllReduce 只有 20 多 GB/s」，你回：「這個數字很像 P2P 被停用、改走 PCIe。先檢查 NCCL_P2P_DISABLE 有沒有被誤設，再看 topo 輸出。」

> **面試要點**
>
> 問：*Your NCCL all-reduce shows 24 GB/s on an 8×H100 box. What do you check first?*
>
> 答題要素：P2P 環境變數、`nvidia-smi topo -m`、單卡 NVLink 狀態、是否有其他進程搶卡；並說出正常值約 316 GB/s。常見誤區：直接懷疑網路卡。

<div class="pb"></div>

## W05D04｜InfiniBand 對 RoCE 與乙太網

> **一句話**
>
> IB 和 RoCE 都能做 RDMA。IB 延遲低、管理集中、成本高；RoCE 能沿用既有乙太網，但要先調好無損設定。

### 重點

1. **延遲**：IB 端到端 1.6～3 µs；RoCE v2 典型 5～6 µs；一般乙太網 20～80 µs（`01_ib_network_theory.md:314`）。
2. **效率**：頻寬利用率 IB 高於 95%、RoCE 85%～90%、乙太網 60%～80%；CPU 開銷分別低於 5%、5%～10%、15%～30%（`01_ib_network_theory.md:315-316`）。
3. **流控**：IB 用硬體信用機制；RoCE v2 靠 PFC 加 ECN 做出無損網路（`01_ib_network_theory.md:318,331`）。
4. **RoCE 的取捨**：能沿用乙太網設施與管理工具，相容性好；但要配置無損、調優複雜，效能略低於 IB（`01_ib_network_theory.md:337-344`）。
5. **管理**：IB 是集中式子網管理器、看得到全域拓撲；乙太網是分散式、只有局部視圖（`01_ib_network_theory.md:600-607`）。

### 關鍵數字

| 項目                    | 數值                        | 口徑          | 出處                               |
| ----------------------- | --------------------------- | ------------- | ---------------------------------- |
| 成本：IB／乙太網／RoCE  | 高／低／中                  | 原文定性比較  | `01_ib_network_theory.md:323`      |
| 部署複雜度              | 中等／簡單／複雜            | 原文定性比較  | `01_ib_network_theory.md:322`      |
| Spectrum-X、Ultra Ethernet、rail-optimized | 待補 | repo 無原文，讀外部書目 T3 與官方頁 | `01_syllabus.md:92` |

> **BD 說法**
>
> 30 秒：「選 IB 還是乙太網，先問三件事：叢集多大、團隊有沒有調無損網路的經驗、既有網路能不能沿用。規模大又追求效率，IB 最省心；想沿用乙太網，RoCE 可以，但要投入調校。」
>
> 客戶說「乙太網就夠了吧？」你回：「推理和中小規模訓練通常夠。大規模訓練時，延遲與頻寬利用率的差距會直接變成訓練時間，我們可以用您的規模估一下差多少。」

> **面試要點**
>
> 問：*How would you respond when a prospect says Ethernet is good enough for training?*
>
> 答題要素：先同意在某些規模成立；再用延遲、利用率、無損設定的門檻說明差距；提議依規模做估算或實測。常見誤區：貶低乙太網。

<div class="pb"></div>

## W05D05｜GPU 排程三個盲區：碎片化、拓撲、全到齊

> **一句話**
>
> K8s 預設排程器逐個 Pod 裝箱，不懂 GPU 拓撲，也不懂訓練要「全部到齊才開跑」。這三個盲區要靠專門的排程器補上。

### 重點

1. **碎片化**：4 張空閒 GPU 不等於能跑 4 卡訓練。剩下的卡可能跨了 NVLink 域或 NUMA 邊界（`01_gpu_scheduling_problem.md:11-15`）。
2. **拓撲**：張量並行（TP）組內的 GPU 必須在同一 NVSwitch 域、同一節點；資料並行（DP）跨節點走 IB 可以接受（`03_topology_aware_scheduling.md:92-94,122-126`）。
3. **實測**：同 NVSwitch 域跨 NUMA 是 316.3 GB/s，同 NUMA 是 315.8 GB/s，NUMA 不影響；走 PCIe 只有 23.8 GB/s，慢 13 倍（`03_topology_aware_scheduling.md:110-116`）。
4. **Gang Scheduling**：分散式訓練要所有 rank 同時在線。只排到一部分，已排的卡空轉、其他作業排不進、整個作業最後超時失敗（`01_gpu_scheduling_problem.md:78-84`、`02_gang_scheduling_for_training.md:28`）。
5. **方案**：純訓練叢集用 Volcano；訓練推理混合用 SchedulingGates 加輕量控制器；多租戶多佇列用 Volcano（`02_gang_scheduling_for_training.md:107-112`）。

### 關鍵數字

| 項目                     | 數值               | 口徑                      | 出處                                      |
| ------------------------ | ------------------ | ------------------------- | ----------------------------------------- |
| 同域跨 NUMA 對同 NUMA    | 316.3 對 315.8 GB/s | 實測，8×H100，512 MB       | `03_topology_aware_scheduling.md:112-113` |
| 走 PCIe fallback         | 23.8 GB/s          | 實測，慢 13 倍            | `03_topology_aware_scheduling.md:114`     |
| SchedulingGates          | K8s 1.26 以上      | 原文標註                  | `02_gang_scheduling_for_training.md:74`   |

> **BD 說法**
>
> 30 秒：「GPU 叢集不能只看空閒卡數。訓練作業要求卡在同一個 NVLink 域、而且全部同時到位，所以我們的平台會搭配懂拓撲、能整組排程的排程器，避免卡被占著卻在空轉。」
>
> 客戶說「明明還有 4 張空卡，為什麼 4 卡作業排不進去？」你回：「那 4 張可能分散在不同的 NVLink 域。對訓練來說，分散的 4 張卡和 4 張相連的卡效能差很多。」

> **面試要點**
>
> 問：*Why can't the default Kubernetes scheduler handle distributed training well?*
>
> 答題要素：逐 Pod 決策導致部分調度、不懂 NVLink 與 NUMA、碎片化；講出 Volcano、SchedulingGates、KAI 的定位。常見誤區：以為加 nodeSelector 就能解決。

<div class="pb"></div>

## W06D01｜Container Toolkit 與 Device Plugin：容器用 GPU 的兩根管子

> **一句話**
>
> Container Toolkit 把 GPU 裝置和驅動帶進容器，Device Plugin 讓 Kubernetes 知道每台機器有幾張卡、哪張壞了。

### 重點

1. **挑戰**：裝置檔要安全掛載、驅動版本要相容、多個容器之間要隔離（`01_nvidia_container_toolkit_analysis.md:19-37`）。
2. **分層**：Docker 或 containerd → nvidia-container-runtime（OCI shim）→ toolkit hook → libnvidia-container → GPU（`01_nvidia_container_toolkit_analysis.md:122-138`）。
3. **流程**：攔截建立請求 → 經 NVML 找到 GPU → 收集裝置檔與函式庫 → 修改 OCI 規格 → 交給 runc 執行（`01_nvidia_container_toolkit_analysis.md:226-233`）。
4. **Device Plugin**：一個 gRPC 服務，經 kubelet.sock 註冊，持續回報裝置健康並回應分配請求（`02_nvidia_k8s_device_plugin_analysis.md:315-320`）。
5. **資源命名**：格式是「廠商網域／資源類型」，例如 `nvidia.com/gpu`；MIG 實例可寫成 `nvidia.com/mig-1g.5gb`（`02_nvidia_k8s_device_plugin_analysis.md:406-420`）。

### 關鍵數字

| 項目                    | 數值                         | 口徑                    | 出處                                          |
| ----------------------- | ---------------------------- | ----------------------- | --------------------------------------------- |
| CDI 規範產生            | nvidia-ctk v1.12.0 起        | 官方 changelog，2026-11-05 核對 | `01_nvidia_container_toolkit_analysis.md:161` |
| 註冊路徑                | `/var/lib/kubelet/device-plugins/` | kubelet 規範      | `02_nvidia_k8s_device_plugin_analysis.md:316` |
| 故障裝置                | 經 NVML 偵測並隔離           | 設計原則                | `02_nvidia_k8s_device_plugin_analysis.md:565` |

> **BD 說法**
>
> 30 秒：「Kubernetes 本身不認得 GPU。要讓容器用上 GPU，需要兩個元件：一個把卡和驅動帶進容器，一個向叢集回報有幾張卡、哪張壞了。我們的方案會把這兩個預先裝好、驗證好。」
>
> 客戶說「我們已經有 K8s，GPU 可以直接用嗎？」你回：「還要裝 NVIDIA 的 Container Toolkit 和 Device Plugin，通常透過 GPU Operator 一起部署。」

> **面試要點**
>
> 問：*Walk me through what happens when a pod requests `nvidia.com/gpu: 1`.*
>
> 答題要素：Device Plugin 事先註冊並回報資源、排程器挑節點、kubelet 呼叫分配、Container Toolkit 修改 OCI 規格掛上裝置。常見誤區：以為 K8s 原生就支援 GPU。

<div class="pb"></div>

## W06D02｜Kueue、HAMi、KAI：誰排隊、誰切卡

> **一句話**
>
> Kueue 管「誰先跑、配額多少」，HAMi 管「一張卡切給誰、切多細」，KAI 是面向訓練的完整排程器。訓練和推理的答案不同。

### 重點

1. **Kueue**：ClusterQueue 定義叢集級配額、排隊策略、借用與搶占；LocalQueue 是各命名空間提交作業的入口（`03_kueue_hami_integration.md:116-134`）。
2. **HAMi 的資源**：`nvidia.com/gpu` 是 vGPU 數、`gpumem` 是顯存 MB、`gpumem-percentage` 是顯存比例、`gpucores` 是算力百分比（`hami-gpu-resources-guide.md:90-95`）。
3. **HAMi 三種模式**：HAMi-core 攔截 CUDA，顯存可切到 1 MB、用令牌桶限算力；MIG 硬體隔離但規格固定；MPS 故障隔離差，一個進程出事可能拖累全部（`hami-gpu-resources-guide.md:40-67`）。
4. **KAI 對 HAMi**：KAI 是全量排程器、軟隔離、作業級公平、原生拓撲感知；HAMi 是中介層、硬隔離、極細粒度、支援多家國產晶片（`KAI_vs_HAMi_Comparison.md:133-142`）。
5. **選型**：訓練叢集首選 KAI；推理與開發叢集首選 HAMi；混合叢集以 KAI 為主、HAMi 為輔（`KAI_vs_HAMi_Comparison.md:186-199`）。

### 關鍵數字

| 項目                    | 數值                     | 口徑                   | 出處                                     |
| ----------------------- | ------------------------ | ---------------------- | ---------------------------------------- |
| HAMi 顯存切分粒度       | 最小 1 MB                | 原文                   | `hami-gpu-resources-guide.md:55`         |
| HAMi 支援廠商           | 7 家                     | 含華為昇腾、寒武紀等   | `hami-gpu-resources-guide.md:16`         |
| Kueue 支援版本          | Kubernetes 1.29 以上     | 原文                   | `03_kueue_hami_integration.md:21`        |

> **BD 說法**
>
> 30 秒：「訓練叢集要的是整組排程和拓撲感知，所以用 KAI 或 Volcano；推理和開發叢集要的是把卡切細、互不干擾，所以用 HAMi。很多客戶兩種都有，我們會分層搭配。」
>
> 客戶說「我們想在一張 A100 上跑十幾個小推理服務」，你回：「可以用 HAMi 按顯存和算力切；如果要求嚴格隔離，就改用 MIG，最多 7 份。」

> **面試要點**
>
> 問：*Position KAI Scheduler against HAMi for a customer with both training and inference teams.*
>
> 答題要素：系統定位不同（排程器對中介層）、隔離強度、粒度、多廠商支援；給出分層搭配建議與資源名稱衝突的注意事項。常見誤區：把兩者當成二選一。

<div class="pb"></div>

## W06D03｜LWS 與 llm-d：Kubernetes 上的多機推理

> **一句話**
>
> 大模型推理一份服務要跨好幾台機器。LWS 讓 Leader 與 Worker 成組啟停，llm-d 再加上懂 KV Cache 的路由與分層快取。

### 重點

1. **LWS**：把一組 Pod 分成一個 Leader 和多個 Worker，生命週期以組為單位管理。Deployment 和 StatefulSet 缺少角色區分與拓撲感知（`04_lws_intro.md:7-27`）。
2. **對應 vLLM 的需求**：Leader 先啟動並寫入位址、參數由 Leader 廣播、Worker 可放在同一個 NUMA、異常時整組重啟（`04_lws_intro.md:78-84`）。
3. **llm-d 解四層問題**：路由不看快取、prefill 與 decode 資源錯配、KV 被驅逐就直接丟掉、多機組無法原子管理（`05_llm_d_intro.md:33-39`）。
4. **EPP 與 P/D 分離**：端點選擇器用「過濾 → 打分 → 挑選」，依即時負載與 KV 快取親和度選副本；P/D 分離把 prefill 和 decode 拆開，經 RDMA 傳 KV（`05_llm_d_intro.md:51-57,67`）。
5. **KV 分層**：HBM → CPU 記憶體 →（可選）共享檔案系統；offloader 可選原生實作、LMCache 或 Mooncake（`05_llm_d_intro.md:73-91`）。

### 關鍵數字

| 項目                       | 數值                | 口徑                      | 出處                         |
| -------------------------- | ------------------- | ------------------------- | ---------------------------- |
| llm-d 輸出吞吐／TTFT       | 最高 3 倍／最快 2 倍 | 廠商口徑，未在 repo 複測  | `05_llm_d_intro.md:127-128`  |
| 檔案系統 KV 卸載           | TTFT 最多快 16.8 倍 | 廠商口徑，官方博客 2026-02 | `05_llm_d_intro.md:131`     |
| P/D 分離                   | 需要 RDMA 網路      | 純乙太網收益打折          | `05_llm_d_intro.md:143`      |

> **BD 說法**
>
> 30 秒：「大模型推理已經不是一台機器的事。LWS 讓多台機器像一個服務一樣啟停，llm-d 會把請求送到已經有快取的那台，減少重算。官方宣稱吞吐最高 3 倍，但那是廠商口徑，我們建議用您的負載實測。」
>
> 客戶說「llm-d 說能快 3 倍，我們能拿到嗎？」你回：「那是廠商在特定條件下的數字。前綴重複度高的服務最有機會受益，我們先用您的流量跑一次比較。」

> **面試要點**
>
> 問：*What's the difference between prefix-cache-aware routing and P/D disaggregation?*
>
> 答題要素：前者決定「請求送到哪個副本」，後者決定「prefill 和 decode 在哪裡執行」，兩者獨立、可以疊加（`05_llm_d_intro.md:63`）。常見誤區：把兩者當成同一件事。

<div class="pb"></div>

## W06D04｜AI 儲存：訓練 I/O 與推理 KV Cache

> **一句話**
>
> AI 儲存有兩種壓力：訓練要讀海量小檔、寫大 checkpoint；推理要持續命中 KV Cache。不同系統押在不同的痛點上。

### 重點

1. **三種思路**：JuiceFS 把資料與元資料分離、相容 POSIX；DeepSeek 3FS 是訓練專用的平行檔案系統；ICMS 是推理用的 KV Cache 儲存層（`storage/README.md:7-11`）。
2. **3FS 架構**：叢集管理器、元資料服務、儲存服務、客戶端四個元件；元資料服務無狀態；儲存服務管理本地 SSD，用 CRAQ 鏈式複製（`01_deepseek_3fs_design_notes.md:9-17`）。
3. **3FS 客戶端**：FUSE 有記憶體複製開銷與多執行緒限制，所以另做一套參考 io_uring 的非同步零拷貝 API（`01_deepseek_3fs_design_notes.md:33-37,47-49`）。
4. **ICMS（2026-03 改名 CMX）**：在 G3 本地 SSD 與 G4 共享儲存之間，新增 G3.5 乙太網快閃層存放可重用的 KV Cache，由 BlueField-4 加速（`01_icms_architecture.md:5,11-12,27-31,47`）。
5. **口徑**：最高 5 倍 TPS、5 倍能效是 NVIDIA 官方的設計目標，沒有附測試配置；需要 Rubin 世代硬體，既有叢集不能靠軟體升級受益（`01_icms_architecture.md:131-132,146,150`）。

### 關鍵數字

| 項目               | 數值                        | 口徑                      | 出處                                |
| ------------------ | --------------------------- | ------------------------- | ----------------------------------- |
| KV 記憶體層級      | G1 HBM → G2 主機 → G3 本地 SSD → G4 共享 | 量級示意，非統一實測 | `01_icms_architecture.md:28-31,148` |
| ICMS 容量          | 每個 GPU pod 達 PB 級       | 量級表述，無精確上限      | `01_icms_architecture.md:133,147`   |
| ICMS TPS／能效     | 最高 5 倍／5 倍             | NVIDIA 官方口徑           | `01_icms_architecture.md:131-132`   |

> **BD 說法**
>
> 30 秒：「訓練和推理對儲存的要求不同。訓練要大量平行讀檔和快速存 checkpoint；推理要把對話的 KV Cache 存下來重用，避免重算。我們會分開規劃這兩條路，而不是一套儲存全部扛。」
>
> 客戶說「NVIDIA 說新儲存層能快 5 倍」，你回：「那是官方的設計目標，需要 Rubin 世代硬體。現有叢集可以先從 CPU 記憶體和本地 SSD 的 KV 卸載做起。」

> **面試要點**
>
> 問：*Where does a KV cache storage tier fit between HBM and shared storage, and why now?*
>
> 答題要素：G1 到 G4 的層級斷層、長上下文與 Agent 讓 KV 變成要重用的資料、G3.5 的定位；提醒官方數字未獨立複現。常見誤區：把 KV Cache 當成一般檔案快取。

<div class="pb"></div>

## W06D05｜企業 GPU 平台參考架構（模組二整合）

> **一句話**
>
> 把模組二拼起來：底層是裝置與監控，中間是排程與切分，上層是推理編排與儲存。每一層都有預設方案和替代方案。

```mermaid
flowchart LR
    A["推理編排<br/>LWS、llm-d"] --> B["排程與配額<br/>Kueue、Volcano<br/>KAI"]
    B --> C["GPU 切分<br/>MIG、HAMi<br/>MPS"]
    C --> D["裝置與監控<br/>Toolkit、Plugin<br/>DCGM"]
    D --> E["網路與儲存<br/>IB、NCCL<br/>3FS、KV 儲存"]
```

### 重點

1. **裝置與監控**：Container Toolkit 加 Device Plugin 讓 K8s 看得到 GPU；DCGM exporter 把指標送進 Prometheus 做長期趨勢（`04_cloud_native_ai_platform/k8s/README.md:7-11`、`05_dcgm_monitoring.md:180`）。
2. **排程與配額**：訓練要整組排程和拓撲感知，用 Volcano 或 KAI；配額與佇列用 Kueue（`02_gang_scheduling_for_training.md:107-112`、`03_kueue_hami_integration.md:116-123`）。
3. **切分**：多租戶推理要嚴格 SLA 用 MIG；輕量推理用 HAMi 或 MPS 加 time-slicing；訓練獨占整卡（`04_gpu_sharing_scheduling.md:92-97`）。
4. **推理編排**：多機推理用 LWS；需要快取感知路由與 P/D 分離時加 llm-d，但要接受較長的元件鏈與 RDMA 依賴（`04_lws_intro.md:7-12`、`05_llm_d_intro.md:139-145`）。
5. **網路與儲存**：TP 組留在同節點的 NVLink 域，DP 跨節點走 IB；訓練儲存與推理 KV 儲存分開規劃（`03_topology_aware_scheduling.md:92-94`、`storage/README.md:7-11`）。

### 每層的預設與替代

| 層           | 預設方案                         | 替代方案                       | 出處                                   |
| ------------ | -------------------------------- | ------------------------------ | -------------------------------------- |
| 排程         | 訓練用 KAI 或 Volcano            | 混合負載用 SchedulingGates     | `02_gang_scheduling_for_training.md:109-111` |
| 切分         | 推理開發用 HAMi                  | 嚴格隔離用 MIG                 | `KAI_vs_HAMi_Comparison.md:193`        |
| 網路         | 大規模訓練用 IB                  | 沿用乙太網用 RoCE v2           | `01_ib_network_theory.md:312-323`      |

> **BD 說法**
>
> 30 秒：「我們的平台方案分五層，從裝置、切分、排程、推理編排到網路儲存。每一層我們都有預設建議和替代選項，可以依您的訓練推理比例、隔離要求和既有網路來組合。」
>
> 客戶說「能不能給我一張架構圖？」你回：「可以，我會標出每一層用什麼元件、為什麼選它、有哪些替代方案，讓您的團隊直接拿去內部討論。」

> **面試要點**
>
> 問：*Sketch a GPU platform for a company with both training and inference teams.*
>
> 答題要素：分層畫出元件、訓練與推理在排程和切分上的不同選擇、監控與網路，最後講一個取捨。常見誤區：一套方案同時套在訓練和推理上。

<div class="pb"></div>

## 模組二自我檢測（15 題）

閉卷作答，每題寫一兩句，填上 1～5 的信心分數。做完翻到下一頁對答案。

| #   | 題目                                                                             | 我的答案 | 信心 |
| --- | -------------------------------------------------------------------------------- | -------- | ---- |
| 1   | GPU 利用率 100% 代表什麼？要看哪三個指標才知道算力用了幾成？                     |          |      |
| 2   | 健康檢查的三層各看什麼、各花多久？                                               |          |      |
| 3   | XID 79 代表什麼？官方建議怎麼處理？                                              |          |      |
| 4   | 透傳、vGPU、MIG、用戶態攔截，各自的效能開銷大約多少？                            |          |      |
| 5   | 高安全、成本敏感、訓練三種場景，各選哪種切分方式？                               |          |      |
| 6   | InfiniBand 怎麼做到不丟包？誰負責計算路由？                                      |          |      |
| 7   | NCCL 在 A100 上什麼時候用 Tree、什麼時候用 Ring？拐點約多少？                     |          |      |
| 8   | 8 張 H100 走 NVLink 的 AllReduce 正常約多少？走 PCIe 約多少？                     |          |      |
| 9   | IB、RoCE v2、一般乙太網的端到端延遲各約多少？                                     |          |      |
| 10  | K8s 預設排程器在 GPU 訓練上有哪三個盲區？                                        |          |      |
| 11  | Pod 申請 `nvidia.com/gpu: 1` 之後，Device Plugin 和 Container Toolkit 各做什麼？ |          |      |
| 12  | 訓練叢集和推理叢集，各首選 KAI 還是 HAMi？為什麼？                               |          |      |
| 13  | 前綴快取感知路由和 P/D 分離差在哪？                                              |          |      |
| 14  | ICMS 的 G3.5 層放在哪裡？它的 5 倍數字是什麼口徑？                               |          |      |
| 15  | TP 和 DP 對拓撲的要求有什麼不同？                                                |          |      |

<div class="pb"></div>

## 自我檢測參考答案

1. 只代表採樣期間有 kernel 在跑。要看功耗、DCGM 的 SM Active（Field 1002）和 MFU。（W04D01）
2. L1 小於 10 秒，看溫度、功耗、顯存；L2 小於 1 分鐘，看 NVLink、ECC、MIG、PCIe；L3 超過 5 分鐘，跑 DCGM 診斷、NCCL 與 P2P。（W04D02）
3. GPU 從匯流排掉線，多指向 PCIe 鏈路或硬體。官方建議整機重啟，復現時檢查插槽、供電與轉接卡，並跑 DCGM 診斷。（W04D03）
4. 透傳約 95%～99% 原生；vGPU 約 80%～95%；MIG 開銷低於 5%；用戶態攔截約 5%～15%。（W04D04）
5. 高安全選 MIG；成本敏感選用戶態切分；訓練不切，獨占整卡。（W04D05）
6. 每個虛擬通道有獨立的信用計數，拿到接收方信用才發送。子網管理器統一分配位址與計算路由。（W05D01）
7. 小於 32 KB 用 Tree，大於 2 MB 用 Ring，中間用 Double Binary Tree；拐點約 2 MB，皆為實測經驗值。（W05D02）
8. NVLink 512 MB 時 busbw 約 316 GB/s；停用 P2P 改走 PCIe 約 24 GB/s，差 13 倍。（W05D03）
9. IB 1.6～3 µs、RoCE v2 5～6 µs、一般乙太網 20～80 µs。（W05D04）
10. 碎片化、不懂拓撲、不會整組排程。（W05D05）
11. Device Plugin 事先註冊並回報 GPU 資源、回應 kubelet 的分配；Container Toolkit 在建立容器時修改 OCI 規格，掛上裝置檔與驅動函式庫。（W06D01）
12. 訓練首選 KAI，需要整組排程與拓撲感知；推理與開發首選 HAMi，需要細粒度切分與硬隔離。（W06D02）
13. 前者決定請求送到哪個副本，後者決定 prefill 與 decode 在哪裡執行，兩者獨立。（W06D03）
14. 放在 G3 本地 SSD 與 G4 共享儲存之間，是乙太網連接的快閃層。5 倍 TPS 與能效是 NVIDIA 官方設計目標，沒有獨立複現。（W06D04）
15. TP 組內 GPU 必須同節點、同 NVSwitch 域；DP 可以跨節點走 IB。（W06D05）

**計分**：答對 12 題以上，進入模組三。「高信心但答錯」的題回到對應頁重讀，三天後再測一次。

<div class="pb"></div>

## 出處索引與待查清單

本書所有數字都來自 AI-fundamentals repo，行號以 2026-11-10 的版本為準。上游文章為簡體中文。

| 檔名                                                                          | 完整路徑                                               |
| ----------------------------------------------------------------------------- | ------------------------------------------------------ |
| `02_gpu_utilization_myth.md`、`03_nvidia_smi_guide.md`、`05_dcgm_monitoring.md`、`06_gpu_health_check.md`、`07_gpu_process_management.md`、`08_gpu_driver_troubleshooting.md`、`09_gpu_busy_check.md` | `03_ai_cluster_ops/01_gpu_ops/` |
| `01_ib_network_theory.md`                                                     | `03_ai_cluster_ops/02_infiniband/`                     |
| `01_nccl_theory.md`、`04_nccl_benchmark.md`、`06_nccl_path_benchmark.md`      | `03_ai_cluster_ops/03_nccl/`                           |
| `01_gpu_scheduling_problem.md`、`02_gang_scheduling_for_training.md`、`03_topology_aware_scheduling.md`、`04_gpu_sharing_scheduling.md` | `03_ai_cluster_ops/04_gpu_scheduling/` |
| `01_basic_theory.md`、`02_virtualization.md`、`03_resource_management.md`     | `04_cloud_native_ai_platform/gpu_manager/`             |
| `hami-gpu-resources-guide.md`、`KAI_vs_HAMi_Comparison.md`                    | `04_cloud_native_ai_platform/gpu_manager/hami/`        |
| `README.md`、`01_nvidia_container_toolkit_analysis.md`、`02_nvidia_k8s_device_plugin_analysis.md`、`03_kueue_hami_integration.md`、`04_lws_intro.md`、`05_llm_d_intro.md` | `04_cloud_native_ai_platform/k8s/` |
| `storage/README.md`                                                           | `04_cloud_native_ai_platform/storage/`                 |
| `01_deepseek_3fs_design_notes.md`                                             | `04_cloud_native_ai_platform/storage/deepseek_3fs/`    |
| `01_icms_architecture.md`                                                     | `04_cloud_native_ai_platform/storage/inference_context_memory_storage/` |
| `01_syllabus.md`                                                              | `00_study_plan/`                                       |

**待查，請勿寫進對外文件**：

- NVIDIA Spectrum-X、Ultra Ethernet Consortium 1.0 與 rail-optimized 網路佈線，repo 沒有原文，請讀課綱外部書目 T3 與官方產品頁。
- NCCL 演算法切換的 32 KB 與 2 MB 門檻是 A100 8 卡的實測經驗值，換硬體與 NCCL 版本會變。
- llm-d 與 ICMS 的效能倍數都是廠商口徑，repo 沒有獨立複測。
- 虛擬化效能百分比多為原文的概略範圍，引用前請找原始測試報告。
