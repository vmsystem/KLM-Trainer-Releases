# KLM SEREN 플러그인 for Applio 3.7.2 — v1.56

Applio 3.7.2용 SEREN 플러그인 배포 파일입니다. 이 폴더에는 설치용 ZIP만 있고 소스 저장소는 포함하지 않습니다.

| 항목 | 값 |
| --- | --- |
| 파일 | `KLM_Seren_Applio_Plugin_v1.56.zip` (Git LFS) |
| 버전 | 1.56.0 |
| 크기 | 379,848,892 바이트 |
| SHA-256 | `ba66a04fcf233dfa4e593603399a1ddcfecf2e794b86af77e2409c26a716bb6b` |

## 다운로드

- GitHub (이 폴더, Git LFS): [KLM_Seren_Applio_Plugin_v1.56.zip](https://github.com/vmsystem/KLM-Trainer-Releases/raw/main/KLM_Seren_Applio_Plugin/KLM_Seren_Applio_Plugin_v1.56.zip)
- Hugging Face 미러: [KLM_Seren_Applio_Plugin_v1.56.zip](https://huggingface.co/SeoulStreamingStation/KLM-X-Trainer/resolve/1dc06cd37f54e7815c8fce318e3e347d082f3512/KLM_Seren_Applio_Plugin/KLM_Seren_Applio_Plugin_v1.56.zip?download=true)

받은 뒤 SHA-256을 위 값과 비교하세요. PowerShell 예: `certutil -hashfile KLM_Seren_Applio_Plugin_v1.56.zip SHA256`

## 설치

1. Applio 3.7.2를 실행하고 **Plugins → Plugin Installer**에 ZIP을 끌어다 놓습니다.
   ZIP 안의 폴더는 `SEREN`이며 `tabs\plugins\installed\SEREN`에 설치됩니다.
   설치 후 Applio가 플러그인 목록을 고치면서 한 번 더 자동으로 재시작할 수 있습니다. 정상 동작입니다.
2. 자세한 사용법은 ZIP 안의 `SEREN/README.md`를 참고하세요.

## 동작 요약

- SEREN 모델 변환에는 항상 AURA 0.4 F0를 사용합니다. RVC-V2 등 SEREN이 아닌 모델은 Applio 기본 추론으로 넘기며 AURA를 쓰지 않습니다.
- 32000 / 40000 / 48000 Hz SEREN 학습을 지원합니다. 같은 샘플레이트의 Applio 공식 RVC-V2 사전학습 G/D를 쓸 수 있습니다.
- AURA, LEXA 0.6, KLM_Vela 런타임이 포함되어 있어 KLM Trainer를 따로 설치하지 않아도 됩니다. KLM_Vela는 `runtime/SEREN.Runtime.dll` 안에만 들어 있습니다.
- 이 빌드에는 GPU에서 사전학습 G/D를 불러와 학습할 때 실패하던 문제의 수정이 들어 있습니다.

## 라이선스

ZIP 안의 `SEREN/LICENSES`와 `SEREN/NOTICE.md`를 따릅니다. **KLM_Vela는 비상업적 용도로만** 사용할 수 있습니다.
ZIP에는 음원, 음성 모델, 학습 데이터, 체크포인트가 포함되어 있지 않습니다.
