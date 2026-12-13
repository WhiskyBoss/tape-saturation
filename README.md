# 磁帶飽和模擬器 Tape Saturation

以 WebAudio 即時模擬磁帶飽和、wow/flutter 音高晃動、磁帶嘶聲與磁帶 EQ 的單頁工具。

- 內建示範 loop／測試音（和弦 pad、節奏 groove、旋律 arp、440 Hz、掃頻），全部即時合成，不需麥克風、不上傳音訊
- tanh 軟飽和（WaveShaper，2x oversample）＋ Drive 與增益補償
- Wow（0.1–2 Hz）／Flutter（4–12 Hz）以 LFO 調變短延遲線實現，顯示峰值音高偏移（cents）
- 磁帶嘶聲（濾波噪聲）、高通／低通磁帶 EQ、磁帶老化綜合參數（連動 EQ／hiss／wow／drive）
- 處理前／後（bypass）A/B 切換、即時波形（AnalyserNode）與飽和曲線圖
- 5 種磁帶預設；誠實標示為近似模型，非特定硬體實測複刻

單一 `index.html`、無外部相依，介面為繁體中文（zh-Hant），行動裝置優先響應式設計。

## 免責聲明
非營利教育與娛樂用途的近似模型，不代表任何特定磁帶機的實測表現。請以適中音量聆聽。
