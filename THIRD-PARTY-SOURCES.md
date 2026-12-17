# 第三方开源源码资料

响集应用源码保持私有。这里公开的是安装包内第三方组件所需的许可和源码资料。

## FFmpeg

安装包使用 FFmpeg n8.1.4-41-gffe6cbcbb3-20261216 Windows x64 LGPL shared 构建。

- FFmpeg 源码：`ffmpeg-corresponding-source.tar.gz`，固定提交 `ffe6cbcbb34c2e352d18ca16b998e4887354a418`。
- 构建脚本、补丁和依赖获取规则：`ffmpeg-build-recipes.tar.gz`，固定提交 `0b392d468c422feddf541738819e53fcc5a857c4`。
- 上游依赖源码缓存：`ffmpeg-source-cache.zip.001`、`.002`、`.003`。这是同次上游构建的 `download-cache` 工件；保留完整缓存，避免仅给出容易失效的依赖链接。
- 构建参数与版本：安装目录的 `resources/licenses/FFmpeg-build.txt`。
- 许可证：安装目录的 `resources/licenses/FFmpeg-LGPL-3.txt` 及各源码中的许可证。

缓存源自上游工作流 `49792934573` 的工件 `16996379649`。原始 ZIP 的 SHA-256：

```text
af1cd858af12238106cb54b9b7030ae742fcd284d50ba83235c5dc55a86cae26
```

### 合并大文件分卷

把三个分卷下载到同一个文件夹。Windows PowerShell 中运行下面的命令，只创建合并文件，不删除分卷：

```powershell
$output = [IO.File]::Open('ffmpeg-source-cache.zip', [IO.FileMode]::CreateNew)
try {
  foreach ($name in @('ffmpeg-source-cache.zip.001','ffmpeg-source-cache.zip.002','ffmpeg-source-cache.zip.003')) {
    $inputFile = [IO.File]::OpenRead((Join-Path $PWD $name))
    try { $inputFile.CopyTo($output) } finally { $inputFile.Dispose() }
  }
} finally { $output.Dispose() }
Get-FileHash .\ffmpeg-source-cache.zip -Algorithm SHA256
```

确认哈希一致后解压 ZIP，再解开其中的缓存归档，将 `.cache/downloads` 放回构建脚本规定的位置。参考上游 README，目标 `win64`，变体 `lgpl-shared`，附加版本 `8.1`。本资料旨在保留对应源和上游构建配方，不保证在不同宿主环境中生成逐字节相同的二进制。

## 其他组件

Electron/Chromium 许可证随程序放在安装目录；ONNX Runtime、React、Phosphor、音频模型等声明位于 `resources/licenses/THIRD-PARTY-NOTICES.txt`、`ONNXRuntime-*` 与 `resources/models`。各组件继续按照原许可证授权。YAMNet 权重为 Apache-2.0，AudioSet 类别名称/ID 使用 CC BY-SA 4.0。
