# 剪映预合成 MP4 恢复操作手册

记录日期：2026-12-06  
环境：Windows、PowerShell、Python 3.12、FFmpeg  
适用案例：剪映工程 Resources/combination 中无法由普通播放器识别的预合成视频。

## 1. 本次处理结果

本次文件的异常来自 BDVE 分段 XOR 编码。恢复编码后，原有 MP4 索引和音视频数据能够正常读取；随后使用 FFmpeg 复制流重新封装，得到标准 MP4。

| 项目 | 实际结果 |
| --- | --- |
| 输入文件 | 36CB9E4E-DF23-497f-91A9-3DCA757461C1_video.mp4 |
| 输入大小 | 347,084,799 字节 |
| 输出文件 | 36CB9E4E-DF23-497f-91A9-3DCA757461C1_修复.mp4 |
| 输出大小 | 347,304,927 字节 |
| 时长 | 约 472.81 秒，即 7 分 52.81 秒 |
| 视频 | H.264 Main、1920×1080、30 fps、yuv420p |
| 视频帧数 | 14,184 |
| 音频 | AAC LC、44,100 Hz、双声道 |
| 处理方式 | 分段 XOR 恢复，再无损重新封装 |
| 完整解码检查 | FFmpeg 退出码 0，错误日志 0 字节 |

原文件未覆盖。没有调整剪映时间线、修改工程 JSON 或重新压缩音视频。全程解码检查确认没有解码器报告的错误；本次没有另做人工全片观看或音画同步测量。

实际路径：

~~~text
输入：
D:\JianyingPro Drafts\12月6日\Resources\combination\36CB9E4E-DF23-497f-91A9-3DCA757461C1_video.mp4

输出：
D:\Downloads\daliy_miscellaneous\36CB9E4E-DF23-497f-91A9-3DCA757461C1_修复.mp4
~~~

本手册仅记录操作和参数，不包含视频内容。

## 2. 准备工具

先在 PowerShell 检查：

~~~powershell
python --version
Get-Command ffmpeg,ffprobe -ErrorAction SilentlyContinue
~~~

本次机器没有可直接调用的 ffmpeg、ffprobe；因此把 imageio-ffmpeg 下载到工作目录，没有进行系统级安装。

~~~powershell
$work = 'D:\Downloads\daliy_miscellaneous'
$toolDir = Join-Path $work 'video_repair_tools'

python -m pip install --target $toolDir imageio-ffmpeg --disable-pip-version-check
if ($LASTEXITCODE -ne 0) { throw '工具安装失败' }

$env:PYTHONPATH = $toolDir
$ffmpeg = (python -c "import imageio_ffmpeg; print(imageio_ffmpeg.get_ffmpeg_exe())").Trim()
if ($LASTEXITCODE -ne 0) { throw '未找到 FFmpeg' }

& $ffmpeg -version
~~~

本次下载的是 imageio-ffmpeg 0.8.2，其附带 FFmpeg 可执行文件名为：

~~~text
ffmpeg-win-x86_64-v9.0.2.exe
~~~

复现时以实际查询结果为准，不要写死可执行文件版本。若已有 FFmpeg，可直接设置：

~~~powershell
$ffmpeg = (Get-Command ffmpeg -ErrorAction Stop).Source
~~~

后面的 PowerShell 命令应在同一个会话执行。此案例的 Python 恢复脚本会读入整个文件，建议预留至少 2 GB 可用内存；输入、临时副本、最终输出并存时，应预留约 1.1 GB 磁盘空间，另加工具空间。

## 3. 诊断：确认文件存在，检查头尾与 MP4 结构

### 3.1 确认原始大小

~~~powershell
$source = 'D:\JianyingPro Drafts\12月6日\Resources\combination\36CB9E4E-DF23-497f-91A9-3DCA757461C1_video.mp4'
Get-Item -LiteralPath $source | Select-Object FullName,Length,LastWriteTime
~~~

本次读取到 347,084,799 字节。

### 3.2 文件头与尾部特征

本次文件前 12 字节为：

~~~text
EB EB EB CB 8D 9F 92 9B 82 98 84 86
~~~

与 0xEB 异或后为：

~~~text
00 00 00 20 66 74 79 70 69 73 6F 6D
            f  t  y  p  i  s  o  m
~~~

这揭示了一个大小为 32 字节的 ftyp box。原文件尾部还保留可读的 bdve、crpt、size 标记，总长 68 字节。

通过初步 XOR 检查识别出的顶层结构：

| 偏移，十进制 | Box | 大小，字节 |
| --- | --- | --- |
| 0 | ftyp | 32 |
| 32 | free | 8 |
| 40 | mdat | 346,789,531 |
| 346,789,571 | moov | 295,160 |
| 347,084,731 | bdve 尾部 | 68 |

这些特征支持“编码过的剪映缓存”这一判断。文件扩展名为 .mp4 并不保证里面的字节已经是标准 MP4。

### 3.3 本次未成功的尝试及判断依据

先尝试对除尾部之外的全部字节进行 XOR 0xEB。这样能够识别 ftyp、mdat、moov，但部分索引表仍不正确。

FFmpeg 当时仅识别出异常的视频流参数，最终报告：

~~~text
Output file is empty, nothing was encoded
frame=0
~~~

这一步的 FFmpeg 退出码仍为 0，因此仅凭退出码不能宣布恢复成功。必须同时检查实际帧数、音轨、输出大小和完整解码结果。

进一步检查发现，原文件有些区间已经是明文。对全文件做 XOR 会破坏这些区间。全文件 XOR 生成的候选副本最终被删除，没有作为成品保留。

## 4. 确定分段 XOR 参数

### 4.1 本次确认的参数

| 参数 | 值 |
| --- | --- |
| cryptor_type | 1 |
| version | 3 |
| key | 0xEB，即 235 |
| step | 828,225 字节 |
| length | 667,454 字节 |
| 每周期保留明文的长度 | 160,771 字节 |
| BDVE 尾部长度 | 68 字节 |

对文件有效负载中偏移 p 的处理规则为：

~~~text
若 p % 828225 < 667454：
    restored[p] = original[p] XOR 0xEB
否则：
    restored[p] = original[p]
~~~

最后 68 字节是本案例的 BDVE 尾部，输出标准 MP4 时去除。

这些参数属于本次样本，不应直接套用到其他视频。下方脚本会先核对文件中的参数摘要；不匹配就停止。

### 4.2 参数如何推导与确认

在 moov 内，结合已知索引表结构定位到两个相邻切换边界：

~~~text
编码区结束、明文区开始 A = 346865504
下一编码区开始         B = 347026275
明文区间长度       B - A = 160771
~~~

这里使用从 0 开始的字节偏移，区间为左闭右开。

在已知“每周期从偏移余数 0 开始编码”的模型下：

~~~text
B % step == 0
length = step - (B - A)
~~~

枚举不超过 5,000,000、且大于 160,771 的 B 的约数，再核对尾部保存的参数摘要，得到：

~~~text
step   = 828225
length = 667454
key    = 235
~~~

摘要计算方式：

~~~text
SHA256(step 的 4 字节大端表示
       + length 的 4 字节大端表示
       + key 的单字节表示)
~~~

匹配的摘要为：

~~~text
5f2313cae2ddeb7a1bb1b4cde5f86e35f42748dd62846fa682ad362ea37a248f
~~~

这是编码参数的校验摘要，不是视频内容的完整性摘要。它确认参数与尾部记录一致；媒体是否能正确解码仍需单独验证。

## 5. 恢复有效负载

以下脚本是根据本次成功操作整理的复现版本，带有头尾结构、参数摘要、MP4 顶层结构和防覆盖检查。它只支持本次已确认的参数组合，不包含其他样本的自动参数搜索。

保存为 restore_bdve_case.py，编码为 UTF-8：

~~~python
from pathlib import Path
import hashlib
import struct
import sys

STEP = 828_225
LENGTH = 667_454
KEY = 0xEB
FOOTER_SIZE = 68


def restore(source: Path, destination: Path) -> None:
    if source.resolve() == destination.resolve():
        raise ValueError("输出路径必须与原文件不同")
    if destination.exists():
        raise FileExistsError(f"输出已存在，停止以避免覆盖：{destination}")

    data = source.read_bytes()
    if len(data) < FOOTER_SIZE:
        raise ValueError("文件不足 68 字节")

    footer = data[-FOOTER_SIZE:]
    if footer[:8] != b"\x00\x00\x00\x44bdve":
        raise ValueError("不符合本案例的 68 字节 BDVE 尾部")
    if footer[8:16] != b"\x00\x00\x00\x30crpt":
        raise ValueError("crpt 结构不匹配")
    if footer[56:64] != b"\x00\x00\x00\x0csize":
        raise ValueError("size 结构不匹配")
    if int.from_bytes(footer[64:68], "big") != FOOTER_SIZE:
        raise ValueError("尾部长度记录不匹配")

    cryptor_type = int.from_bytes(footer[16:20], "big")
    version = int.from_bytes(footer[20:24], "big")
    if (cryptor_type, version) != (1, 3):
        raise ValueError(f"不支持的类型/版本：{cryptor_type}/{version}")

    param_bytes = (
        STEP.to_bytes(4, "big")
        + LENGTH.to_bytes(4, "big")
        + bytes([KEY])
    )
    if hashlib.sha256(param_bytes).digest() != footer[24:56]:
        raise ValueError("参数摘要不匹配；此文件不能沿用本案例参数")
    if data[0] != KEY:
        raise ValueError("文件头与预期编码密钥不匹配")

    table = bytes(value ^ KEY for value in range(256))
    payload = bytearray(data[:-FOOTER_SIZE])
    for start in range(0, len(payload), STEP):
        end = min(start + LENGTH, len(payload))
        payload[start:end] = payload[start:end].translate(table)

    position = 0
    boxes = []
    while position + 8 <= len(payload):
        size, kind = struct.unpack_from(">I4s", payload, position)
        header_size = 8
        if size == 1:
            if position + 16 > len(payload):
                raise ValueError("扩展长度 box 被截断")
            size = struct.unpack_from(">Q", payload, position + 8)[0]
            header_size = 16
        elif size == 0:
            size = len(payload) - position

        if size < header_size or position + size > len(payload):
            raise ValueError(f"MP4 box 越界：offset={position}, type={kind!r}")
        boxes.append(kind)
        position += size

    if position != len(payload):
        raise ValueError("MP4 尾部存在未解析字节")
    if not boxes or boxes[0] != b"ftyp":
        raise ValueError("恢复后缺少文件头 ftyp")
    if b"mdat" not in boxes or b"moov" not in boxes:
        raise ValueError("恢复后缺少 mdat 或 moov")

    destination.parent.mkdir(parents=True, exist_ok=True)
    with destination.open("xb") as output:
        output.write(payload)

    print(f"参数校验通过：step={STEP}, length={LENGTH}, key=0x{KEY:02X}")
    print("顶层 boxes：", [kind.decode("ascii") for kind in boxes])
    print(f"已生成：{destination}，{len(payload)} 字节")


if __name__ == "__main__":
    if len(sys.argv) != 3:
        raise SystemExit("用法：python restore_bdve_case.py 输入.mp4 解码副本.mp4")
    restore(Path(sys.argv[1]), Path(sys.argv[2]))
~~~

执行：

~~~powershell
$work = 'D:\Downloads\daliy_miscellaneous'
$source = 'D:\JianyingPro Drafts\12月6日\Resources\combination\36CB9E4E-DF23-497f-91A9-3DCA757461C1_video.mp4'
$tempDir = Join-Path $work 'video_repair_work'
$decoded = Join-Path $tempDir 'decoded_exact.mp4'

python (Join-Path $work 'restore_bdve_case.py') $source $decoded
if ($LASTEXITCODE -ne 0) { throw '恢复失败，请停止后续步骤' }
~~~

本案例恢复出的有效负载应为 347,084,731 字节，顶层 boxes 为 ftyp、free、mdat、moov。此时只完成字节恢复和顶层结构检查，还需验证内部音视频流。

## 6. 无损重新封装为标准 MP4

~~~powershell
$final = Join-Path $work '36CB9E4E-DF23-497f-91A9-3DCA757461C1_修复.mp4'

& $ffmpeg -hide_banner -nostdin -i $decoded -map 0 -c copy -movflags +faststart -n $final
if ($LASTEXITCODE -ne 0) { throw '重新封装失败' }
~~~

参数说明：

| 参数 | 用途 |
| --- | --- |
| -map 0 | 保留输入中的全部流；本案例为一个视频流和一个音频流 |
| -c copy | 复制压缩后的音视频数据，不重新编码 |
| -movflags +faststart | 把 moov 放到前部，便于渐进式读取 |
| -n | 若目标文件已存在就拒绝覆盖 |

本次日志正确识别到 H.264 和 AAC 两条流，复制了 14,184 帧。最终文件比原文件略大，是重新封装导致的容器结构变化，不能据此判断发生了重新压缩。

实际操作中曾用同名结果覆盖本次生成的空候选文件；本手册统一使用 -n 防止误覆盖。若目标文件已经存在，应另选新文件名。

## 7. 完整解码验证

对最终输出的全部视频和音频进行解码，输出丢弃，只保留错误日志：

~~~powershell
$errorLog = Join-Path $tempDir 'validation_errors.log'

& $ffmpeg -hide_banner -nostdin -v error -xerror -i $final -map 0:v:0 -map 0:a:0 -f null - 2> $errorLog
$decodeExitCode = $LASTEXITCODE
Write-Output "DecodeExitCode=$decodeExitCode"

$logSize = (Get-Item -LiteralPath $errorLog).Length
Write-Output "ErrorLogBytes=$logSize"

if ($decodeExitCode -ne 0 -or $logSize -ne 0) {
    throw '完整解码验证未通过，请保留日志继续排查'
}
~~~

本次实际结果：

~~~text
DecodeExitCode=0
ErrorLogBytes=0
~~~

完整解码检查必须执行到进程结束。重新封装成功只说明数据可以复制到容器，不能替代解码验证。

验收应同时确认：

1. 输出文件有合理的体积，且不是只有文件头的空 MP4。
2. 时长约 472.81 秒。
3. 同时存在 H.264 视频和 AAC 音频。
4. 复制帧数为 14,184，而不是 0。
5. 完整解码退出码为 0，错误日志为空。

如需确认实际观感和音画同步，可在播放器中检查开头、中段和结尾；这属于额外人工验收，不计入本次已完成的检查记录。

### 7.1 手册脚本的复现检查

整理本手册时，额外运行了第 5 节脚本，成功恢复出 347,084,731 字节的副本。随后用 FFmpeg streamhash，在 -c copy 模式下比较恢复副本与先前成品的压缩音视频数据，两条流的 SHA-256 均一致：

~~~text
视频：30bc39356c3aefa391bf1679fbd842133d1b8b26abdf4ca41541e81599723bac
音频：860c54cce6659efb206af3b9882f247274f25ce98f4047bfbe97b8a888041e3e
~~~

本项哈希检查针对压缩流数据，不是整个 MP4 文件的哈希，也不比较容器元数据。整理手册时，原成品在本地已更名为“第一组形策视频.mp4”；本手册保留最初生成名称作为操作记录。验证使用的是当前成品，未改动其内容。

验证副本 manual_verification.mp4 已删除，整理后的 restore_bdve_case.py 保留在 video_repair_work 中。

## 8. 清理与保留

确认最终输出通过验证后，可以删除本次生成的解码中间文件：

~~~powershell
Remove-Item -LiteralPath $decoded
~~~

本次删除了：

~~~text
video_repair_work\decoded_candidate.mp4
video_repair_work\decoded_exact.mp4
~~~

保留了最终修复视频、工具目录、参考源码和验证日志。原始视频与剪映工程没有删除或覆盖。

只删除明确由本次操作创建的临时文件，不对剪映工程目录执行递归删除。

## 9. 适用范围与常见问题

| 情况 | 处理方式 |
| --- | --- |
| 文件头乱码，尾部有 BDVE 标记 | 检查编码类型、版本和参数摘要 |
| 全文件 XOR 后仅部分索引正常 | 检查是否采用周期性分段 XOR |
| FFmpeg 返回 0，但 frame=0 | 仍视为失败，检查流、体积和索引 |
| 本手册脚本提示参数摘要不匹配 | 停止使用固定参数，针对新样本重新定位边界和推导参数 |
| 缺少 BDVE 尾部或文件被截断 | 本案例方法不能直接保证恢复，需另行分析 |
| 完整解码报错 | 保存原文件和日志，继续排查编码范围或真实媒体损坏 |

本次恢复的结论基于这个具体样本。0xEB、828225、667454 和 68 字节尾部均经过本案例验证，不代表所有版本的剪映缓存都使用这些值。

执行环境还曾出现 shell helper 无法启动、Node 进程退出等工具问题；后续切换到可正常启动的命令执行环境继续处理。这些是操作环境故障，与视频字节编码的判断分别记录，复现时不需要刻意触发。

## 10. 参考资料

本次查阅了 [CC-Decrypter 的 decoder.py](https://github.com/xorica27/CC-Decrypter/blob/main/src/cc_decrypter/decoder.py)，用于核对 BDVE 尾部字段、周期 XOR 模型和参数 SHA-256 的计算方式。实际参数由本文件的切换边界推导，并与文件尾部摘要匹配；没有直接运行该项目的安装程序。

FFmpeg 参数可参考 [FFmpeg 命令文档](https://ffmpeg.org/ffmpeg.html) 与 [MOV/MP4 封装选项](https://ffmpeg.org/ffmpeg-formats.html#mov_002c-mp4_002c-ismv)。
