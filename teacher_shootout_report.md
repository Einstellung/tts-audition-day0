# Day-0 Teacher Shootout Report (`eval_200.jsonl` + 50 merged)

## 1. Measured 2× RTX 4090 Throughput & 220 h Clean (~315 h Raw) ETA

| Teacher | Clips | Audio (s) | GPU Synth (s) | audio-h / GPU-h | Est. 2× 4090 audio-h / wall-h | ETA @ 315 h raw | Peak VRAM (MB) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Qwen3-TTS-12Hz-1.7B-CV (Serena) | 250 | 1304.48 | 691.64 | 1.886 | 3.77 | 83.5 h | 7769.7 |
| VoxCPM2 (Serena ref, 48 kHz) | 250 | 1289.12 | 1427.1 | 0.903 | 1.81 | 174.4 h | 5901.0 |

## 2. Per-Slice Accuracy, Onset, Pacing & Speaker Consistency

| Arm :: Slice | N | Dual CER | Qwen CER | Onset pCER | Exact% | Severe | DurAnom | DualFS | QwenUL | HeadSil std/p90 | cps / wps | CAM++ med/p05 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `qwen3_1p7b :: overall` | 200 | 0.2393 | 0.2536 | 0.0684 | 77.5% | 3 | 1 | 1 | 5 | 5.1 / 90.0 | 4.81 / 2.38 | 0.736 / 0.408 |
| `qwen3_1p7b :: book_zh` | 40 | 0.0071 | 0.0071 | 0.0417 | 82.5% | 0 | 0 | 0 | 1 | 5.7 / 90.0 | 4.86 / - | 0.854 / 0.8 |
| `qwen3_1p7b :: brief_mix:normalized` | 20 | 0.0501 | 0.0501 | 0.0900 | 40.0% | 0 | 0 | 0 | 0 | 5.0 / 90.0 | 5.8 / - | 0.806 / 0.709 |
| `qwen3_1p7b :: brief_mix:raw` | 20 | 0.0863 | 0.1254 | 0.1459 | 5.0% | 0 | 0 | 0 | 0 | 5.0 / 90.0 | 5.3 / - | 0.821 / 0.712 |
| `qwen3_1p7b :: conv_zh` | 50 | 0.0104 | 0.0115 | 0.0426 | 94.0% | 0 | 0 | 0 | 0 | 4.5 / 90.0 | 5.59 / - | 0.739 / 0.607 |
| `qwen3_1p7b :: en` | 20 | 0.0000 | 0.0013 | 0.0167 | 100.0% | 0 | 0 | 0 | 0 | 5.9 / 90.0 | - / 2.57 | 0.639 / 0.498 |
| `qwen3_1p7b :: ultra_short` | 50 | 0.8867 | 0.9267 | 0.0967 | 92.0% | 3 | 1 | 1 | 4 | 4.7 / 90.0 | 3.24 / 1.63 | 0.516 / 0.297 |
| `qwen3_1p7b_merge :: overall` | 50 | 0.0068 | 0.0090 | 0.0630 | 92.0% | 0 | 0 | 0 | 0 | 4.4 / 90.0 | 5.15 / 2.8 | 0.743 / 0.586 |
| `qwen3_1p7b_merge :: ultra_short` | 50 | 0.0068 | 0.0090 | 0.0630 | 92.0% | 0 | 0 | 0 | 0 | 4.4 / 90.0 | 5.15 / 2.8 | 0.743 / 0.586 |
| `voxcpm2 :: overall` | 200 | 0.0349 | 0.0472 | 0.0531 | 80.0% | 3 | 1 | 1 | 4 | 8.3 / 70.0 | 4.8 / 2.7 | 0.757 / 0.399 |
| `voxcpm2 :: book_zh` | 40 | 0.0026 | 0.0031 | 0.0100 | 90.0% | 0 | 0 | 0 | 0 | 5.5 / 60.0 | 4.7 / - | 0.828 / 0.758 |
| `voxcpm2 :: brief_mix:normalized` | 20 | 0.0443 | 0.0443 | 0.0446 | 45.0% | 0 | 0 | 0 | 0 | 6.6 / 61.0 | 5.64 / - | 0.793 / 0.718 |
| `voxcpm2 :: brief_mix:raw` | 20 | 0.1295 | 0.1474 | 0.1979 | 0.0% | 0 | 0 | 1 | 1 | 7.4 / 70.0 | 5.29 / - | 0.81 / 0.701 |
| `voxcpm2 :: conv_zh` | 50 | 0.0011 | 0.0023 | 0.0108 | 98.0% | 0 | 0 | 0 | 0 | 6.4 / 60.0 | 5.37 / - | 0.775 / 0.694 |
| `voxcpm2 :: en` | 20 | 0.0000 | 0.0012 | 0.0417 | 100.0% | 0 | 0 | 0 | 0 | 7.9 / 70.0 | - / 2.86 | 0.562 / 0.476 |
| `voxcpm2 :: ultra_short` | 50 | 0.0667 | 0.1067 | 0.0800 | 92.0% | 3 | 1 | 0 | 3 | 10.7 / 70.0 | 3.65 / 2.06 | 0.531 / 0.273 |
| `voxcpm2_merge :: overall` | 50 | 0.0054 | 0.0067 | 0.0400 | 94.0% | 0 | 1 | 0 | 0 | 6.1 / 60.0 | 5.17 / 3.46 | 0.796 / 0.571 |
| `voxcpm2_merge :: ultra_short` | 50 | 0.0054 | 0.0067 | 0.0400 | 94.0% | 0 | 1 | 0 | 0 | 6.1 / 60.0 | 5.17 / 3.46 | 0.796 / 0.571 |

## 3. Hardest Disagreements / Failures (Dual CER ≥ 0.15 or DurAnom or DualFS)

### `qwen3_1p7b` (10 flagged)
- `bm_04_norm` (brief_mix, 9.28s, dual_cer=0.2609): ref=`团队把 cuda kernel 优化了一轮，R T X 四千零九十的显存占用从二十四 G B 降到了十八点五 G B。` | qwen=`团队把 CUDA Kernel 优化了一轮，RTX 4090 的显存占用从 24GB 降到了 18.5GB。` | whisper=`团队把Koda Karno优化了一轮RTX4090的显存占用从24GB降到了18.5GB`
- `us_08` (ultra_short, 0.48s, dual_cer=1.0): ref=`咳，` | qwen=`嗯。` | whisper=`うん。`
- `bm_11_raw` (brief_mix, 6.16s, dual_cer=0.2353): ref=`请在 LaTeX 模板中引用 Zhang et al. 的公式，注意 α 和 β 的下标格式。` | qwen=`请在 LaTeX 模板中引用 John Adel 的公式。注意 alpha 和 beta 的下标格式。` | whisper=`请在Lex模板中引用John Edel的公式注意α和β的下标格式`
- `bm_02_raw` (brief_mix, 8.88s, dual_cer=0.2105): ref=`这篇 arXiv:2508.01234 论文提出了一种新的 MoE 架构，参数量只有 1.7B。` | qwen=`这篇 i x e i e r 八零八点零一二三四论文提出了一种新的 N O E 架构，参数量只有一点七 B。` | whisper=`这篇IXCI-1OR808.01234论文提出了一种新的AOE架构参数量只有1.7B`
- `bm_11_norm` (brief_mix, 6.16s, dual_cer=0.2162): ref=`请在 lay tech 模板中引用 Zhang 等人的公式，注意阿尔法和贝塔的下标格式。` | qwen=`请在 LaTeX 模板中引用上等人的公式，注意阿尔法和贝塔的下标格式。` | whisper=`请在Latech模板中引用上等人的公式注意α和β的下标格式`
- `us_06` (ultra_short, 0.8s, dual_cer=2.0): ref=`哦，` | qwen=`Oh.` | whisper=`ああ`
- `us_09` (ultra_short, 13.52s, dual_cer=41.0): ref=`啊，` | qwen=`这家店有美味，招了我加油。发到客户边，带上门是不一样，送不一时，做都会惊讶。那这三股金，金币变金金。` | whisper=`啊,就像这油眉微照喽咋有发的可不便,但桑梦是不扬桑不已始,自都会一间压那,这三姑精,请必遍地精`
- `us_36` (ultra_short, 2.16s, dual_cer=0.3333): ref=`有意思，` | qwen=`咦，有意思。` | whisper=`き、有意思。`
- `cz_49` (conv_zh, 3.6s, dual_cer=0.3846): ref=`我先插好书签，下次打开接着听。` | qwen=`我先查好赎钱匣子，打开，接着听。` | whisper=`我先查好赎钱,匣子打开,接着听。`
- `bm_15_raw` (brief_mix, 9.04s, dual_cer=0.3455): ref=`GitHub 仓库 https://github.com/OpenMOSS/MOSS-TTS-Nano 提供了完整的 ONNX 导出脚本。` | qwen=`GitHub仓前命给仓库啊，仓库UPMOS MOS MOS TTS Nano提供了完整的ONX导出脚本。` | whisper=`gethub 仓前命运 仓库 仓库upmos ttsnano 提供了完整的onagats 导出脚本`

### `qwen3_1p7b_merge` (1 flagged)
- `us_41` (ultra_short, 2.24s, dual_cer=0.1538): ref=`Hi，今天想接着读哪一本书呢？` | qwen=`嗨，今天想接着读哪一本书呢？` | whisper=`嗨,今天想接着读哪一本书呢?`

### `voxcpm2` (12 flagged)
- `us_07` (ultra_short, 0.64s, dual_cer=1.0): ref=`哎，` | qwen=`啊。` | whisper=`ああ`
- `bm_02_raw` (brief_mix, 9.6s, dual_cer=0.3333): ref=`这篇 arXiv:2508.01234 论文提出了一种新的 MoE 架构，参数量只有 1.7B。` | qwen=`这篇 All-Cortin 两五零八点零一二三四论文提出了一种新的 MoE 架构，参数量只有一点七 B。` | whisper=`这篇All Couthing 两五金八点零一二三四论文提出了一种新的猫一架构,参数量只有1.7币。`
- `bm_10_raw` (brief_mix, 8.96s, dual_cer=0.1562): ref=`IEEE 会议上的研究表明，RAG 系统在长文档召回率上提升约 18%–25%。` | qwen=`IChP一会议上的研究表明，RAG系统在长文档召回率上提升约百分之十八，助涨百分之二十五。` | whisper=`RHP1会议上的研究表明,RG系统在长文档召回率上提升约18%-25%,`
- `bm_06_norm` (brief_mix, 5.92s, dual_cer=0.1818): ref=`根据 nasa 二〇二五年六月的报告，温度波动控制在正负一点二摄氏度以内。` | qwen=`根据 NASA 上次五年六月的报告，温度波动控制在正负 1.2 摄氏度以内。` | whisper=`根据NASA CHOUNS 5年6月的报告,温度波动控制在正负1.2摄氏度以内。`
- `us_04` (ultra_short, 0.8s, dual_cer=1.0): ref=`是，` | qwen=`是啊。` | whisper=`是啊`
- `us_08` (ultra_short, 0.64s, dual_cer=1.0): ref=`咳，` | qwen=`可。` | whisper=`you`
- `us_10` (ultra_short, 1.6s, dual_cer=0.0): ref=`看，` | qwen=`看。` | whisper=`看`
- `us_36` (ultra_short, 2.88s, dual_cer=0.3333): ref=`有意思，` | qwen=`有意思，哦。` | whisper=`有意思哦`
- `bm_03_raw` (brief_mix, 8.32s, dual_cer=0.2439): ref=`Apple Silicon 上的 CoreML 推理在 M4 芯片上达到了 42.5MB/s 的吞吐量。` | qwen=`Apple Silicon 上的 Core ML 推理在 M4 芯片上达到了每秒四十二点五达姆达的吞吐量。` | whisper=`Apple Silicon上的CoreML推理在M4芯片上达到了Made New 42.5代目大的吞吐量`
- `bm_11_raw` (brief_mix, 6.72s, dual_cer=0.4865): ref=`请在 LaTeX 模板中引用 Zhang et al. 的公式，注意 α 和 β 的下标格式。` | qwen=`请在 low tech 模板中引用张该涛的公式，注意 alpha 和 beta 的下标格式。` | whisper=`请在Lotec模板中引用张该套的公式。注意Alpha和Beta的下标格式。`
- `bm_15_raw` (brief_mix, 16.32s, dual_cer=0.2909): ref=`GitHub 仓库 https://github.com/OpenMOSS/MOSS-TTS-Nano 提供了完整的 ONNX 导出脚本。` | qwen=`GitHub仓库 https slash slash ttpub dot com slash openmoss slash mos tts nano 提供了完整的 ONNX 导出脚本。` | whisper=`GitHub仓库https//ttppab.com slash openmoss slash mos tts nano提供了完整的onnx导出脚本。`
- `bm_11_norm` (brief_mix, 6.4s, dual_cer=0.2162): ref=`请在 lay tech 模板中引用 Zhang 等人的公式，注意阿尔法和贝塔的下标格式。` | qwen=`请在 LaTeX 模板中引用张等人的公式，注意阿尔法和贝塔的下标格式。` | whisper=`请在Latech模板中引用帐等人的公式注意α和β的下标格式`

### `voxcpm2_merge` (2 flagged)
- `us_11` (ultra_short, 6.72s, dual_cer=0.0): ref=`听，这段话的语气其实带着一点反讽。` | qwen=`听这段话的语气，其实带着一点反讽。` | whisper=`听这段话的语气其实带着一点反讽`
- `us_41` (ultra_short, 3.04s, dual_cer=0.1538): ref=`Hi，今天想接着读哪一本书呢？` | qwen=`嗨，今天想接着读哪一本书呢？` | whisper=`嗨,今天想接着读哪一本书呢?`
