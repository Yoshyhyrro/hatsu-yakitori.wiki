# hatsu-yakitori

**HATSU-YAKITORI**（串之心）是一個高效能的 Chicken Scheme 框架，探索 **數值物理（Numerical Physics）** 與 **代數編碼理論（Algebraic Coding Theory）** 的交叉領域。

本專案透過在代數曲線上的 **Goppa 碼** 重新詮釋快速多極子法（FMM），為有界計算提供核心基礎。它將物理勢場對應到除子（divisors），並使用 **Golay[24,12]** 碼基於熵的控制流機制，提出一套新的自適應階層式計算方法。

> 注意：本檔為 README 的 zh-TW 草稿翻譯，包含命令與程式碼區塊保留原文。建議人工校對專有名詞後再推上 Wiki。

## 核心理念：Goppa — FMM 類比

本專案在數學上建立了經典 N 體演算法與代數幾何碼（Goppa / 曲線）之間的一致性：

| 物理概念（FMM） | 代數概念（Goppa / 曲線） |
| :--- | :--- |
| **格點 / 空間** | 代數曲線上的點（除子） |
| **勢場（Potential Field）** | 有理函數 / 微分形式 |
| **多極展開（Multipole Expansion）** | 點處的 Laurent 級數（主部） |
| **展開中心** | 局部參數 $t$ / 基底變換 |
| **奇異點** | 函數的極點 |
| **自適應階層** | 除子的次數 / 拓撲（genus）限制 |

## 特性

- 🧬 **代數 FMM**：使用局部參數在 Goppa 網格上重新導出多極展開。
- 🎛️ **Golay 控制的 Frontier**：以 Golay 碼字的 **Hamming 權重（τ）** 動態切換走訪策略（DFS vs. BFS），基於「計算熵」調度行為。
- 🧮 **KAK 分解**：用於處理交互矩陣的對數尺度分解。
- 📐 **有限幾何**：Morton 編碼與超立方體圖，用於 SSSP 驗證。
- 🎯 **ε 有界精度**：演算法在設計上包含明確的錯誤更正界限。

## 架構

```
hatsu-yakitori/
├── core/
│   ├── golay_frontier.scm       # Golay[24,12] adaptive frontier logic
│   ├── kak_decomposition.scm    # KAK decomposition strategy
│   └── machine_constants.scm    # Fundamental constants & GF(2) arithmetic
├── modules/
│   ├── fmm/
│   │   └── fmm_on_goppa_grid.scm # The Goppa-FMM implementation
│   ├── sssp/                    # Single-Source Shortest Path
│   └── boids/                   # Particle simulation
├── tools/
│   ├── fmm_classroom_rpc.scm    # Self-contained educational near/far RPC demo
│   └── run_fmm_classroom_rpc.scm # Runnable entry point for the classroom demo
├── tests/
│   └── fmm_tests.scm            # Smoke tests (near/far branch coverage)
└── dist-proof/lean4/            # Lean 4 formal proofs
    └── HatsuYakitori/
        ├── FMM.lean              # Proof model of FMM semantics
        └── HopfStructure.lean   # Hopf algebra structure on Golay weights
```

## 實作重點：Golay 控制的 Frontier

本框架的核心為 **Adaptive Frontier**。模擬策略由 Golay 碼的特性驅動，而非固定啟發式規則：

- **低權重（τ < 12）**：表示低熵/低噪聲 → 使用 **DFS（堆疊）** 模式，適合深度且精確的局部校正。
- **高權重（τ ≥ 12）**：表示高熵 → 使用 **BFS（佇列）** 模式，適合全域性的多極近似掃描。

### 程式片段（`modules/fmm/fmm_on_goppa_grid.scm`）

（下列程式碼保留原始 Scheme 片段，請參考 README 原文）

```scheme
;; Inside cartan-fmm-evaluate
(let loop ()
  ;; Pop next task based on the policy-determined strategy (Stack vs Queue)
  (let-values (((level-idx updated-frontier) (adaptive-frontier-pop frontier)))
    (when level-idx
      (set! frontier updated-frontier)
      
      (let ((cell-indices (vector-ref hierarchy level-idx)))
        (unless (null? cell-indices)
          (let* ((level-center (calculate-geometric-center grid cell-indices))
                 (dist (c-abs (c-sub target-pos level-center)))
                 (is-near-field (< dist 0.5))) ; Proximity threshold
            
            (cond
             ;; Near Field: Direct particle-particle interaction
             ;; Corresponds to residue calculation at poles
             (is-near-field
              (for-each 
               (lambda (src-idx)
                 (unless (= src-idx target-idx)
                   (let* ((src-pos (local-parameter grid src-idx))
                          (diff (c-sub target-pos src-pos))
                          (q (list-ref charges src-idx))
                          (contribution (c-div (cons q 0.0) diff)))
                     (set! total-potential (c-add total-potential contribution)))))
               cell-indices))
             
             ;; Far Field: Algebraic multipole expansion
             ;; P2M: Particle → Multipole (Laurent series coefficients)
             ;; M2L: Multipole → Local (basis translation via binomial transform)
             ;; L2P: Local → Potential (series evaluation)
             (else
              (let ((M (p2m-kernel grid cell-indices 
                                   (map (lambda (x) (list-ref charges x)) cell-indices)
                                   level-center order)))
                (let ((L (m2l-translation M level-center target-pos order)))
                  (set! total-potential (c-add total-potential (vector-ref L 0))))))))))
      
      (loop))))
```

### 要點速記

1. **Frontier 管理走訪次序**：Stack（LIFO）對應 DFS，Queue（FIFO）對應 BFS。
2. **幾何驅動的 cutoff**：`is-near-field` 判斷近場或遠場計算。
3. **代數解釋**：近場＝離散和（曲線上的留數）；遠場＝Laurent 展開（局部參數基底）。
4. **自動適應**：Golay 權重 τ 控制探索/利用的平衡。

## 安裝

### 先決條件

- [CHICKEN Scheme 5.x](https://www.call-cc.org/)
- Eggs: `srfi-1`, `srfi-69`, `srfi-95`, `srfi-4`, `srfi-133`
- 選用： [GHC + cabal-install](https://www.haskell.org/cabal/)（若使用 Shake build pipeline）

- 選用（HDF5 支援）：`h5dump`（Debian/Ubuntu 的 `hdf5-tools` 套件；開發標頭為 `libhdf5-dev`）。Shake 的 HDF5 規則（`hdf5-scan`）以及 `--hdf5 FILE` 選項在 proof/SBV 流程中會使用 `h5dump`。於 Debian/Ubuntu 安裝：

```bash
sudo apt install libhdf5-dev hdf5-tools
```

發行版 CI 也會在 Ubuntu runner 上安裝這些套件以支援 HDF5（參見 [.github/workflows/fmm-deb-release.yml](.github/workflows/fmm-deb-release.yml#L82-L88)）。

### 從原始碼建置

檢查是否能在原始碼目錄下建置且不安裝：

```bash
chicken-install -n
```

安裝到本機 CHICKEN repository：

```bash
chicken-install
```

### Windows 註記

在 Windows 平台，產生的安裝/建置腳本會透過 `cmd.exe` 執行，因此 `PATH` 中需有 `gcc.exe` 與 `cp.exe`。下述環境為本專案已知可用的配置範例：

```powershell
$env:Path = 'C:\msys64\ucrt64\bin;C:\msys64\usr\bin;C:\tools\chicken\bin;' + $env:Path
$env:CHICKEN_INSTALL_REPOSITORY = "$env:LOCALAPPDATA\chicken-user-repo\11"
$env:CHICKEN_REPOSITORY_PATH = "$env:LOCALAPPDATA\chicken-user-repo\11;C:\tools\chicken\lib\chicken\11"

chicken-install srfi-1 srfi-69 srfi-95 srfi-4 srfi-133 records
chicken-install -n
```

## 快速 FMM CLI

在 Linux 上，獨立的 FMM CLI 會以 `fmm-v*` 的 release 線發佈。可直接安裝 `.deb` 或添加 GitHub Pages 提供的 APT repository。

### APT 套件庫

```bash
curl -fsSL https://yoshyhyrro.github.io/hatsu-yakitori/public.asc \
  | gpg --dearmor \
  | sudo tee /usr/share/keyrings/hatsu-yakitori-archive-keyring.gpg >/dev/null

echo "deb [arch=amd64 signed-by=/usr/share/keyrings/hatsu-yakitori-archive-keyring.gpg] https://yoshyhyrro.github.io/hatsu-yakitori stable main" \
  | sudo tee /etc/apt/sources.list.d/hatsu-yakitori.list >/dev/null

sudo apt update
sudo apt install hatsu-fmm
```

發行簽名金鑰置於 `gh-pages/public.asc`，並在 `https://yoshyhyrro.github.io/hatsu-yakitori/public.asc` 可取得。

### 直接安裝 `.deb`

```bash
curl -LO https://github.com/Yoshyhyrro/hatsu-yakitori/releases/latest/download/hatsu-fmm_0.0.1_amd64.deb
sudo apt install ./hatsu-fmm_0.0.1_amd64.deb

hatsu-fmm --check-env
hatsu-fmm --check
hatsu-fmm --list-caps
```

### 常用執行範例

```bash
hatsu-fmm --help
hatsu-fmm --dry-run --grid-size 1000000 -p 12
hatsu-fmm --input examples/fmm/sample_problem.scm --benchmark --iterations 5
hatsu-fmm --benchmark --grid-size 4096 --iterations 5
```

## Shake / Proof 目標

部分驗證與資料任務以 Shake phony targets 暴露（透過 `cabal run shake -- <target>` 或 `stack exec shake -- <target>` 執行）。重要範例：

- `hdf5-scan`：掃描倉內的 HDF5 檔案（如 `examples/fmm/*.h5`），產生 `build/hdf5/<name>.json`，內容為 `h5dump -H` 的 header 輸出。
- `sbv-so-fmm`：為 FMM 證明產生 SBV 規格並執行 SMT-backed 檢查。該目標需要 SMT solver（如 `z3`、`cvc5`）在 `PATH` 中可用。

要將 HDF5 資料前導進 SBV 程式，請在目標名稱前提供 `--hdf5 <file>`。範例：

```bash
stack exec shake -- --hdf5 examples/fmm/plasma_landau_mock.h5 sbv-so-fmm
```

## 主要選項

（選項表請參考英文版；此處保留主要參數與說明）

```
-p, --precision INT
--order INT
-t, --threads INT
--theta FLOAT
--input PATH
--grid-size INT
--target-index INT
--hdf5 FILE
--frontier-bits INT
--iterations INT
```

`--input` 檔案必須包含單一頂層 Scheme 表單 `(grid ...)`，可選 `(charges ...)`, `(sources ...)`, `(hierarchy ...)`。範例檔： [examples/fmm/sample_problem.scm](examples/fmm/sample_problem.scm)。

## REPL 使用

（REPL 範例保留原文程式碼，詳見英文 README）

## Shake / Cabal 工作流程

若使用 Haskell 建置流程（而非 egg 直接執行）：

```bash
cabal build
cabal run shake -- fmm
cabal run shake -- --module=fmm test
cabal run shake -- clean
```

額外 Shake HDF5 範例：

```bash
# Generate JSON header dumps from HDF5 files under the repository (e.g. examples/fmm)
cabal run shake -- hdf5-scan

# Run SBV proof with a given HDF5 file
cabal run shake -- --hdf5 examples/fmm/plasma_landau_mock.h5 sbv-so-fmm
# or with stack
stack exec shake -- --hdf5 examples/fmm/plasma_landau_mock.h5 sbv-so-fmm
```

## Classroom Demo: One Request, One Response

簡易互動示範請見 `tools/run_fmm_classroom_rpc.scm`：

```scheme
;; Run the interactive demo:
csi -s tools/run_fmm_classroom_rpc.scm
```

---

_備註：此為 README.md 的初版 zh-TW 草稿。請在推上 Wiki 前逐段校對專有名詞與技術術語（Goppa、Golay、SBV、HDF5 等）。我可以在你確認後把草稿提交至 Wiki。_
