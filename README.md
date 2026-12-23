# RitS 訓練資料（第 2／3 個）

這個 repo 只放主檔的第 12 到 24 塊，不能單獨使用。說明、還原程式和注意事項都在 [RitS-dataset-part1](https://github.com/chihyu-wang-tsmc/RitS-dataset-part1)。

把三個 repo 下載到同一個資料夾，再執行還原程式：

```bash
git clone --depth 1 https://github.com/chihyu-wang-tsmc/RitS-dataset-part1
git clone --depth 1 https://github.com/chihyu-wang-tsmc/RitS-dataset-part2
git clone --depth 1 https://github.com/chihyu-wang-tsmc/RitS-dataset-part3
python RitS-dataset-part1/restore.py
```

`SHA256SUMS` 是這個 repo 各檔案的 SHA-256，用 `sha256sum -c SHA256SUMS` 核對。

## 來源與授權

Nikitin, F.; Anstine, D. M.; Isayev, O. *RitS: Transition-State Dataset, Pretrained Models, and Reaction Pathway Data.* Carnegie Mellon University, 2026. https://doi.org/10.1184/R1/35166532.v1

授權是 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)（見 `LICENSE`），使用時請註明原作者。這裡只改了存放格式，資料內容沒有改動。
