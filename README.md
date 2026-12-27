# 聲紋輸入法

只把您講的話打成字的安卓輸入法。旁人講話時會比對聲紋，不是您的聲音就略過。

## 下載

**[下載最新版](https://github.com/chunchang0826-png/voice-id-keyboard/raw/main/voice-id-keyboard.apk)**（約 13 MB）

- 需要安卓 8.0 以上的手機，蘋果手機不能用。
- 第一次開啟會再下載約 270 MB 的語音模型，請連無線網路。
- 更新時直接安裝新版蓋過舊版，聲紋不用重錄。

每一版改了什麼，請看[更新日誌](更新日誌.md)。

## 安裝教學

可列印的版本：[安裝教學 PDF](教學/聲紋輸入法安裝教學.pdf)

![安裝教學第 1 頁](教學/聲紋輸入法安裝教學_第1頁.jpg)

![安裝教學第 2 頁](教學/聲紋輸入法安裝教學_第2頁.jpg)

## 功能

- 支援繁體中文和英文。
- 停一下，單獨講「送出」「確認」或「輸入」就送出，可以關掉。
- 送出後自動回到輸入框，直接講下一句。
- 接著車載藍牙或耳機時，自動改用它的麥克風。
- 可以調整辨識的寬鬆或嚴格。

## 隱私與權限

- 聲音和聲紋都在手機裡處理，不會上傳。網路只用來下載語音模型。
- 「幫我按送出」需要無障礙權限，它能讀取畫面內容。本程式只在聊天軟體裡用它按送出鍵、點回輸入框。這項可以不開，改用手按送出。

## 限制

- 旁人和您同時講話時，無法把兩個人的聲音分開。
- 很短的一兩個字，或環境很吵時，可能會認錯。
- 聲紋比對是為了減少旁人的聲音，不能當成保全或身分驗證使用。

## 使用的開放原始碼元件

- [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx)（Apache-2.0）
- [Silero VAD](https://github.com/snakers4/silero-vad)（MIT）
- [3D-Speaker CAM++](https://github.com/modelscope/3D-Speaker)（Apache-2.0）
- [SenseVoice](https://github.com/FunAudioLLM/SenseVoice)（FunASR 模型授權）
- [OpenCC](https://github.com/BYVoid/OpenCC)（Apache-2.0）

開發者：Wuchunchang(TW)
