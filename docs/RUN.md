# 运行命令

- 项目：WeNet（端到端语音识别）
- 生成时间：2026-09-08
- 运行方式：直接运行（`uv` + 可编辑安装；官方未提供根目录 docker-compose）
- 硬件评估：**满足**
  - 官方文档在 Tesla T4（16GB）上做过 CLI 推理实测；本机 RTX 4080 16GB，剩余显存约 12GB，足够 paraformer / wenetspeech / whisper-turbo 单模型推理
  - 当前已有进程占卡约 3.6GB；同开多个 GPU 模型易顶满，`start.ps1` 多选占卡时会二次确认
  - 本机内存约 32GB、磁盘 E: 剩余约 400GB+，足够依赖与模型缓存
  - **不在本次范围**：完整训练（deepspeed / 大数据集 / 多卡）与 C++ runtime 编译；仅跑通 Python CLI 推理

## 环境准备

```powershell
# 建议在仓库根目录执行；使用 PowerShell 7
cd E:\AI\local-voice\wenet
$env:Path = "E:\Programs\ffmpeg-master-latest-win64-gpl\bin;$env:Path"

# 国内：PyPI 走清华；HF 若用到则走镜像（WeNet 预训练权重实际走 ModelScope）
$env:UV_INDEX_URL = 'https://pypi.tuna.tsinghua.edu.cn/simple'
$env:HF_ENDPOINT = 'https://hf-mirror.com'

# Python 3.10（与 README 训练环境一致；勿用系统 3.14）
uv venv --python 3.10.11
.\.venv\Scripts\Activate.ps1

# 先装 CUDA 版 torch（uv 对 +cu121 本地版本号易解析失败，用官方 wheel 直链）
uv pip install --python .\.venv\Scripts\python.exe `
  'https://download.pytorch.org/whl/cu121/torch-2.4.0%2Bcu121-cp310-cp310-win_amd64.whl' `
  'https://download.pytorch.org/whl/cu121/torchaudio-2.4.0%2Bcu121-cp310-cp310-win_amd64.whl'

# 推理包依赖（不要整装 requirements.txt：含 deepspeed 等训练向依赖，Windows 易炸）
uv pip install --python .\.venv\Scripts\python.exe -e .
uv pip install --python .\.venv\Scripts\python.exe 'numpy<2'

# 核对 GPU
uv run python -c "import torch; print(torch.__version__, torch.cuda.is_available(), torch.cuda.get_device_name(0))"
```

预训练模型首次运行会自动下载到 `%USERPROFILE%\.wenet\<model>`（来源：ModelScope `wenet/wenet_pretrained_models`）。

## 启动

- 推荐：`pwsh -NoProfile -File .\start.ps1`
- 说明：启动后按提示选择模型做一次样例转写（可单开或同开多个）；默认选 paraformer；不要默认全开
- 等价手动命令：

```powershell
# 中文 Paraformer（推荐）
uv run wenet -m paraformer --device cuda .\test\resources\aishell-BAC009S0724W0121.wav

# WeNetSpeech Conformer
uv run wenet -m wenetspeech --device cuda .\test\resources\aishell-BAC009S0724W0121.wav

# Whisper Large V3 Turbo（多语；英文样例）
uv run wenet -m whisper-large-v3-turbo --device cuda .\test\resources\librispeech-1995-1837-0001.wav
```

注意：CLI 默认 `--device cpu`，有 GPU 时必须显式传 `--device cuda`。  
注意：`test/resources/dataset/*.wav` 只是路径桩（几十字节），请用 `test/resources/*.wav` 真实样例。

## 验证

- `uv run python -c "import torch; assert torch.cuda.is_available()"` 成功
- 上述 `wenet ...` 命令退出码 0，并打印识别文本（aishell 样例为中文短句）
- 无 CUDA OOM / 无静默落到 CPU（可用任务管理器或 `nvidia-smi` 观察推理瞬间显存上升）

## 备注

- 镜像：PyPI=`pypi.tuna.tsinghua.edu.cn`；HF=`hf-mirror.com`（备用）；模型列表/下载=`modelscope.cn`（可达）；`wenet.org.cn` 本机 SSL 失败，CLI 已改走 ModelScope 无需该站
- torch 安装：`uv pip install torch==2.4.0+cu121` 直接解析常失败，改用官方 wheel 直链（见下方命令）；装完后需 `numpy<2`（torch 2.4 + numpy 2.x 会炸）
- ffmpeg：`E:\Programs\ffmpeg-master-latest-win64-gpl\bin`（`start.ps1` 会临时加入 PATH）
- `nvcc` 不在 PATH（CUDA Toolkit 未装或未进 PATH）；推理只用驱动 + torch 轮子，一般不需要 `nvcc`
- 分支：`local-custom`；本文件与 `start.ps1` 为本地运行材料，默认不提交

### torch 直链（已验证）

```powershell
uv pip install --python .\.venv\Scripts\python.exe `
  'https://download.pytorch.org/whl/cu121/torch-2.4.0%2Bcu121-cp310-cp310-win_amd64.whl' `
  'https://download.pytorch.org/whl/cu121/torchaudio-2.4.0%2Bcu121-cp310-cp310-win_amd64.whl'
uv pip install --python .\.venv\Scripts\python.exe 'numpy<2'
```

## 审计备注（2026-09-09）
- 仓库自 `E:\pro3` 迁到 `E:\Pro2` 后，曾修复 `.venv` 内 editable 映射路径。
- `start.ps1` 不再调用 `uv run wenet` / `wenet.exe`（uv trampoline 会报 canonicalize 失败），改为 `.venv\Scripts\python.exe` + `wenet.cli.transcribe:main`。
