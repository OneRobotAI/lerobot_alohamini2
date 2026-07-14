# AlohaMini — Full Workflow

# AlohaMini——完整的工作流程

> **Prerequisites:** complete [install.md](docs/alohamini/install.md) first.
> 先完成安装文件 install.md 的下载与安装工作。
> **Hardware profiles:** see [profiles.md](docs/alohamini/profiles.md).
> 硬件配置文件：请参阅 profiles.md 文件。

Dual-arm setup — PC (client) + Raspberry Pi (host) on the same LAN.
双臂式配置——客户端计算机与树莓派位于同一局域网内。

---

## 1. System Architecture

## 1. 系统架构

```
┌──────────────────────────────┐        LAN        ┌──────────────────────────────────┐
│         PC (Client)          │ ◄───────────────► │      Raspberry Pi (Host)         │
│                              │                   │                                  │
│  • Leader arms (USB)         │                   │  • Follower arms (USB)           │
│  • teleoperate_bi.py         │                   │  • Base wheels + lift (USB)      │
│  • record_bi.py              │                   │  • Cameras (USB)                 │
│  • Training / Evaluation     │                   │  • alohamini_host.py             │
└──────────────────────────────┘                   └──────────────────────────────────┘
```

Both machines must be on the same LAN with the full environment installed.
这两台机器必须位于同一局域网中，并且安装了完整的环境配置。

---

## 2. Port Configuration

## 2. 端口配置

Plug in one device at a time, then run:
一次只插入一个设备，然后运行程序：

```bash
lerobot-find-port
# or check directly:
ls /dev/ttyACM*
```

**Follower arms** — edit `src/lerobot/robots/alohamini/config_alohamini.py` on the Pi:
追随者手臂——在 Pi 上编辑 src/lerobot/robots/alohamini/config_alohamini.py ：

```python
@dataclass
class AlohaMiniConfig(RobotConfig):
    left_port:  str = "/dev/ttyACM0"   # replace with your left-bus port
    right_port: str = "/dev/ttyACM1"   # replace with your right-bus port
```

**Leader arms** — edit `examples/alohamini/teleoperate_bi.py` on the PC:
领导者的武器——在电脑上编辑 examples/alohamini/teleoperate_bi.py ：

```python
left_arm_config  = SOLeaderConfig(port="/dev/ttyACM2", ...)   # replace
right_arm_config = SOLeaderConfig(port="/dev/ttyACM3", ...)   # replace
```

> Port numbers can change after reconnecting or rebooting. If you purchased a complete AlohaMini, the Pi's follower ports are already fixed via udev rules — no action needed.
> 在重新连接或重启后，端口号可能会发生变化。如果您购买了完整的 AlohaMini 设备，那么 Pi 设备的跟随端口已经通过 udev 规则进行了配置——无需采取任何行动即可。

---

## 3. Camera Configuration

## 3. 相机配置

```bash
lerobot-find-cameras
```

Fill the detected index into `src/lerobot/robots/alohamini/config_alohamini.py`.
将检测到的索引值填入 src/lerobot/robots/alohamini/config_alohamini.py 中。

> Each camera requires its own USB port — do not share a USB hub between multiple cameras.
> 每台摄像头都需要自己的 USB 接口——请不要在不同摄像头之间共享同一个 USB 集线器。

---

## 4. Calibration

## 4. 校准

### Step 1 — Calibrate follower arms (Pi side)

### 步骤 1——校准追随臂（Pi 侧）

SSH into the Pi and run the calibration script for your model: position each joint at its mechanical midpoint → Enter → rotate 90° left → Enter → rotate 90° right → Enter.
通过 SSH 连接到 Pi 设备，然后运行你所使用的模型的校准脚本：将每个关节的位置设定在其机械中点上→输入命令→向左旋转 90 度→再次输入命令→向右旋转 90 度→最后输入命令结束操作。

```bash
# AlohaMini 1 (SO-ARM 5-DoF)
python -m lerobot.robots.alohamini.alohamini_calibrate --robot_model alohamini1

# AlohaMini 2 (AM-ARM 6-DoF)
python -m lerobot.robots.alohamini.alohamini_calibrate --robot_model alohamini2

# AlohaMini 2 Pro (AM-ARM 6-DoF, STS3250)
python -m lerobot.robots.alohamini.alohamini_calibrate --robot_model alohamini2pro
```

Starting the host also checks calibration and will prompt this flow automatically if calibration is missing.
启动主机时还会进行校准检查，如果缺少校准步骤，系统会自动执行该流程。

SO-ARM 5-DoF reference middle position:
SO-ARM 5 自由度参考中间位置：

![Calibration SO-ARM](examples/alohamini/media/mid_position_so100.png)

### Step 2 — Calibrate leader arms (PC side)

### 步骤 2——校准领导权杖（PC 端）

Replace `<Pi_IP>` with your Raspberry Pi's IP address.
将 <Pi_IP> 替换为你的树莓派 IP 地址。

SO-ARM leader (5-DoF):  SO-ARM 领导者（5 自由度）：

```bash
python examples/alohamini/teleoperate_bi.py \
  --robot.remote_ip <Pi_IP> \
  --robot.robot_model alohamini1 \
  --teleop.id so101_leader_bi \
  --teleop.arm_profile so-arm-5dof
```

AM-ARM leader (6-DoF):  AM-ARM 领导者（6 自由度）：

```bash
python examples/alohamini/teleoperate_bi.py \
  --robot.remote_ip <Pi_IP> \
  --robot.robot_model alohamini2 \
  --teleop.id am_leader_bi \
  --teleop.arm_profile am-leader-6dof
```

> Power-cycle both leader and follower arms after calibration for changes to take effect.
> 在调整生效后，会同时循环处理领导层和追随者阵营的指令，以确保变化的生效。

---

## 5. Teleoperation

## 5. 远程操作

Start the Pi host first, then the PC client (calibration is skipped since it's already done):
首先启动 Pi 主机，然后才是 PC 客户端（由于已经完成了校准工作，因此无需进行校准）：

```bash
# Pi — run the host for your robot:
python -m lerobot.robots.alohamini.alohamini_host --robot_model alohamini1
python -m lerobot.robots.alohamini.alohamini_host --robot_model alohamini2
python -m lerobot.robots.alohamini.alohamini_host --robot_model alohamini2pro

# PC — run the client for your leader arm:
python examples/alohamini/teleoperate_bi.py \
  --robot.remote_ip <Pi_IP> \
  --robot.robot_model alohamini1 \
  --teleop.id so101_leader_bi \
  --teleop.arm_profile so-arm-5dof

python examples/alohamini/teleoperate_bi.py \
  --robot.remote_ip <Pi_IP> \
  --robot.robot_model alohamini2 \
  --teleop.id am_leader_bi \
  --teleop.arm_profile am-leader-6dof
```

---

## 6. Dataset Recording

## 6. 数据集记录

> Make sure the Pi host is already running (§5) before recording.
> 在录制之前，请确保 Pi 主机已经启动完毕（参见第 5 步）。
> `--teleop.arm_profile` here refers to your **leader arm** hardware, not the follower robot.
> --teleop.arm_profile 这里的"你领导的手臂硬件"指的是你的领导机器人设备，而不是跟随机器人。
> `--robot.robot_model` must match the model running on the Pi host.
> --robot.robot_model 必须与在 Pi 主机上运行的模型相匹配。
> Replace `<Pi_IP>` with your Raspberry Pi's IP address.
> 请将 <Pi_IP> 替换为你的 Raspberry Pi 的 IP 地址。
> `record_bi.py` prints the local dataset path and uploads to Hugging Face Hub by default. Add `--dataset.push_to_hub=false` to keep the dataset local only. Add `--dataset.root /path/to/dataset` when you want to store or resume from a specific local directory.
> record_bi.py 默认会打印出本地数据集的路径，并将其上传到 Hugging Face Hub。如果要仅将数据集保留在本地，可以添加 --dataset.push_to_hub=false 。如果想要将数据集存储到特定的本地目录或从中恢复数据，则需要使用 --dataset.root /path/to/dataset 。

### AlohaMini 1 — SO-ARM leader (5-DoF)

### AlohaMini 1——SO-ARM 系列产品中的领导者型号（5 自由度）

Create new dataset:  创建新的数据集：

```bash
python examples/alohamini/record_bi.py \
  --dataset.repo_id $HF_USER/so100_bi_test \
  --dataset.num_episodes 1 \
  --dataset.fps 30 \
  --dataset.episode_time_s 45 \
  --dataset.reset_time_s 8 \
  --dataset.single_task "pickup1" \
  --robot.remote_ip <Pi_IP> \
  --robot.robot_model alohamini1 \
  --teleop.id so101_leader_bi \
  --teleop.arm_profile so-arm-5dof
```

Resume existing dataset (add `--resume`):
恢复现有数据集（添加 --resume ）：

```bash
python examples/alohamini/record_bi.py \
  --dataset.repo_id $HF_USER/so100_bi_test \
  --dataset.num_episodes 1 \
  --dataset.fps 30 \
  --dataset.episode_time_s 45 \
  --dataset.reset_time_s 8 \
  --dataset.single_task "pickup1" \
  --robot.remote_ip <Pi_IP> \
  --robot.robot_model alohamini1 \
  --teleop.id so101_leader_bi \
  --teleop.arm_profile so-arm-5dof \
  --resume
```

### AlohaMini 2 / 2 Pro — AM-ARM leader (6-DoF)

### AlohaMini 2 / 2 Pro——AM-ARM 系列产品的领先品牌（6 自由度）

Create new dataset:  创建新的数据集：

```bash
python examples/alohamini/record_bi.py \
  --dataset.repo_id $HF_USER/am2_bi_test \
  --dataset.num_episodes 1 \
  --dataset.fps 30 \
  --dataset.episode_time_s 45 \
  --dataset.reset_time_s 8 \
  --dataset.single_task "pickup1" \
  --robot.remote_ip <Pi_IP> \
  --robot.robot_model alohamini2 \
  --teleop.id am_leader_bi \
  --teleop.arm_profile am-leader-6dof
```

Resume existing dataset (add `--resume`):
恢复现有数据集（添加 --resume ）：

```bash
python examples/alohamini/record_bi.py \
  --dataset.repo_id $HF_USER/am2_bi_test \
  --dataset.num_episodes 1 \
  --dataset.fps 30 \
  --dataset.episode_time_s 45 \
  --dataset.reset_time_s 8 \
  --dataset.single_task "pickup1" \
  --robot.remote_ip <Pi_IP> \
  --robot.robot_model alohamini2 \
  --teleop.id am_leader_bi \
  --teleop.arm_profile am-leader-6dof \
  --resume
```

---

## 7. Dataset Replay

## 7. 数据集重放

```bash
python examples/alohamini/replay_bi.py \
  --dataset.repo_id $HF_USER/am2_bi_test \
  --dataset.episode 0 \
  --robot.remote_ip <Pi_IP> \
  --robot.robot_model alohamini2
```

If the dataset is not under `$HF_LEROBOT_HOME/$HF_USER/am2_bi_test`, add `--dataset.root /path/to/am2_bi_test`.
如果数据集不属于 $HF_LEROBOT_HOME/$HF_USER/am2_bi_test 范围，请添加 --dataset.root /path/to/am2_bi_test 。

---

## 8. Dataset Visualization

## 8. 数据集可视化

```bash
lerobot-dataset-viz \
  --repo-id $HF_USER/am2_bi_test \
  --episode-index 0 \
  --display-compressed-images
```

---

## 9. Training

## 9. 培训

### Local training

### 本地培训

```bash
lerobot-train \
  --dataset.repo_id=$HF_USER/am2_bi_test \
  --policy.type=act \
  --output_dir=outputs/train/act_your_dataset1 \
  --job_name=act_your_dataset \
  --policy.device=cuda \
  --wandb.enable=false \
  --policy.repo_id=$HF_USER/act_policy \
  --dataset.video_backend=pyav
```

### No local GPU?

### 没有本地 GPU？

Use any cloud GPU provider (e.g. AutoDL, Lambda Labs, Vast.ai). Set up the environment the same way as local, run the same training command, then copy the checkpoint back to your machine for evaluation.
可以使用任何云 GPU 提供商（如 AutoDL、Lambda Labs、Vast.ai 等）来运行训练任务。设置环境的方式与本地环境相同，执行相同的训练命令，然后将检查点复制回本地机器以便进行评估。

---

## 10. Evaluation

## 10. 评估

Make sure the Pi host is already running (§5), then run inference from the PC.
请确保 Pi 主机已经启动（参见第 5 步），然后从 PC 端开始进行推理操作。

> `--robot.robot_model` must match the model running on the Pi host:
> --robot.robot_model 必须与在 Pi 主机上运行的模型匹配：
> `alohamini1` (SO-ARM 5-DoF, 16-dim state) · `alohamini2` / `alohamini2pro` (AM-ARM 6-DoF, 18-dim state)
> alohamini1 （SO-ARM，5 自由度，16 个维度状态）· alohamini2 / alohamini2pro （AM-ARM，6 自由度，18 个维度状态）

### `evaluate_bi.py` (custom script, N episodes, records to Hub)

### evaluate_bi.py （自定义脚本，共 N 集，数据记录至 Hub）

```bash
python examples/alohamini/evaluate_bi.py \
  --eval.n_episodes 3 \
  --fps 20 \
  --eval.episode_time_s 45 \
  --dataset.single_task "Pick and place task" \
  --policy.path outputs/train/act_your_dataset1/checkpoints/020000/pretrained_model \
  --dataset.repo_id $HF_USER/eval_act_policy \
  --dataset.push_to_hub=true \
  --robot.remote_ip <Pi_IP> \
  --robot.id my_alohamini \
  --robot.robot_model alohamini2
```

---

## 11. Debug

## 11. 调试

See [Debug Command Summary](examples/debug/README.md) for the full list of debugging utilities.
有关所有调试工具的完整列表，请参见"调试命令摘要"部分。
