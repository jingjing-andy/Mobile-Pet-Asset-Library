# Mobile-Pet-Asset-Library
手机宠物资产库、各类3D模型、皮肤、大模型等
# 模型上传说明（给 GitHub Release 用）

全部来自 k2-fsa/sherpa-onnx 官方 `asr-models` 发布页，未改模型权重。只有一个是我们自己做的最小化重打包（去掉了用不上的 fp32 副本和测试音频），其余是原样下载。

## 文件清单

| 文件 | 字节 | SHA-256 | 解包后权重 | 定位 |
|---|---|---|---|---|
| `asr-zh-14M-int8.tar.bz2`（推荐默认） | 21299050 | `5c92507242392fa4f48f18005c52028f9e81b171c9153c8242eb7407dd41404f` | 24.13 MB | 14M 参数、WenetSpeech 中文，只留 int8 三件 + tokens，最快最省 |
| `asr-zh-int8-2025-06-30.tar.bz2`（高精度可选） | 132634597 | `5a2832047ea1f97dd0dc595b816c230c4bafad65cfc0341fa57517cadc50afd0` | 154.66 MB | zipformer-large、多中文数据集、字级建模，精度明显更高，体积和延迟也更大 |
| `asr-zh-14M.tar.bz2`（官方原包，备用） | 74004050 | `2cbd71b640d9c37d3784f29367333a4577b0398b62e9deeed418170b081cba8b` | 72.6 MB（含 fp32 与测试音频） | 只在你想要「和上游完全一致」时才用，日常不建议传这个 |
| `asr-small-ctc-zh-int8.tar.bz2`（极省流量，备用） | 21264113 | `b3b309f7ce4a737195fcc6963ea19b0653a7d3401580af5ae0d3e284cbb71f0b` | 19.2 MB | CTC 结构，20MB 档，精度弱于前两个 |

> 14M 官方原包 70MB，但里面有一整套 fp32 权重（39MB 的 encoder 等）和 test_wavs，手机端只用 int8。
> 只保留 `encoder/decoder/joiner` 三个 int8 加 `tokens.txt` 后，压缩包从 70.58MB 降到 20.31MB——这是最该传的那个。

## 126MB 那个的实际账

- 下载 126.49MB（压缩包），解包后权重 154.66MB：`encoder.int8.onnx` 153.68MB 是主体，`decoder.onnx` 4.93MB（fp32）、`joiner.int8.onnx` 0.99MB。
- 模型卡写的是 `converted from yuekai/icefall-asr-multi-zh-hans-zipformer-large`，多中文数据集、字级训练，属于大模型档；14M 那个是 WenetSpeech 单数据集的小模型。
- 代价按经验估：首句加载更久（一百多 MB 的 onnx 初始化），持续解码 CPU 占用与温升都更高，中低端机可能掉到接近实时以下。这些要在真机上量，别拍脑袋。
- 它没有可砍的冗余：包里没有第二套 fp32 权重，`decoder` 是 fp32 但只占 4.9MB，单独量化省不了多少，不值得为 4MB 改结构。

## 上传步骤

1. 仓库必须是 **Public**，私有仓库的 release asset 直链需要登录凭证，App 下载不到。
2. `Releases → Draft a new release`，Tag 固定 `v0.1.0`（不要用 latest，避免链接漂移）。
3. 拖入 `asr-zh-14M-int8.tar.bz2`，需要高精度就再加 `asr-zh-int8-2025-06-30.tar.bz2`。
4. Publish 后直链形如：
   `https://github.com/<owner>/<repo>/releases/download/v0.1.0/asr-zh-14M-int8.tar.bz2`

## 填进代码

`ModelCatalog` 里对应两个条目：

```kotlin
// 默认档
ModelSpec(
    id = "asr-stream-zh",
    title = "流式中文听写（轻量）",
    version = "0.1.0",
    tag = "v0.1.0",
    asset = "asr-zh-14M-int8.tar.bz2",
    sizeBytes = 21299050,
    sha256 = "5c92507242392fa4f48f18005c52028f9e81b171c9153c8242eb7407dd41404f"
)

// 高精度档（可选下载）
ModelSpec(
    id = "asr-stream-zh-large",
    title = "流式中文听写（高精度）",
    version = "0.1.0",
    tag = "v0.1.0",
    asset = "asr-zh-int8-2025-06-30.tar.bz2",
    sizeBytes = 132634597,
    sha256 = "5a2832047ea1f97dd0dc595b816c230c4bafad65cfc0341fa57517cadc50afd0"
)
```

`GitHubRelease.OWNER` / `REPO` 换成你的账号与仓库名，`isRepoReady` 为 true 后才会拼地址。

## 自己复核

PowerShell：`Get-FileHash .\asr-zh-14M-int8.tar.bz2 -Algorithm SHA256`
Linux：`sha256sum asr-zh-14M-int8.tar.bz2`

对不上就别传，App 会判「校验失败」。

## 来源与许可

- 来源：`https://github.com/k2-fsa/sherpa-onnx/releases/tag/asr-models`
- 14M 模型 README 标注 `license: apache-2.0`；126MB 那个 README 未写 license 字段，公开分发前请在模型页与 `yuekai/icefall-asr-multi-zh-hans-zipformer-large` 仓库确认训练数据条款。
- 建议 Release 说明写一句：「Model from k2-fsa/sherpa-onnx, Apache-2.0」，既是署名也便于追溯。
