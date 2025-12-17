= Hatsu Yakitori

**Hatsu Yakitori** 是一個實驗性的 Scheme 函式庫，探索 *幾何分解*、*編碼理論* 和 *控制流* 的交集。

它實現了一個自適應演算法邊界，根據 *高雷碼* 資訊比特的熵在 *DFS (棧)* 和 *BFS (佇列)* 策略之間切換。這個邏輯被應用到 KAK (Cartan) 圖分解和高帕網格上的快速多極子方法 (FMM)。

== 核心概念

該函式庫建立在三個理論支柱之上：

=== 1. 自適應高雷邊界

傳統的圖遍歷演算法通常會選擇特定的資料結構（棧或佇列）。本函式庫引入了 +K-frontier-adaptive+，它根據資訊論動態選擇其模式：

* *低熵（低漢明重量）：* 邊界作為 +Stack+（深度優先搜尋）工作。
* *高熵（高漢明重量）：* 邊界作為 +Queue+（廣度優先搜尋）工作。

這允許演算法根據輸入向量 (+info-bits+) 來 "放鬆" 或 "收緊" 搜尋策略。

=== 2. KAK (Cartan) 分解

位於 +core/kak_decomposition.scm+。

實現了使用 *Cartan 對數空間係數* 的逐級圖分解演算法。

* *輸入：* 相鄰圖、源節點和邊界 +B+。
* *邏輯：* 它使用自適應邊界來傳播距離。邊權重在分解的每一步被 Cartan 係數 (+a_k+) 縮放。
* *輸出：* 受分解級別幾何 "曲率" 影響的最短距離雜湊表。

=== 3. 高帕網格上的 FMM

位於 +module/fmm/fmm_on_goppa_grid.scm+。

在稱為 *高帕網格*（分佈在單位圓/複平面上的點）的幾何配置上實現 *快速多極子方法*。

* *P2M / M2L：* 使用複數運算實現 "粒子到多極子" 和 "多極子到局部" 轉譯。
* *控制：* 單元格求值的順序（近場 vs. 遠場）由高雷邊界驅動。

== 模組

=== Core

* +kak_decomposition.scm+：KAK-apply 和邊界管理的主要邏輯。
* +golay_frontier.scm+：（依賴）從 info-bits 計算熵/tau 的邏輯。

=== Extensions

* +fmm_on_goppa_grid.scm+：將核心邏輯應用於物理/數學模擬。

== 使用範例

=== 執行 KAK 分解

  (import kak_decomposition)

  ;; 定義一個簡單圖
  (define my-graph (alist->hash-table '((A . ((B . 1.0) (C . 2.0)))
                                        (B . ((D . 1.0)))
                                        (C . ((D . 5.0)))
                                        (D . ()))))

  ;; 使用高雷控制執行分解
  ;; 0 bits = 低熵 = 棧模式
  (define-values (dists tau adaptive-front)
    (KAK-apply-golay my-graph '(A) 10.0 5 0))

=== 執行 FMM 模擬

  (import module.fmm.fmm-goppa)

  ;; 執行演示，顯示低熵 (DFS) 和高熵 (BFS) 執行順序之間的差異
  (demo-cartan-golay)

== 依賴

本專案以 *Chicken Scheme* 編寫。

* +srfi-1+（列表）
* +srfi-69+（雜湊表）
* +srfi-133+（向量）
* +chicken base/format/sort+