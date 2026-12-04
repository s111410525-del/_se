# lean-minilib 證明了什麼？為什麼這樣就算「證明完畢」？

> **一句話結論：** `lean-minilib` 把一批數學骨幹定理寫成 Lean 4 的形式證明。
> 「證明完畢」不是作者的口頭保證，而是 **Lean kernel 逐項接納證明項、公理稽核確認沒有 `sorry` 與白名單外公理、CI 每次重新建置都通過**。
> 換句話說，這是**機器檢查過的證明**，不是「看起來很合理」的推導。

---

## 1. 這個資料夾是什麼

`lean-minilib` 是一個以 Lean 4 撰寫的精簡數學函式庫（自稱「small mathlib」）：

- **不依賴 Mathlib**，只使用 Lean core 與標準庫。
- 以 `Minilib.lean` 為根，匯入約 **200 個模組**；撰寫本報告時原始碼約 **27,800 行**，包含 **2,200 多個 `theorem`／`lemma`** 與數百個定義、結構、類別、實例。
- 使用 `leanprover/lean4:v4.36.0`（見 `lean-toolchain`），版本為 **v1.165.0**（見 `lakefile.toml`）。
- `Examples/` 是各領域的範例，同時是**迴歸測試**：只要編譯通過，範例中用到的定理就都成立。
- `scripts/AxiomAudit.lean` 是 CI 的公理稽核程式；`scripts/gen_theorems.py` 自動產生定理總覽；`scripts/budget.sh` 檢查檔案與證明的長度。

它的定位不是「取代 Mathlib」，而是用一支小到可以讀完的程式庫，展示：

> 從邏輯、集合、數論、代數、線性代數、分析、測度、機率、拓撲、泛函、複分析到幾何，
> 這些領域的**骨幹定理**都可以被形式化，而且可以做到**公理透明、沒有 `sorry`、可重現驗證**。

---

## 2. 它證明了什麼？

以下只列代表性結果；完整清單見 `doc/theorems.md`（由原始碼自動產生）與 `README.md` 的模組表。

| 領域 | 代表性定理（節選） |
|---|---|
| 邏輯、集合、函數 | 排中律 `em`、德摩根律、`Set` 的併交補差、Cantor 定理（沒有 `α → Set α` 的滿射）、Schröder–Bernstein、Knaster–Tarski 不動點、鴿籠原理 |
| 初等數論 | 算術基本定理、Bézout 恆等式、中國剩餘定理、費馬小定理、Euler 定理、Wilson 定理及其逆、Fermat 二平方和、質數有無限多個、Euclid 引理、`√p` 無理 |
| 組合與代數 | 二項式定理（任意交換環）、Vandermonde 恆等式、Catalan 數是整數、Lagrange 定理、群／環同態單射 ⇔ 核平凡、域只有平凡理想 |
| 線性代數 | 一般 `n×n` 的 `det(AB) = det A · det B`、`det Aᵀ = det A`、伴隨矩陣、Cramer 法則、Cayley–Hamilton（任意交換環）、特徵多項式、每個複方陣都有特徵值 |
| 實分析 | ε-δ 極限與導數、中間值定理、極值定理、Rolle、均值定理、L'Hôpital、Taylor 定理、Riemann 積分、微積分基本定理、級數判別法、一致收斂、`exp`／`log`／`sin`／`cos` 的性質、Stirling 公式、Wallis 乘積、Basel 問題 `Σ 1/n² = π²/6` |
| 測度與積分 | σ-代數、有限測度、Carathéodory 定理、`[0,1]` 上的 Lebesgue 測度、單調收斂定理、控制收斂定理、Lebesgue 與 Riemann 積分一致、Borel–Cantelli |
| 機率 | Bernoulli 過程、二項分布的期望值與變異數、隨機漫步與離散 Itô 公式、鞅性質、弱大數法則、強大數法則、局部極限定理、中央極限定理（de Moivre–Laplace） |
| 拓撲與泛函 | 度量拓撲、連續 ⇔ 開集原像為開、Heine–Borel、緊緻性與連續像、連通、乘積與商拓撲、Banach 空間、壓縮映射定理、Baire 範疇定理、一致有界原理、開映射定理、Hilbert 空間的正交投影、Riesz 表示定理、Parseval 恆等式 |
| 複分析 | 複可微與 Cauchy–Riemann 方程、Goursat 定理、Cauchy 積分公式、Liouville 定理、代數基本定理、最大模原理 |
| 幾何與其他 | 畢氏定理、餘弦定理、Thales 定理、外心存在、矩形上的 Green 定理、平面曲線的曲率、Poincaré 上半平面的雙曲不變量 |

這些不是「用自然語言寫下的證明」，而是 Lean 會逐行檢查的**證明項（proof term）**。

---

## 3. 為什麼那樣就算「證明完畢」？

### 3.1 定理就是型別，證明就是項

在 Lean 中（Curry–Howard 對應）：

```text
定理敘述  ≙  型別（type）
證明      ≙  該型別的項（term）
```

寫下一個定理，等於要求 Lean 造出一個符合該型別的項。**只要 kernel 型別檢查通過，就代表這個推論在形式系統中是有效的**。
如果證明有洞，Lean 會要求你補；若用 `sorry` 跳過，該定理就會依賴 `sorryAx`，而這是稽核明確禁止的。

所以「證明完畢」的第一層意思是：

> **每個列出的定理，都有一個 Lean kernel 接受的完整證明項，沒有 `sorry`、沒有 `admit`、沒有隱藏假設。**

### 3.2 公理稽核是「全量」而不是「抽樣」

`scripts/AxiomAudit.lean` 不是人工檢查，而是直接走訪 Lean 環境中的常數：

1. 枚舉 `Minilib` 命名空間下的**每一個**常數（定理、定義、實例、結構、公理）。
2. 對每個常數呼叫 `collectAxioms`，取得它實際依賴的公理集合。
3. 只允許以下公理：

```text
propext
Quot.sound
Classical.choice
Minilib.em
Minilib.Real
Minilib.instLinearOrderedFieldReal
Minilib.completeness
```

4. 只要出現 `sorryAx` 或任何不在白名單中的公理，稽核就報錯，CI 失敗。

CI 中的實際指令是：

```bash
lake env lean scripts/AxiomAudit.lean
```

通過時會看到類似：

```text
公理稽核：檢查 ... 條定理＋... 個定義／實例／結構
✔ 無 sorryAx、無白名單外公理
```

這就是「證明完畢」的第二層意思：

> **證明不只存在，而且它的假設被完整列出並自動檢查；沒有偷偷多加一條公理。**

### 3.3 四條自訂公理是「明示的地基」，不是「證明的缺口」

整個函式庫只引入四條與數學基礎有關的公理：

| 公理 | 作用 |
|---|---|
| `Minilib.em` | 排中律，讓經典邏輯可用 |
| `Minilib.Real` | 實數型別的存在 |
| `Minilib.instLinearOrderedFieldReal` | 實數是線性有序域 |
| `Minilib.completeness` | 實數的 Dedekind 完備性 |

另外三條 `propext`、`Quot.sound`、`Classical.choice` 是 Lean／古典數學的標準公理。

這些是**整個數學大廈的地基假設**，不是某個定理證不出來時臨時補的洞。就像一般數學也預設實數是完備有序域、允許排中律一樣，這裡只是把它們明明白白寫出來。
因此更精確的說法是：

> 每個定理都是「在上述公理成立的前提下」被完整證明。
> 定理的陳述與它的公理依賴都可以用 `#print axioms` 查到。

至於代數、機率等結構（`Group`、`Ring`、`Field`、`ProbSpace` 等），定理若寫成 `[Field F] → ...`，意思是「對所有滿足域公理的 `F` 都成立」，這是**全稱量化**，不是額外的公理假設。

### 3.4 CI 讓「證明完畢」可重現、可持續

`.github/workflows/ci.yml` 每次 push／PR 都會做四件事：

| 步驟 | 指令 | 意義 |
|---|---|---|
| 建置全部目標 | `lake build` | 函式庫與 `Examples` 全部編譯；任何證明壞掉就失敗 |
| 公理稽核 | `lake env lean scripts/AxiomAudit.lean` | 全量檢查是否出現 `sorryAx` 或白名單外公理 |
| 文件同步 | `python3 scripts/gen_theorems.py --check` | `doc/theorems.md` 必須與原始碼一致 |
| 可讀性預算 | `./scripts/budget.sh` | 單檔與單一證明長度超標時警告 |

這代表「證明完畢」不是一次性宣稱，而是：

> **在任何一台裝好 Lean 的機器上，重新執行同樣的指令，都能得到同樣的檢查結果。**

### 3.5 所以「證明完畢」到底在說什麼？

可以分成兩層，才不會誤解：

1. **單一定理層次：** 這條定理已被形式化，證明項通過 kernel 檢查，且只依賴明示的公理。這是「真的證完了」。
2. **整個函式庫層次：** 函式庫涵蓋的是各領域的**骨幹**，不是全部數學。它證明「這些骨幹可以形式化」，不是「數學已經全部被形式化」。

換句話說：

> **「證明完畢」是對每一條列出的定理說的，不是對「所有人類數學」說的。**

---

## 4. 如何自己驗證

在 `lean-minilib` 資料夾中依序執行（需要 Lean 4 與 Lake）：

```bash
lake build
lake env lean scripts/AxiomAudit.lean
python3 scripts/gen_theorems.py --check
./scripts/budget.sh
```

也可以直接查某一條定理依賴哪些公理：

```lean
import Minilib

#print axioms Minilib.ProbSpace.p_compl
```

若想閱讀證明，建議用 VS Code 的 Lean 4 擴充套件打開 `Minilib/*.lean`，把游標停在證明中，Infoview 會顯示當下的目標與可用假設。

---

## 5. 範圍與限制（避免過度解讀）

`lean-minilib` 很努力，但仍有明確邊界：

- **不是完整數學百科。** 它追求各領域的骨幹定理；`doc/coverage.md` 也列出尚未深入的部分，例如完整的 `Lᵖ` 空間、Fourier 級數收斂的一般理論、流形、代數拓撲、連續時間隨機微積分、Galois 理論、範疇論等。
- **有些結果是特定版本。** 例如 Green 定理在矩形上、Cauchy 定理在矩形／折線上、中央極限定理是 de Moivre–Laplace 版本；這些是紮實的定理，但不是最一般的版本。
- **測度取實數值、有限測度**，沒有引入廣義實數與完整的 Lebesgue 測度論宇宙。
- **公理本身不被證明。** 形式系統只能證明「由公理推出的結論」；它不能證明這四條公理彼此一致（那會撞上 Gödel 的限制），也不能證明 Lean kernel 本身沒有 bug。這是所有形式化的共同邊界。
- **不是軟體驗證。** 這裡驗證的是數學定理，不是某個應用程式的安全性或正確性。

把這些限制說清楚，反而讓「證明完畢」的 claim 更可信：**它證明的就是它說它證明的，沒有多也沒有少。**

---

## 6. 結語

`lean-minilib` 的價值不只在於「收集了很多定理」，而在於它把三件事同時做到：

1. **形式化**：定理有 Lean kernel 檢查的完整證明。
2. **公理透明**：所有依賴的公理被列出，CI 全量稽核，沒有 `sorry`。
3. **可重現**：`lake build` 與稽核指令在任何環境都能重跑。

所以「為什麼那樣就算證明完畢？」的答案是：

> 因為這裡的「完畢」不是修辭，而是**可執行、可檢查、可重現的驗證結果**。
> 一條定理被 Lean 接受、且只依賴明示公理，它在形式數學的意義下就證完了。

---

本 README 的內容整理、檔案分析與撰寫，使用 [opencode](https://opencode.ai) 完成。
