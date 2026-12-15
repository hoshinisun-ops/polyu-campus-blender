# PolyU Campus R7 · 模型分卷

[項目首頁 / Project home](https://github.com/hoshinisun-ops/polyu-campus-blender)

將全部八個分卷下載至同一資料夾，保留檔名。用 7-Zip 開啟 `PolyU-Campus-R7.zip.001` 並解壓。macOS 或 Linux 也可以在終端機執行下列指令。

Download all eight parts together. Open the first part in 7-Zip, or join and verify the ZIP on macOS or Linux.

```sh
cat PolyU-Campus-R7.zip.00[1-8] > PolyU-Campus-R7.zip
shasum -a 256 -c PolyU-Campus-R7.zip.sha256
unzip -n PolyU-Campus-R7.zip
shasum -a 256 -c SHA256SUMS
```

Open `PolyU-Campus-R7.blend` in Blender 5.3.1. Noncommercial use with attribution under [CC BY-NC 4.0](LICENSE). See [NOTICE.md](NOTICE.md) for third-party rights.
