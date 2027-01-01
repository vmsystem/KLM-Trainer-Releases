# KLM Trainer 1.68.5

[Windows 설치 파일](https://huggingface.co/SeoulStreamingStation/KLM-X-Trainer/resolve/main/releases/v1.68.5/KLM_Trainer_v_1_68_5.exe?download=true) · [패치](https://github.com/vmsystem/KLM-Trainer-Releases/releases/tag/v1.68.5) · [Colab](https://huggingface.co/SeoulStreamingStation/KLM-X-Trainer/resolve/main/Colab/KLM_Trainer_Colab.ipynb?download=true)

## Windows 1.68.5

### 한국어

- **AURA II 11B R190**을 SEREN과 KLM-X의 새 피치 추출에 적용했습니다. 짧은 발성과 음의 시작·끝에서 주기성과 배음을 함께 살핍니다.
- 일반 파일 추론에서는 음량이 달라질 때 주변 음높이와 배음을 대조해 옥타브가 바뀌는 오류를 줄입니다. 이 보정은 학습용 F0에 덧씌우지 않습니다. 기존 추출 파일은 유지하며, 기존 프로젝트에 데이터를 추가하면 해당 프로젝트의 피치 버전을 따릅니다. 배음이 겹치거나 끝음이 매우 약하면 오차가 남을 수 있습니다.
- **F0 추출의 CUDA Graphs 자동 가속**은 같은 길이와 배치가 반복될 때 동작합니다. AURA II와 RMVPE가 호환되는 NVIDIA GPU에서 일반 연산과 결과를 대조하고, 검증에 성공하면 그래프를 재사용합니다. 조건이 맞지 않으면 일반 추출을 계속합니다. 학습용 CUDA Graphs 스위치와 독립적입니다.
- KLM-X는 44.1 kHz LYRA-GAN을 사용합니다. 이번 공개판은 엔진과 가속 기능을 포함합니다. 파인튜닝에는 호환되는 LYRA-GAN G·D 한 쌍을 직접 지정하세요. 새 사전학습 가중치는 포함하지 않았습니다.
- **기존 KLM-X BigVGAN 프로젝트는 1.68부터 이어서 학습하거나 추론할 수 없습니다.** 기존 작업이 필요하면 업데이트 전에 1.67 설치 폴더와 프로젝트를 별도로 백업하세요. E30 공개 배포를 종료합니다.
- CUDA Graphs는 단일 NVIDIA GPU의 BF16 학습에서 선택할 수 있습니다. 지원하는 배치는 SEREN 2·4·8·16, KLM-X 2·4입니다. 일반 SEREN 학습에서는 Fast Training도 함께 켤 수 있습니다. 캐시를 채운 뒤 남은 VRAM과 배치 모양을 확인합니다. 지원 조건을 충족하지 않으면 일반 연산을 사용합니다.
- 학습과 편집을 저장하고 앱을 종료하세요. 기존 설치에는 앱의 업데이트 기능이나 설치 버전에 맞는 패치 한 개만 사용하세요.

### English

- **AURA II 11B R190** tracks pitch in new SEREN and KLM-X extractions. It checks periodicity and harmonics around brief sounds, note attacks and releases.
- Offline conversion checks nearby pitches and harmonics to reduce octave jumps when the input level changes. This additional check leaves training F0 untouched. Existing features stay in place, and expanding a project retains its original pitch revision. Overlapping voices and weak endings can still be ambiguous.
- **Automatic CUDA Graphs for F0** works with repeated batch shapes on compatible NVIDIA GPUs. AURA II and RMVPE check graph output against an ordinary pass before reuse. Unsupported configurations continue with ordinary extraction. This runs independently of the training CUDA Graphs switch.
- KLM-X uses LYRA-GAN at 44.1 kHz. This release includes the engine and acceleration features. Supply a compatible LYRA-GAN generator and discriminator for fine-tuning. New KLM-X training weights are withheld.
- **KLM-X projects built with BigVGAN cannot resume or run inference in 1.68 or later.** Back up the 1.67 installation and projects before updating if you need them. The E30 public download has been withdrawn.
- CUDA Graphs is optional for single-GPU NVIDIA BF16 runs. Supported batch sizes are 2, 4, 8 and 16 for SEREN and 2 and 4 for KLM-X. On regular SEREN fine-tunes, Fast Training can run alongside CUDA Graphs. Replay depends on matching batches and free VRAM after caching. Unsupported configurations use ordinary execution.
- Save work and close the app. Use the in-app updater or a single patch matching the installed version.

## Colab 1.68.5

**한국어** · 기존 작업을 Drive에 백업하세요. 새 런타임에서 첫 번째 코드 셀을 실행하면 최신 엔진을 확인하고, Drive에 저장된 기본 모델 묶음은 무결성을 확인한 뒤 다시 사용합니다. 기본 추론, 학습, 모니터링을 지원합니다.

**English** · Back up your work to Drive first. In a fresh runtime, the first cell checks for engine updates and reuses the verified model cache on Drive. The notebook supports basic inference, training and monitoring.

## Previous Windows updates · 이전 업데이트

**Windows 1.65.3** adds notifications and optional downloads for [SEREN_32khz_1220 (BETA)](https://huggingface.co/SeoulStreamingStation/KLM-X-Trainer/tree/main/Pretrained_Models/SEREN_32khz_1220%20%28BETA%29) and [SEREN_40Khz_1220 (BETA)](https://huggingface.co/SeoulStreamingStation/KLM-X-Trainer/tree/main/Pretrained_Models/SEREN_40Khz_1220%20%28BETA%29). Both pairs come from epoch 7, step 818,636. Your current default stays selected. Open **Pretrained models**, download a matching pair, then select it under **Training → Fine-tune source**. Use LEXA-FX8E and KLM-AURA Direct. New SEREN training supports VELA II. Older models keep their original input layout.

**한국어** · 두 BETA는 허깅페이스에서 원하는 샘플레이트만 선택해 받습니다. 앱의 사전학습 모델 알림에서 다운로드한 뒤 학습실의 사전학습 모델 목록에서 선택하세요. 새 SEREN 프로젝트는 VELA II를 지원합니다. 기존 기본값과 이미 학습한 모델의 입력 방식은 유지됩니다.

**1.65.1** · LEXA-FX9E remains listed while we investigate reports of volume changes. This public build pauses its download, extraction, training and conversion, including use of installed weights. Existing projects keep their original settings and files. Use LEXA-FX8E for new SEREN projects.

Music Cover now keeps the selected Best checkpoint with the take so a new Best saved during training cannot interrupt an ongoing conversion. The index and the take still have to pass the original file checks.

**한국어** · 음량 변동을 확인하는 동안 공개 버전에서 LEXA-FX9E의 다운로드와 사용을 일시 중단합니다. 이미 설치했어도 선택 및 실행할 수 없습니다. 기존 프로젝트의 파일과 설정은 보존됩니다. 새 SEREN 프로젝트에서는 LEXA-FX8E를 사용하세요.

Music Cover에서 변환을 시작할 때 선택한 Best 가중치를 테이크에 보관합니다. 학습 중 새 Best로 교체돼도 진행 중인 변환은 같은 가중치로 끝납니다.

LEXA-FX9E · Seoul Streaming Station AI Lab · Owner Seung Hyun Han

**1.63.6** · In Training, choose RVC-V2 → FineTune Source → Custom Model to load a separate generator (G) and discriminator (D). Use a compatible pair of 32 kHz HiFi-GAN training checkpoints. Voice exports and index files cannot initialize training. Existing projects resume from their own checkpoints. For a fresh run, keep both source files outside the destination project. SEREN keeps its own pretrained sources. In Colab, enter paths available to the runtime.

Save Best Weights keeps one separate inference export based on metrics from completed epochs. Check the audio before choosing a take. Fast Training controls GPU caching and increases VRAM use. The optional LEXA-FX8E pronunciation monitor shows Korean or Japanese estimates for the input, the generator input and the converted audio.

**한국어** · 학습실에서 RVC-V2 → FineTune Source → Custom Model을 선택하면 32 kHz HiFi-GAN 학습용 G와 D 파일을 따로 지정할 수 있습니다. 이어서 학습할 때는 프로젝트의 기존 체크포인트가 우선입니다. 처음부터 학습하려면 지정할 두 파일을 학습 폴더 밖에 보관하세요. SEREN의 전용 사전학습 모델은 그대로입니다. Colab에서는 런타임에서 접근할 수 있는 경로를 입력하세요.

최적 가중치 저장 기능은 완료된 에포크의 지표에 따라 추론용 후보 한 개를 유지합니다. 실제 음질은 청음으로 확인하세요. Fast Training은 GPU 캐시와 함께 켜져 VRAM 사용량이 늘어납니다. 일반 추론의 LEXA-FX8E 발음 모니터에서는 입력, 생성기 직전, 변환 결과의 한국어 또는 일본어 발음 추정치를 비교할 수 있습니다.

**1.63.5** · Check pitch, vocal intensity and estimated Korean, Japanese and English sound distributions after extraction and quality review. SEREN is now the default, followed by RVC-V2. Music Cover fits the full song in the mixer after STEM.

추출과 품질 검수가 끝나면 음역, 발성 강도와 한국어·일본어·영어 발음 분포를 확인하세요. 발음 분포는 녹음 보강을 위한 추정치입니다. 학습 기본값은 SEREN이며 다음 순서는 RVC-V2입니다. Music Cover는 STEM 후 타임라인에 곡 전체를 표시합니다.

**1.63.2** · Right-click a waveform selection to save just that audio. In Music Cover, SEREN users can right-click a marked pitch jump to apply adaptive correction. The first render is unchanged. Switching songs retains valid voice selections.

뮤직커버와 일반 추론에서 원하는 구간을 드래그하고 우클릭해 저장하세요. 뮤직커버의 지원되는 SEREN 모델은 첫 변환 후 음정 이상 후보를 표시합니다. 표시 또는 원하는 범위를 우클릭해 적응형 보정을 적용할 수 있습니다.

**1.63.1** · Music Cover 믹서와 일반 추론 트랙에서 스페이스바를 누르면 현재 위치에 멈춥니다. 다시 누르면 그 위치부터 이어서 재생합니다. 믹서의 ■ 정지 버튼은 재생 시작점으로 돌아갑니다.

**Music Cover 1.63**에서 화음을 끄거나 자동으로 섞거나 별도 트랙으로 만들 수 있습니다. 확대한 타임라인에서 눈금자를 누른 채 양 끝으로 끌면 앞뒤로 이동합니다.

곡을 바꿔 STEM을 다시 실행할 때 기존 모델 선택을 유지합니다. 피치 튜너에서 큰 폭으로 음정을 바꿀 때 원래 음정이 남는 문제를 수정했습니다. 음정선을 선택하고 선 위를 다시 눌러 편집점을 추가하세요. Bridge를 켜고 이웃한 두 선을 선택하면 끊긴 음정을 잇습니다. 미리듣기와 원곡듣기로 비교한 다음 적용하기를 누르세요. 믹서와 일반 추론 결과에서 표시된 문제 구간만 선택해 보정할 수도 있습니다.

메인 또는 백보컬을 TARGET으로 지정해 편집한 트랙으로 추론할 수 있습니다. [백보컬 분리 모델](https://huggingface.co/becruily/mel-band-roformer-karaoke)은 선택 시 별도 다운로드합니다(약 1.72 GB).

기존 사용자는 업데이트 아이콘에서 설치 버전에 맞는 패치를 받으세요. 편집 내용을 저장하고 앱을 종료한 뒤 기존 설치 폴더에 적용하세요. 1.68.2에서 1.68.5로 업데이트하는 패치는 3,067,408바이트입니다.

[공식 SEREN 사전학습 모델](https://github.com/vmsystem/KLM-Trainer-Releases/releases/tag/ptm-seren-v1.6) · [Applio 3.7.2 플러그인](https://github.com/vmsystem/KLM-Trainer-Releases/releases/tag/plugin-seren-v1.6)

KLM Trainer 1.68.5 includes AURA II 11B R190 and LEXA-FX8E. The internal update version is 1.68.5. KLM_Vela is integrated for non-commercial use only. See the notices for component-specific terms.

Press Space in the Music Cover mixer or on an inference track to pause and resume at the current position. The square Stop button in the mixer returns to the playback start.

Music Cover keeps voice selections when you separate a new song. The pitch tuner now handles octave shifts. You can mix harmonies automatically or place them on a separate track. Drag the zoomed timeline ruler to either edge to scroll. In the pitch tuner, select a pitch line and click it again to add a control point. Use Bridge to connect adjacent lines, compare the preview with the original, then apply your edits. Save your project and close the app before installing a patch.
