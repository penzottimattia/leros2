# LEROBOT Smoke Test Example

Quick smoke test configs used for recording, training and rollout with the
[penzottimattia/leros2-test](https://huggingface.co/datasets/penzottimattia/leros2-test)
dataset on Hugging Face.

The setup targets a single left arm teleoperated via `/left_cartesian_controller` topics with two RealSense cameras (`front`/`back`, 320x240).

| File | Purpose |
| ---- | ------- |
| `setup.bash` | Exports `ROS_DOMAIN_ID=10`, the `rmw_fastrtps_cpp` implementation and the UDPv4-only Fast DDS profile |
| `fastrtps_profile.xml` | Fast DDS profile forcing UDPv4-only transport for the network (NVIDIA-derived) |
| `config.yaml` | Robot/teleop config for `lerobot-record` (or `leros2-convert`): pose state/action plus two compressed images |
| `rollout_config.yaml` | Same robot mapping for `lerobot-rollout` inference, with `lerobot_rollout_compat: true` on the pose components so scalar features are routed by LeRobot 0.6.1 |
| `train_config.json` | Diffusion policy training config (128 batch, 60k steps, color jitter augmentation) matching the recorded dataset |

## Usage

```shell
source examples/lerobot/setup.bash

# record episodes with lerobot-record using the example robot/teleop mapping
lerobot-record --config-path=examples/lerobot/config.yaml --dataset.repo_id=<your>/leros2-test

# train a policy on the recorded dataset
lerobot-train --config-path=examples/lerobot/train_config.json \
    --dataset.repo_id=<your>/leros2-test \
    --policy.path=<your>/leros2-test-policy

# run inference against the live robot
lerobot-rollout --config-path=examples/lerobot/rollout_config.yaml \
    --strategy.type=base \
    --policy.path=<your>/leros2-test-policy \
    --task="test"
```
