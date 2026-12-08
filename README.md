# Raubot.cpp

Raubot LM 使用的推論引擎（Windows x64、Linux x64）。一個引擎包就含文字、看圖、繪圖、影片、語音和聽寫：`llama.cpp`（文字、看圖、語音模型）、`stable-diffusion.cpp`（繪圖和影片）、`whisper.cpp`（聽寫）。下載位置：本頁的 **Releases**。建議直接在 Raubot LM 的「引擎」分頁下載安裝（需要 Raubot LM 0.6.3 以上）。

| 系統與顯示卡 | 要下載的檔案 |
|---|---|
| Windows，NVIDIA | `raubot.cpp-cuda-hybrid-…-win-x64.zip` 和 `vendor-cuda-…-win-x64.zip`（已檢查啟動與相依函式庫） |
| Windows，AMD Radeon RX 6800／6900、7000、9000 系列 | `raubot.cpp-hip-hybrid-…-win-x64.zip` 和 `vendor-hip-…-win-x64.zip` |
| Linux，NVIDIA | `raubot.cpp-cuda-hybrid-…-linux-x64.zip` 和 `vendor-cuda-…-linux-x64.zip` |
| Linux，AMD | `raubot.cpp-hip-hybrid-…-linux-x64.zip` 和 `vendor-hip-…-linux-x64.zip`（不支援 WSL） |

Linux 的 AMD 版附有 LGPL 元件，對應的原始碼是同一個 release 的 `sources-rocm-sysdeps-10.2.zip`。

## AMD（Windows）：另外要取得兩個檔案

Windows 的 AMD 版需要 AMD 的 `amdhip64_7.dll` 和 `amd_comgr.dll`（`rocm_sdk_core` 10.2.0），這兩個檔案不在本頁的壓縮檔裡。Raubot LM 會在下載該引擎時提供「向 AMD 下載」，並核對是否和編譯時相同。離線安裝時，把這兩個檔案放進該引擎的資料夾和它的 `sd` 子資料夾。

## 安裝

Windows 安裝版的引擎資料夾是 `%LOCALAPPDATA%\com.raubotlm.desktop\engines\`（沒有就自己建立）。

1. 引擎包解壓到 `engines\raubot.cpp\<版本>\`，版本是檔名中 `raubot.cpp-` 之後、`-win-x64` 之前的那一段，例如 `cuda-hybrid-a386950-e637c7b-96ec4d9-p49f40b`。
2. 函式庫包解壓到 `engines\vendor\hip-10.2\`（AMD）或 `engines\vendor\cuda-13.3\`（NVIDIA）。
3. 重新打開 Raubot LM，到「引擎」分頁確認。

Linux 建議直接在「引擎」分頁下載安裝，或由主控派送到運算節點。

## 授權

- Raubot LM 引擎的條款見 `LICENSE-Raubot-LM.txt`。包內每個上游專案的原樣授權檔是 `<專案>.LICENSE`（三個專案都是 MIT），內含元件的授權在 `licenses\`，元件清單在 `NOTICE.txt`。
- AMD 函式庫與執行階段各自附授權檔。
- Windows 版引擎附有 Microsoft Visual C++ 執行階段，詳見 `NOTICE-Microsoft.txt`，不需另外安裝。
- NVIDIA 的函式庫（Windows：`cublas64_13.dll`、`cublasLt64_13.dll`；Linux：`libcudart`、`libcublas`、`libcublasLt`）依 NVIDIA CUDA EULA 提供，只供本引擎使用，詳見函式庫包內的 `NOTICE-NVIDIA.txt`。

---

Inference engines used by Raubot LM (Windows x64 and Linux x64). One engine package covers text, vision, drawing, video, speech and transcription: `llama.cpp` (text, vision and speech models), `stable-diffusion.cpp` (images and video) and `whisper.cpp` (transcription). Download them from **Releases**. The easiest way to install them is the Engines tab in Raubot LM (version 0.6.3 or newer).

| System and GPU | Files to download |
|---|---|
| Windows, NVIDIA | `raubot.cpp-cuda-hybrid-…-win-x64.zip` and `vendor-cuda-…-win-x64.zip` (startup and dependency libraries checked) |
| Windows, AMD Radeon RX 6800/6900, 7000 and 9000 series | `raubot.cpp-hip-hybrid-…-win-x64.zip` and `vendor-hip-…-win-x64.zip` |
| Linux, NVIDIA | `raubot.cpp-cuda-hybrid-…-linux-x64.zip` and `vendor-cuda-…-linux-x64.zip` |
| Linux, AMD | `raubot.cpp-hip-hybrid-…-linux-x64.zip` and `vendor-hip-…-linux-x64.zip` (WSL is not supported) |

The Linux AMD package contains LGPL components; the corresponding source code is `sources-rocm-sysdeps-10.2.zip` in the same release.

The Windows AMD package also needs `amdhip64_7.dll` and `amd_comgr.dll` from AMD (`rocm_sdk_core` 10.2.0), which are not part of these archives. Raubot LM offers "Download from AMD" when you download the engine and checks that the files match the ones used for the build. For offline installation, put the two files in the engine's folder and in its `sd` subfolder.

On Windows the installed app keeps engines in `%LOCALAPPDATA%\com.raubotlm.desktop\engines\` (create it if needed). Unzip an engine package into `engines\raubot.cpp\<version>\` (the part of the file name after `raubot.cpp-` and before `-win-x64`). Unzip the library package into `engines\vendor\hip-10.2\` (AMD) or `engines\vendor\cuda-13.3\` (NVIDIA). Restart Raubot LM and check the Engines tab. On Linux, install from the Engines tab or send the engine to a worker from the controller.

The Raubot LM engine terms are in `LICENSE-Raubot-LM.txt` (in Chinese). Each upstream project's license is included unmodified as `<project>.LICENSE` (all three are MIT); licenses of bundled components are in `licenses\` and the component list is `NOTICE.txt`. AMD libraries carry their own licenses. The Windows engines include the Microsoft Visual C++ runtime files (see `NOTICE-Microsoft.txt`). The NVIDIA libraries (Windows: `cublas64_13.dll`, `cublasLt64_13.dll`; Linux: `libcudart`, `libcublas`, `libcublasLt`) are provided under the NVIDIA CUDA EULA for use by this engine only; they are not covered by the license of this project.
