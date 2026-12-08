# 第 5 週可測知識點（K 點）清單

> 格式同[第 1 週](../week01/k_points.md)：`編號 | 難度 | 可檢驗的陳述 | 來源 file:line | 適合受眾`。難度：1 事實、2 機制、3 應用、4 遷移。由 `course-handout-builder` 產生講義時同步寫入；來源行號以 2026-12-08 的 repo 狀態為準。

## D1（12/14）InfiniBand 與 RDMA：速率代際、四層、QP、信用流控、子網管理

```text
W05D01-K1 | 1 | IB 標準鏈路 x4；有效頻寬 HDR 200、NDR 400、XDR 約 775.76 Gbps；NDR 每通道 106.25 Gbps、x4 原始 425 Gbps，官方 400 已扣 64b/66b 與 RS-FEC | 03_ai_cluster_ops/02_infiniband/01_ib_network_theory.md:179-205 | 工程師、CxO
W05D01-K2 | 2 | RDMA 三特性：零複製、核心旁路、硬體卸載；Send／Receive 為雙邊（接收方需預備緩衝區），RDMA Read／Write 為單邊（直接讀寫遠端記憶體），另有 Atomic | 01_ib_network_theory.md:278-288 | 工程師
W05D01-K3 | 2 | IB 四層：物理層（編碼、FEC）、鏈路層（信用流控、最多 16 VL）、網路層（LID 轉發、P_Key）、傳輸層（QP、RDMA 操作、同 QP 保序） | 01_ib_network_theory.md:238-260 | 工程師
W05D01-K4 | 1 | QP（Queue Pair）是 IB 通訊基本單元，包含送出佇列與接收佇列；HCA 是 IB 網卡的正式名稱 | 01_ib_network_theory.md:15-17 | 工程師、業務
W05D01-K5 | 3 | 信用流控：每條 VL 獨立記帳，送方取得信用才送，故 IB 無損；16 條 VL 中 VL15 專供子網管理；RoCE v2 要靠 PFC + ECN 才無損 | 01_ib_network_theory.md:331,352-355,379-382 | 工程師、TAM
W05D01-K6 | 2 | 子網管理器（SM）集中分配 16 bit LID、下發路由表、管理 P_Key 與 SL→VL；乙太網是分散式自學習；SM 建議主備，切換約 10～30 秒（文章口徑） | 01_ib_network_theory.md:566-649 | TAM、工程師
W05D01-K7 | 2 | 文章口徑（二手資料）：端到端延遲 IB 1.6～3 µs、RoCE v2 5～6 µs、乙太網 20～80 µs；CPU 開銷 IB 小於 5%、乙太網 15～30%；以實測為準 | 01_ib_network_theory.md:298-323 | CxO、PMM
W05D01-K8 | 3 | Fat Tree 過度訂閱比：1:1 無阻塞，適合訓練；2:1 常見、價效比高（36 埠 Leaf 用 24 下行、12 上行）；3:1 經濟型 | 01_ib_network_theory.md:522-541 | TAM、CxO
```
