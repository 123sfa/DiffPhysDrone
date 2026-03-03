# 基于视觉的敏捷飞行训练代码

## 项目概述

本仓库包含我们关于**通过可微分物理学习基于视觉的敏捷飞行**的研究代码，已被[**Nature Machine Intelligence 2025**](https://www.nature.com/articles/s42256-025-01048-0)接受。

[项目网页](https://henryhuyu.github.io/DiffPhysDrone_Web/)已上线。

## 快速演示

### 单智能体飞行
<table>
  <tr>
    <td><img src="./gifs/20ms.gif" alt="GIF 1" width="300"></td>
    <td><img src="./gifs/fpv_dense.gif" alt="GIF 2" width="300"></td>
  </tr>
</table>

### 集群任务
<table>
  <tr>
    <td><img src="./gifs/swap_position.gif" alt="GIF 1" width="300"></td>
    <td><img src="./gifs/main_task.gif" alt="GIF 2" width="300"></td>
  </tr>
</table>

## 环境设置

### Python 环境

代码在以下环境中测试通过：

- **PyTorch**: 2.2.2
- **Python**: 3.11
- **CUDA**: 11.8

代码应兼容其他 PyTorch 和 CUDA 版本。

### 构建 CUDA 操作

要构建 CUDA 操作，请运行以下命令：

```bash
pip install -e src
```

## 训练

要开始训练过程，请使用以下命令：

```bash
# 多智能体训练
python main_cuda.py $(cat configs/multi_agent.args)
# 单智能体训练
python main_cuda.py $(cat configs/single_agent.args)
```

## 评估

您需要从 GitHub 发布页面下载模拟验证代码。要在多智能体设置中评估训练好的模型，请使用以下命令启动模拟器：

```bash
cd <多智能体代码补充路径>
./LinuxNoEditor/Blocks.sh -ResX=896 -ResY=504 -windowed -WinX=512 -WinY=304 -settings=$PWD/settings.json
```

## 引用

如果使用本仓库，请引用我们的工作：
```
@article{zhang2025learning,
  title={Learning vision-based agile flight via differentiable physics},
  author={Zhang, Yuang and Hu, Yu and Song, Yunlong and Zou, Danping and Lin, Weiyao},
  journal={Nature Machine Intelligence},
  pages={1--13},
  year={2025},
  publisher={Nature Publishing Group}
}
```
然后，运行以下命令评估训练好的模型：

```bash
python eval.py --resume <检查点路径> --target_speed 2.5
```