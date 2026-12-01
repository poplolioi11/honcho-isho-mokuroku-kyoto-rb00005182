# 方法 · Methods

本版依館方 IIIF順序編號，涵蓋 1 冊、32 幅。每幅記館方頁面連結、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。依底本逐幅由右至左記錄，保留直欄佈局、可辨方框與朱墨眉記、小字、行側注與題下署記。目錄原有的空欄、透墨與重複著錄按各頁處理。閱讀 TXT 用角括號保存卷數、署記及細目；疑讀以缺號或欄級說明定位。

本機古籍 OCR 產出 31 幅候選，素裝封底無候選，照原圖確認。原圖覆核逐欄分辨書名、著者、卷冊、版本、眉批、朱墨記號和透墨，保留不同寫法。逐幅評估正面印文、可辨訓點及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 32 canvases were inspected against the source images with AI assistance. Local NDLOCR produced candidates for 31 images. The wordless back cover was checked visually. Column-by-column review used the source images to distinguish bibliographic details, notes, ink marks and show-through.The edition follows right-to-left column order and separates headings, small writing and visible marginal marks from catalogue entries. The reading TXT retains bibliographic annotations in brackets. Repeat entries and blank ruled faces remain in source order. Uncertain readings are marked for checking against the images. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://rmda.kulib.kyoto-u.ac.jp/item/rb00005182) · [IIIF 1](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00005182/manifest.json)
