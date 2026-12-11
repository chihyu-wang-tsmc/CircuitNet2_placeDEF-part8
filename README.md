# CircuitNet2_placeDEF-part8（CircuitNet 2.0 place 後的 DEF，第 8／96 個）

這個 repo 放 openc910-1 的 8 個 place DEF（openc910-1 的第 1／12 個 repo），從 `openc910-1_freq_200_mp_1_fpu_50_fpa_1.0_p_1_fi_ap` 到 `openc910-1_freq_200_mp_1_fpu_55_fpa_1.0_p_1_fi_ar`，壓縮後約 451 MB。

CircuitNet 2.0 的 8 個設計共 10,790 個樣本的 place 後 DEF，壓縮後共 44.51 GB（同一個設計裡內容相同的只存一份），分成 96 個 repo，每個最多約 0.5 GB，對照表在下面。總索引在 [eda-benchmarks](https://github.com/chihyu-wang-tsmc/eda-benchmarks)。壅塞／DRC 等特徵在 [CircuitNet2_benchmarks](https://github.com/chihyu-wang-tsmc/CircuitNet2_benchmarks-part1)；讀 DEF 要用的 14nm LEF（`CircuitNet-N14/raw_data/N14.lef`）和 netlist 在那裡的 part1。

## 來源

[Hugging Face CircuitNet/CircuitNet](https://huggingface.co/datasets/CircuitNet/CircuitNet) 的 revision `df74f33e302f927bf0548dc0d7936ca43b634f2a`，`CircuitNet-N14/raw_data/DEF/` 底下的 24 個檔案（官方 2025-11-23 上傳，共 233,308,717,758 bytes）。2026-12-11 下載，每個檔案下載時都核對了位元組數和 Hugging Face 提供的 SHA-256。程式碼和說明在 [circuitnet/CircuitNet](https://github.com/circuitnet/CircuitNet) 和[官網](https://circuitnet.github.io/)。

官方壓縮檔裡大部分樣本有 place 和 detailed route 兩個 DEF；這裡只收 place 的（檔名結尾 `_place.def`），每個 DEF 各自用 gzip（level 6）壓縮，DEF 內容沒有修改。`MANIFEST.tsv` 記了每個 DEF 解壓後的 SHA-256，可以用 `zcat 檔名 | sha256sum` 核對。

授權：BSD-3-Clause（官方 `LICENSE`，原文照收）。

CircuitNet 2.0 是 ICLR 2024 論文 [CircuitNet 2.0: An Advanced Dataset for Promoting Machine Learning Innovations in Realistic Chip Design Environment](https://openreview.net/forum?id=nMFSUjxMIl) 的資料集，官方名稱是 CircuitNet-N14。資料用商用 EDA 工具和 14nm FinFET 製程產生，涵蓋 8 個設計：RISC-V 的 RISCY、RISCY-FPU、zero-riscy、openc910，GPU 的 Vortex-small／Vortex-large，AI 加速器的 nvdla-small／nvdla-large。

## 內容

檔案放在 `CircuitNet-N14/raw_data/DEF/<設計>/` 底下，每個樣本一個 `<樣本名稱>_place.def.gz`。樣本名稱就是官方的名稱，由設計和流程參數組成，例如 `Vortex-small_freq_200_mp_1_fpu_50_fpa_1.0_p_1_fi_ap`。

| 設計 | place DEF 數 | 內容不同的 | 壓縮後大小（不重複） | 放在 |
|---|---|---|---|---|
| Vortex-small | 96 | 49 | 0.95 GB | [part1](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part1)～[part3](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part3) |
| nvdla-small | 96 | 49 | 1.81 GB | [part4](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part4)～[part7](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part7) |
| openc910-1 | 96 | 48 | 5.43 GB | [part8](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part8)～[part19](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part19) |
| Vortex-large | 74 | 37 | 4.30 GB | [part20](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part20)～[part29](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part29) |
| nvdla-large | 65 | 34 | 7.47 GB | [part30](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part30)～[part46](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part46) |
| zero-riscy | 3,452 | 1,296 | 5.84 GB | [part47](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part47)～[part58](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part58) |
| RISCY | 3,456 | 1,296 | 7.80 GB | [part59](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part59)～[part74](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part74) |
| RISCY-FPU | 3,455 | 1,296 | 10.92 GB | [part75](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part75)～[part96](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part96) |

- 同一組參數的 `fi_ap` 和 `fi_ar` 兩個樣本，place DEF 的內容大多完全相同（官方檔案本身就是這樣，共 5,389 對）。內容相同的檔名都保留，而且放在同一個 repo，git 只存一份，所以不佔額外的 repo 空間；clone 下來後各佔一份磁碟空間。`MANIFEST.tsv` 的 `identical_to` 欄寫了每個檔案和哪個樣本（內容相同的樣本裡名稱排序最前面的那個）相同。
- 參數不同的樣本也有 place DEF 完全相同的（官方檔案本身就是這樣）：zero-riscy 的 `mp_3` 樣本和其他參數都一樣的 `mp_1` 樣本相比，861／861 組的 place DEF 完全相同（例如 `zero-riscy_freq_200_mp_1_fpu_50_fpa_1.0_p_0_fi_ap` 和 `zero-riscy_freq_200_mp_3_fpu_50_fpa_1.0_p_0_fi_ap`）；RISCY 的 `mp_3` 樣本和其他參數都一樣的 `mp_1` 樣本相比，864／864 組的 place DEF 完全相同（例如 `RISCY_freq_200_mp_1_fpu_50_fpa_1.0_p_0_fi_ap` 和 `RISCY_freq_200_mp_3_fpu_50_fpa_1.0_p_0_fi_ap`）；RISCY-FPU 的 `mp_3` 樣本和其他參數都一樣的 `mp_1` 樣本相比，863／863 組的 place DEF 完全相同（例如 `RISCY-FPU_freq_200_mp_1_fpu_50_fpa_1.0_p_0_fi_ap` 和 `RISCY-FPU_freq_200_mp_3_fpu_50_fpa_1.0_p_0_fi_ap`）。拿來切訓練／測試集時，請先用 `MANIFEST.tsv` 的 `def_sha256` 去重，避免同一份 DEF 同時出現在兩邊。
- 壓縮後超過 49 MiB 的 DEF（120 個）切成 49 MiB 的分割檔（`….def.gz.part00`、`.part01`……），同一個 DEF 的分割檔都在同一個 repo，還原時要先接回去（見下面的指令）。
- 這些 place DEF 不是只有擺放結果：10,790／10,790 個在 NETS 段落裡幾乎每條 net 都已經有 `+ ROUTED` 的繞線。這些繞線沒有 MASK 資訊，線段也比同一個樣本 detailed route 的 DEF 少（Vortex-small 的一個樣本是 139 萬段對 175 萬段），官方沒有說明是哪個階段的結果，可能是 place 階段的 early global route。如果要當成純粹 place 後的輸入，NETS 裡的繞線要忽略。`MANIFEST.tsv` 的 `nets_routed` 欄是每個 DEF 在 NETS 段落裡 `ROUTED` 出現的次數。
- 官方檔案有放錯的 DEF：`Vortex-small_freq_500_mp_1_fpu_50_fpa_1.0_p_1_fi_ap` 的 DEF 其實是 `NV_nvdla`（1,561,978 個元件、1.89 GB），不是 Vortex-small 的其他樣本那樣的 `Vortex`，內容和 `nvdla-large_freq_500_mp_1_fpu_50_fpa_1.0_p_1_fi_ap` 的 DEF 完全相同。這裡照原樣收錄，使用時請排除。`MANIFEST.tsv` 的 `def_design`、`components`、`nets` 欄是每個 DEF 檔頭的設計名稱、元件數和 net 數，可以用來檢查。
- 官方不是每組參數都有樣本：把每個設計各參數出現過的值交叉組合起來，Vortex-large 少 22 組、nvdla-large 少 31 組、zero-riscy 少 4 組（`freq_200_mp_2_fpu_60_fpa_1.5_p_1_fi_ar`、`freq_200_mp_3_fpu_50_fpa_1.5_p_2_fi_ap`、`freq_500_mp_3_fpu_50_fpa_1.0_p_0_fi_ap`、`freq_500_mp_3_fpu_70_fpa_1.5_p_1_fi_ap`）、RISCY-FPU 少 1 組（`freq_500_mp_3_fpu_75_fpa_2.0_p_1_fi_ar`）；這些組合在官方壓縮檔裡沒有任何 DEF。
- 沒有收錄：detailed route 之後的 DEF。官方壓縮檔裡它和 place DEF 放在一起，各設計的數量是 Vortex-small 96 個、nvdla-small 94 個、openc910-1 0 個、Vortex-large 73 個、nvdla-large 57 個、zero-riscy 3,441 個、RISCY 3,456 個、RISCY-FPU 3,450 個（0 個表示官方只放了 place DEF）。有 route DEF 的設計裡，另有 27 個樣本只有 place DEF、沒有 detailed route 的 DEF（官方沒有說明原因），名單在下面。

<details>
<summary>只有 place DEF、沒有 detailed route DEF 的 27 個樣本</summary>

- `nvdla-small_freq_200_mp_1_fpu_55_fpa_1.0_p_1_fi_ap`
- `nvdla-small_freq_200_mp_2_fpu_50_fpa_1.0_p_1_fi_ap`
- `Vortex-large_freq_200_mp_1_fpu_60_fpa_1.0_p_4_fi_ar`
- `nvdla-large_freq_200_mp_2_fpu_65_fpa_1.0_p_1_fi_ap`
- `nvdla-large_freq_200_mp_2_fpu_65_fpa_1.0_p_1_fi_ar`
- `nvdla-large_freq_200_mp_2_fpu_65_fpa_1.0_p_2_fi_ap`
- `nvdla-large_freq_200_mp_2_fpu_65_fpa_1.0_p_2_fi_ar`
- `nvdla-large_freq_200_mp_2_fpu_65_fpa_1.0_p_4_fi_ar`
- `nvdla-large_freq_500_mp_1_fpu_55_fpa_1.0_p_4_fi_ar`
- `nvdla-large_freq_500_mp_1_fpu_65_fpa_1.0_p_1_fi_ap`
- `nvdla-large_freq_500_mp_1_fpu_65_fpa_1.0_p_1_fi_ar`
- `zero-riscy_freq_200_mp_1_fpu_60_fpa_2.0_p_6_fi_ap`
- `zero-riscy_freq_200_mp_1_fpu_70_fpa_1.0_p_5_fi_ar`
- `zero-riscy_freq_200_mp_2_fpu_60_fpa_2.0_p_0_fi_ar`
- `zero-riscy_freq_200_mp_4_fpu_70_fpa_1.0_p_5_fi_ar`
- `zero-riscy_freq_500_mp_2_fpu_65_fpa_1.5_p_5_fi_ar`
- `zero-riscy_freq_500_mp_3_fpu_55_fpa_1.5_p_2_fi_ap`
- `zero-riscy_freq_50_mp_1_fpu_70_fpa_2.0_p_1_fi_ap`
- `zero-riscy_freq_50_mp_2_fpu_50_fpa_1.5_p_4_fi_ar`
- `zero-riscy_freq_50_mp_2_fpu_65_fpa_2.0_p_6_fi_ap`
- `zero-riscy_freq_50_mp_3_fpu_55_fpa_1.5_p_7_fi_ap`
- `zero-riscy_freq_50_mp_3_fpu_75_fpa_2.0_p_0_fi_ap`
- `RISCY-FPU_freq_500_mp_3_fpu_75_fpa_1.0_p_4_fi_ap`
- `RISCY-FPU_freq_500_mp_4_fpu_70_fpa_1.5_p_1_fi_ap`
- `RISCY-FPU_freq_50_mp_1_fpu_70_fpa_2.0_p_0_fi_ap`
- `RISCY-FPU_freq_50_mp_2_fpu_75_fpa_2.0_p_7_fi_ap`
- `RISCY-FPU_freq_50_mp_4_fpu_75_fpa_1.0_p_3_fi_ar`

</details>

每個 repo 另外都有：

- `LICENSE`：BSD-3-Clause 原文。
- `MANIFEST.tsv`：全部 place DEF 的設計、樣本名稱、DEF 的大小和 SHA-256、壓縮檔的路徑、大小和 SHA-256、分割檔數、放在哪個 repo、和哪個樣本內容相同，以及 NETS 段落裡 `ROUTED` 出現的次數。
- `SHA256SUMS`：這個 repo 裡每個 `.def.gz`（分割檔接回去之後）的 SHA-256。

## 還原

以下指令用 bash 執行。

```bash
git clone --depth 1 https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part8.git
cd CircuitNet2_placeDEF-part8
for p in $(find CircuitNet-N14 -name '*.gz.part00'); do f=${p%.part00}; cat "$f".part?? > "$f" && rm "$f".part??; done
sha256sum -c SHA256SUMS
```

`.def.gz` 可以直接用 `zcat` 讀，或用 `gunzip -k` 解壓（place DEF 解壓後大約是壓縮檔的 10 倍）。

## repo 對照表

| Repo | 設計 | place DEF 數 | 大小（不重複） |
|---|---|---|---|
| [part1](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part1) | Vortex-small | 42 | 320 MB |
| [part2](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part2) | Vortex-small | 12 | 310 MB |
| [part3](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part3) | Vortex-small | 42 | 318 MB |
| [part4](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part4) | nvdla-small | 24 | 443 MB |
| [part5](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part5) | nvdla-small | 24 | 443 MB |
| [part6](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part6) | nvdla-small | 24 | 480 MB |
| [part7](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part7) | nvdla-small | 24 | 444 MB |
| [part8](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part8) | openc910-1 | 8 | 451 MB |
| [part9](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part9) | openc910-1 | 8 | 450 MB |
| [part10](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part10) | openc910-1 | 8 | 447 MB |
| [part11](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part11) | openc910-1 | 8 | 450 MB |
| [part12](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part12) | openc910-1 | 8 | 448 MB |
| [part13](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part13) | openc910-1 | 8 | 447 MB |
| [part14](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part14) | openc910-1 | 8 | 458 MB |
| [part15](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part15) | openc910-1 | 8 | 456 MB |
| [part16](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part16) | openc910-1 | 8 | 454 MB |
| [part17](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part17) | openc910-1 | 8 | 457 MB |
| [part18](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part18) | openc910-1 | 8 | 456 MB |
| [part19](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part19) | openc910-1 | 8 | 453 MB |
| [part20](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part20) | Vortex-large | 6 | 351 MB |
| [part21](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part21) | Vortex-large | 8 | 468 MB |
| [part22](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part22) | Vortex-large | 8 | 465 MB |
| [part23](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part23) | Vortex-large | 6 | 352 MB |
| [part24](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part24) | Vortex-large | 6 | 353 MB |
| [part25](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part25) | Vortex-large | 8 | 466 MB |
| [part26](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part26) | Vortex-large | 8 | 466 MB |
| [part27](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part27) | Vortex-large | 8 | 460 MB |
| [part28](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part28) | Vortex-large | 8 | 457 MB |
| [part29](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part29) | Vortex-large | 8 | 459 MB |
| [part30](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part30) | nvdla-large | 4 | 446 MB |
| [part31](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part31) | nvdla-large | 3 | 444 MB |
| [part32](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part32) | nvdla-large | 4 | 442 MB |
| [part33](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part33) | nvdla-large | 4 | 445 MB |
| [part34](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part34) | nvdla-large | 4 | 448 MB |
| [part35](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part35) | nvdla-large | 4 | 445 MB |
| [part36](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part36) | nvdla-large | 3 | 442 MB |
| [part37](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part37) | nvdla-large | 3 | 444 MB |
| [part38](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part38) | nvdla-large | 4 | 442 MB |
| [part39](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part39) | nvdla-large | 4 | 442 MB |
| [part40](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part40) | nvdla-large | 4 | 441 MB |
| [part41](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part41) | nvdla-large | 4 | 442 MB |
| [part42](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part42) | nvdla-large | 4 | 435 MB |
| [part43](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part43) | nvdla-large | 4 | 430 MB |
| [part44](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part44) | nvdla-large | 4 | 424 MB |
| [part45](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part45) | nvdla-large | 4 | 429 MB |
| [part46](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part46) | nvdla-large | 4 | 425 MB |
| [part47](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part47) | zero-riscy | 431 | 486 MB |
| [part48](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part48) | zero-riscy | 289 | 488 MB |
| [part49](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part49) | zero-riscy | 218 | 487 MB |
| [part50](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part50) | zero-riscy | 223 | 488 MB |
| [part51](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part51) | zero-riscy | 423 | 485 MB |
| [part52](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part52) | zero-riscy | 284 | 487 MB |
| [part53](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part53) | zero-riscy | 214 | 487 MB |
| [part54](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part54) | zero-riscy | 214 | 487 MB |
| [part55](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part55) | zero-riscy | 428 | 486 MB |
| [part56](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part56) | zero-riscy | 292 | 484 MB |
| [part57](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part57) | zero-riscy | 218 | 488 MB |
| [part58](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part58) | zero-riscy | 218 | 488 MB |
| [part59](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part59) | RISCY | 324 | 487 MB |
| [part60](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part60) | RISCY | 288 | 486 MB |
| [part61](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part61) | RISCY | 164 | 490 MB |
| [part62](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part62) | RISCY | 164 | 491 MB |
| [part63](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part63) | RISCY | 162 | 485 MB |
| [part64](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part64) | RISCY | 270 | 485 MB |
| [part65](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part65) | RISCY | 320 | 487 MB |
| [part66](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part66) | RISCY | 178 | 486 MB |
| [part67](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part67) | RISCY | 162 | 490 MB |
| [part68](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part68) | RISCY | 160 | 487 MB |
| [part69](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part69) | RISCY | 212 | 491 MB |
| [part70](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part70) | RISCY | 324 | 486 MB |
| [part71](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part71) | RISCY | 238 | 485 MB |
| [part72](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part72) | RISCY | 164 | 489 MB |
| [part73](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part73) | RISCY | 162 | 485 MB |
| [part74](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part74) | RISCY | 164 | 490 MB |
| [part75](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part75) | RISCY-FPU | 240 | 501 MB |
| [part76](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part76) | RISCY-FPU | 240 | 498 MB |
| [part77](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part77) | RISCY-FPU | 168 | 499 MB |
| [part78](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part78) | RISCY-FPU | 120 | 497 MB |
| [part79](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part79) | RISCY-FPU | 120 | 497 MB |
| [part80](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part80) | RISCY-FPU | 120 | 499 MB |
| [part81](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part81) | RISCY-FPU | 120 | 498 MB |
| [part82](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part82) | RISCY-FPU | 204 | 495 MB |
| [part83](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part83) | RISCY-FPU | 228 | 497 MB |
| [part84](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part84) | RISCY-FPU | 197 | 498 MB |
| [part85](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part85) | RISCY-FPU | 114 | 498 MB |
| [part86](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part86) | RISCY-FPU | 114 | 496 MB |
| [part87](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part87) | RISCY-FPU | 114 | 500 MB |
| [part88](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part88) | RISCY-FPU | 114 | 497 MB |
| [part89](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part89) | RISCY-FPU | 138 | 493 MB |
| [part90](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part90) | RISCY-FPU | 240 | 495 MB |
| [part91](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part91) | RISCY-FPU | 240 | 494 MB |
| [part92](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part92) | RISCY-FPU | 144 | 495 MB |
| [part93](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part93) | RISCY-FPU | 120 | 493 MB |
| [part94](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part94) | RISCY-FPU | 120 | 493 MB |
| [part95](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part95) | RISCY-FPU | 120 | 494 MB |
| [part96](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part96) | RISCY-FPU | 120 | 494 MB |
