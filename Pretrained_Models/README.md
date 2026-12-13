# SEREN · KLM Trainer 1.6

SEREN 전용 사전학습 가중치입니다. 새 프로젝트에서는 KLM-AURA Direct와 LEXA-FX8E를 사용합니다. 두 사전학습 모델을 만들 때 사용한 임베더는 LEXA-FX8입니다.

| Sample rate | Epoch | Generator | Discriminator |
| --- | --- | --- | --- |
| 32 kHz | 95 | [G](https://github.com/vmsystem/KLM-Trainer-Releases/releases/download/ptm-seren-v1.6/G_SEREN_32k.pth) | [D](https://github.com/vmsystem/KLM-Trainer-Releases/releases/download/ptm-seren-v1.6/D_SEREN_32k.pth) |
| 40 kHz | 75 | [G](https://github.com/vmsystem/KLM-Trainer-Releases/releases/download/ptm-seren-v1.6/G_SEREN_40k.pth) | [D](https://github.com/vmsystem/KLM-Trainer-Releases/releases/download/ptm-seren-v1.6/D_SEREN_40k.pth) |

Use matching G and D files for each rate. KLM Trainer 1.6 checks their SHA-256 digests after download. RVC-V2 uses its own weights.

[Hugging Face](https://huggingface.co/SeoulStreamingStation/KLM-X-Trainer/tree/main/Pretrained_Models) · [GitHub](https://github.com/vmsystem/KLM-Trainer-Releases/releases/tag/ptm-seren-v1.6)
