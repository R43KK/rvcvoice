# RVC 变声器下载 · Windows 免费一键整合包

RVC（Retrieval-based Voice Conversion）的 Windows 整合包，解压即用，不用自己配 Python 环境和依赖。

**本站是国内镜像站，不是 RVC 官方。** RVC 是开源项目，源码与论文都在 GitHub 上，我们只做 Windows 打包和中文说明。

- 主站：https://rvcvoice.com/
- 当前版本：`v2.3.260718`
- 整合包体积：约 7.8 GB（三选一，不用全下）

---

## 下载

网盘直链（国内直连，不用梯子）：

- 夸克：https://pan.quark.cn/s/053ce18ff95f
- 迅雷：https://pan.xunlei.com/s/VP7CKAcCD487UT2-CwCKuLHHA1?pwd=eqw6

网盘里共四个文件，**先看自己显卡再决定下哪个**，别把三个包全拖下来：

| 文件 | 给谁用 |
|---|---|
| `官方50系显卡版_RVC20260718Nvidia.7z` | RTX 50 系（Blackwell） |
| `官方50系以下版本_RVC20260718Nvidia50x0.7z` | RTX 40/30/20、GTX 16/10 系 |
| `官方AMD_INTEL_CPU版_RVC20260718AMD_Intel.7z` | AMD 显卡、Intel 核显、纯 CPU |
| `官方RVCRealtime插件-Win64VST.zip` | 需要 VST 插件接直播/录音软件 |

选错包的典型症状是启动就报 CUDA 相关错误，不是硬件坏。

---

## 硬件要求（速查）

| 档位 | 能做什么 | 不能做什么 |
|---|---|---|
| 4G 显存（GTX 1650、1050 Ti） | 离线翻唱，一首歌三五分钟 | 实时变声的舒适区、训练 |
| 6G 显存（1660 Ti、2060） | 实时变声 100~150ms，训小数据集 | 训练大模型 |
| 8G 显存（3060 8G、4060） | 实时 60~100ms，训中等数据集 | — |
| 12G 以上（3060 12G、4070） | 训练无压力，实时 40~80ms | — |

注意两件事：

- **RTX 50 系必须用专用包**，Blackwell 架构要 CUDA 12.8 以上才认，用旧包会直接报错
- **AMD 显卡要走 DirectML 脚本**，不能照 N 卡教程一步步走

完整对照（含 GTX 650 Ti、MX450、780M 核显、纯 CPU 的实际判断）：https://rvcvoice.com/hardware.html

---

## 常见报错

按症状找对应的那一篇，别在群里到处问：

| 症状 | 看这篇 |
|---|---|
| 双击 start.bat 黑窗口一闪就没 | https://rvcvoice.com/rvc-crash.html |
| 页面一直转圈、127.0.0.1 打不开 | https://rvcvoice.com/rvc-page-loading.html |
| CUDA out of memory | https://rvcvoice.com/rvc-cuda-out-of-memory.html |
| 提示缺 VCRUNTIME140.dll | https://rvcvoice.com/rvc-dll-missing.html |
| ffmpeg error: Invalid argument | https://rvcvoice.com/rvc-ffmpeg-error.html |
| 模型下拉框是空的 | https://rvcvoice.com/rvc-model-list-empty.html |
| 解压报「磁盘可能已满」 | https://rvcvoice.com/rvc-unzip-error.html |
| 连不上声卡、直播里听不到 | https://rvcvoice.com/rvc-live.html |

其余问题：https://rvcvoice.com/faq.html

---

## 关于音色模型

**这个仓库不提供任何音色模型文件。** 不打包、不分发、不代下第三方 `.pth` / `.index`。

原因很直接：绝大多数音色是从别人的歌声、配音、影视素材里提取的，分发这些权重涉及他人声音权益，容易踩线。想用别人的音色，去对应的开源社区按原作者许可获取。

模型文件放哪、为什么列表是空的、`.pth` 和 `.index` 各是什么，看这一页：
https://rvcvoice.com/models.html

---

## 免责

- 整合包内均为开源组件的打包，未做任何破解或功能阉割
- 请勿用于伪造他人声音、诈骗、绕过平台实名等用途
- 商用前请自行确认所在地区的法律要求
