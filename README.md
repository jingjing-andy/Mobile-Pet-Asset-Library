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


## 来源与许可

- 来源：`https://github.com/k2-fsa/sherpa-onnx/releases/tag/asr-models`
- 14M 模型 README 标注 `license: apache-2.0`；126MB 那个 README 未写 license 字段，公开分发前请在模型页与 `yuekai/icefall-asr-multi-zh-hans-zipformer-large` 仓库确认训练数据条款。
- 建议 Release 说明写一句：「Model from k2-fsa/sherpa-onnx, Apache-2.0」，既是署名也便于追溯。

- **AISHELL-3 语料**：由北京希尔贝壳科技有限公司发布，以 Apache License 2.0 开源
  （OpenSLR SLR93，https://www.openslr.org/93/）。本仓库分发的语音合成模型由该语料的
  174 说话人训练子集训练而来。
- **sherpa-onnx**：推理框架与模型导出脚本为 k2-fsa/sherpa-onnx 项目所有，Apache-2.0
  （https://github.com/k2-fsa/sherpa-onnx）。模型资产发布在
  https://github.com/k2-fsa/sherpa-onnx/releases/tag/tts-models。
- **本仓库的改动**：仅做打包与重命名，未修改模型权重、未重新训练。
- 上游资产包内未附带独立的 LICENSE 文件；本文件中的许可信息依据上游语料与代码仓库的
  许可条款整理。如上游后续补充许可说明，以官方为准。

### 使用限制

1. 任何再分发或商用，须保留本节声明与原始来源链接（Apache-2.0 §4）。
2. 合成语音源自真人录音。将真人声音用于商业配音、代言、对外播报等场景时，需另行评估
   声音人格权相关合规要求（中国《民法典》第 1023 条对自然人声音的保护参照肖像权规定）。
3. 不得使用本资产合成、冒充特定真实人物的言论或身份。

### Licenses

Model assets are unmodified redistributions of open-source models from
k2-fsa/sherpa-onnx (Apache-2.0). The Chinese TTS model is trained on the
AISHELL-3 corpus (Apache-2.0, OpenSLR SLR93). Attribution notices above must
be retained in any redistribution. No warranty is provided.
