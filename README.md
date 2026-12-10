# CircuitNet2_placeDEF-part8（CircuitNet 2.0 place 後的 DEF，第 8 個）

這個 repo 放 openc910-1 的 8 個 place DEF（openc910-1 的第 1／12 個 repo），從 `openc910-1_freq_200_mp_1_fpu_50_fpa_1.0_p_1_fi_ap` 到 `openc910-1_freq_200_mp_1_fpu_55_fpa_1.0_p_1_fi_ar`，壓縮後約 451 MB。

CircuitNet 2.0 的 8 個設計會依序放進 CircuitNet2_placeDEF-part1、part2……，目前放好的是：openc910-1、Vortex-small、nvdla-small。其他設計還在處理，全部完成後會更新這份說明和 `MANIFEST.tsv`。總索引在 [eda-benchmarks](https://github.com/chihyu-wang-tsmc/eda-benchmarks)。壅塞／DRC 等特徵在 [CircuitNet2_benchmarks](https://github.com/chihyu-wang-tsmc/CircuitNet2_benchmarks-part1)；讀 DEF 要用的 14nm LEF（`CircuitNet-N14/raw_data/N14.lef`）和 netlist 在那裡的 part1。

## 來源

[Hugging Face CircuitNet/CircuitNet](https://huggingface.co/datasets/CircuitNet/CircuitNet) 的 revision `df74f33e302f927bf0548dc0d7936ca43b634f2a`，`CircuitNet-N14/raw_data/DEF/` 底下的 24 個檔案（官方 2025-11-23 上傳，共 233,308,717,758 bytes）。2026-12-11 下載，每個檔案下載時都核對了位元組數和 Hugging Face 提供的 SHA-256。程式碼和說明在 [circuitnet/CircuitNet](https://github.com/circuitnet/CircuitNet) 和[官網](https://circuitnet.github.io/)。

官方壓縮檔裡每個樣本有 place 和 detailed route 兩個 DEF；這裡只收 place 的（檔名結尾 `_place.def`），每個 DEF 各自用 gzip（level 6）壓縮，DEF 內容沒有修改。`MANIFEST.tsv` 記了每個 DEF 解壓後的 SHA-256，可以用 `zcat 檔名 | sha256sum` 核對。

授權：BSD-3-Clause（官方 `LICENSE`，原文照收）。

CircuitNet 2.0 是 ICLR 2024 論文 [CircuitNet 2.0: An Advanced Dataset for Promoting Machine Learning Innovations in Realistic Chip Design Environment](https://openreview.net/forum?id=nMFSUjxMIl) 的資料集，官方名稱是 CircuitNet-N14。資料用商用 EDA 工具和 14nm FinFET 製程產生，涵蓋 8 個設計：RISC-V 的 RISCY、RISCY-FPU、zero-riscy、openc910，GPU 的 Vortex-small／Vortex-large，AI 加速器的 nvdla-small／nvdla-large。

## 內容

檔案放在 `CircuitNet-N14/raw_data/DEF/<設計>/` 底下，每個樣本一個 `<樣本名稱>_place.def.gz`。樣本名稱就是官方的名稱，由設計和流程參數組成，例如 `Vortex-small_freq_200_mp_1_fpu_50_fpa_1.0_p_1_fi_ap`。

| 設計 | place DEF 數 | 內容不同的 | 壓縮後大小（不重複） | 放在 |
|---|---|---|---|---|
| openc910-1 | 96 | 48 | 5.43 GB | [part8](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part8)～[part19](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part19) |
| Vortex-small | 96 | 49 | 0.95 GB | [part1](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part1)～[part3](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part3) |
| nvdla-small | 96 | 49 | 1.81 GB | [part4](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part4)～[part7](https://github.com/chihyu-wang-tsmc/CircuitNet2_placeDEF-part7) |

- 同一組參數的 `fi_ap` 和 `fi_ar` 兩個樣本，place DEF 的內容大多完全相同（官方檔案本身就是這樣，目前有 140 對）。兩個檔名都保留，而且放在同一個 repo，git 只存一份，所以不佔額外的 repo 空間；clone 下來後各佔一份磁碟空間。`MANIFEST.tsv` 的 `identical_to` 欄寫了每個檔案和哪個樣本相同。
- 壓縮後超過 49 MiB 的 DEF（49 個）切成 49 MiB 的分割檔（`….def.gz.part00`、`.part01`……），同一個 DEF 的分割檔都在同一個 repo，還原時要先接回去（見下面的指令）。
- 這些 place DEF 不是只有擺放結果：288／288 個在 NETS 段落裡幾乎每條 net 都已經有 `+ ROUTED` 的繞線。這些繞線沒有 MASK 資訊，線段也比同一個樣本 detailed route 的 DEF 少（Vortex-small 的一個樣本是 139 萬段對 175 萬段），官方沒有說明是哪個階段的結果，可能是 place 階段的 early global route。如果要當成純粹 place 後的輸入，NETS 裡的繞線要忽略。`MANIFEST.tsv` 的 `nets_routed` 欄是每個 DEF 在 NETS 段落裡 `ROUTED` 出現的次數。
- 官方檔案有放錯的 DEF：`Vortex-small_freq_500_mp_1_fpu_50_fpa_1.0_p_1_fi_ap` 的 DEF 其實是 `NV_nvdla`（1,561,978 個元件、1.89 GB），不是 Vortex-small 的其他樣本那樣的 `Vortex`。這裡照原樣收錄，使用時請排除。`MANIFEST.tsv` 的 `def_design`、`components`、`nets` 欄是每個 DEF 檔頭的設計名稱、元件數和 net 數，可以用來檢查。
- 沒有收錄：detailed route 之後的 DEF（官方壓縮檔裡和 place DEF 放在一起，這裡只取 place 的）。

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
