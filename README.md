# KLM Trainer 1.65.0

[Windows 설치 파일](https://huggingface.co/SeoulStreamingStation/KLM-X-Trainer/resolve/main/releases/v1.65.0/KLM_Trainer_v_1_65_0.exe?download=true) · [패치](https://github.com/vmsystem/KLM-Trainer-Releases/releases/tag/v1.65.0) · [Colab](https://huggingface.co/SeoulStreamingStation/KLM-X-Trainer/resolve/main/Colab/KLM_Trainer_Colab.ipynb?download=true)

**1.65.0** · [LEXA-FX9E for SEREN](https://huggingface.co/SeoulStreamingStation/LEXA-FX9E) · [GitHub mirror](https://github.com/vmsystem/KLM-Trainer-Releases/releases/download/v1.65.0/LEXA-FX9E.zip)

Select KO, JA or EN when creating a SEREN project and download all three branches in one optional 589.2 MB package. The public build keeps FX8E as the default. Existing projects use their original embedder. Start a separate project to try FX9E with the matching official 32 or 40 kHz initializer, extract all the features again and rebuild the index if needed. Compatibility was checked with a single training step per rate. The model card includes measured gains and limitations. LEXA-FX9E is owned by Seoul Streaming Station AI Lab · Owner Seung Hyun Han.

In Music Cover, select a folder to separate songs in order. Stop the batch or load a finished song from the list under Connect Suno MCP into the mixer.

**한국어** · SEREN 새 프로젝트에서 한국어, 일본어, 영어 중 주 언어를 선택하면 LEXA-FX9E 세 언어 파일을 한 번에 받을 수 있습니다. 기본값은 FX8E이고, 기존 모델은 학습에 쓴 임베더를 유지합니다. 전환할 때는 별도 프로젝트에서 같은 샘플레이트의 공식 32 또는 40 kHz 사전학습 가중치를 선택하고 전체 특징을 다시 추출하세요. 인덱스를 쓰면 새로 만드세요. 주파수별 한 스텝 학습으로 호환성을 확인했습니다. 장기 학습 결과는 추가 검증이 필요합니다. 임베더 소유권은 Seoul Streaming Station AI Lab에 있고 소유자는 Seung Hyun Han입니다.

Music Cover에서 음악 폴더를 지정해 여러 곡을 순서대로 분리할 수 있습니다. 중간에 작업을 멈추거나 Connect Suno MCP 아래 목록에서 완료된 곡을 선택해 믹서로 불러오세요.

**1.63.6** · In Training, choose RVC-V2 → FineTune Source → Custom Model to load a separate generator (G) and discriminator (D). Use a compatible pair of 32 kHz HiFi-GAN training checkpoints. Voice exports and index files cannot initialize training. Existing projects resume from their own checkpoints. For a fresh run, keep both source files outside the destination project. SEREN keeps its own pretrained sources. In Colab, enter paths available to the runtime.

Save Best Weights keeps one separate inference export based on metrics from completed epochs. Check the audio before choosing a take. Fast Training controls GPU caching and increases VRAM use. The optional LEXA-FX8E pronunciation monitor shows Korean or Japanese estimates for the input, the generator input and the converted audio.

**한국어** · 학습실에서 RVC-V2 → FineTune Source → Custom Model을 선택하면 32 kHz HiFi-GAN 학습용 G와 D 파일을 따로 지정할 수 있습니다. 이어서 학습할 때는 프로젝트의 기존 체크포인트가 우선입니다. 처음부터 학습하려면 지정할 두 파일을 학습 폴더 밖에 보관하세요. SEREN의 전용 사전학습 모델은 그대로입니다. Colab에서는 런타임에서 접근할 수 있는 경로를 입력하세요.

최적 가중치 저장 기능은 완료된 에포크의 지표에 따라 추론용 후보 한 개를 유지합니다. 실제 음질은 청음으로 확인하세요. Fast Training은 GPU 캐시와 함께 켜져 VRAM 사용량이 늘어납니다. 일반 추론의 LEXA-FX8E 발음 모니터에서는 입력, 생성기 직전, 변환 결과의 한국어 또는 일본어 발음 추정치를 비교할 수 있습니다.

**1.63.5** · Check pitch, vocal intensity and estimated Korean, Japanese and English sound distributions after extraction and quality review. SEREN is now the default, followed by RVC-V2. KLM-X is unavailable in the public client. Music Cover fits the full song in the mixer after STEM.

추출과 품질 검수가 끝나면 음역, 발성 강도와 한국어·일본어·영어 발음 분포를 확인하세요. 발음 분포는 녹음 보강을 위한 추정치입니다. 학습 기본값은 SEREN이며 다음 순서는 RVC-V2입니다. 공개판에서는 KLM-X 선택이 잠겨 있습니다. Music Cover는 STEM 후 타임라인에 곡 전체를 표시합니다.

**1.63.2** · Right-click a waveform selection to save just that audio. In Music Cover, SEREN users can right-click a marked pitch jump to apply adaptive correction. The first render is unchanged. Switching songs retains valid voice selections.

뮤직커버와 일반 추론에서 원하는 구간을 드래그하고 우클릭해 저장하세요. 뮤직커버의 지원되는 SEREN 모델은 첫 변환 후 음정 이상 후보를 표시합니다. 표시 또는 원하는 범위를 우클릭해 적응형 보정을 적용할 수 있습니다.

**1.63.1** · Music Cover 믹서와 일반 추론 트랙에서 스페이스바를 누르면 현재 위치에 멈춥니다. 다시 누르면 그 위치부터 이어서 재생합니다. 믹서의 ■ 정지 버튼은 재생 시작점으로 돌아갑니다.

**Music Cover 1.63**에서 화음을 끄거나 자동으로 섞거나 별도 트랙으로 만들 수 있습니다. 확대한 타임라인에서 눈금자를 누른 채 양 끝으로 끌면 앞뒤로 이동합니다.

곡을 바꿔 STEM을 다시 실행할 때 기존 모델 선택을 유지합니다. 피치 튜너에서 큰 폭으로 음정을 바꿀 때 원래 음정이 남는 문제를 수정했습니다. 음정선을 선택하고 선 위를 다시 눌러 편집점을 추가하세요. Bridge를 켜고 이웃한 두 선을 선택하면 끊긴 음정을 잇습니다. 미리듣기와 원곡듣기로 비교한 다음 적용하기를 누르세요. 믹서와 일반 추론 결과에서 표시된 문제 구간만 선택해 보정할 수도 있습니다.

메인 또는 백보컬을 TARGET으로 지정해 편집한 트랙으로 추론할 수 있습니다. [백보컬 분리 모델](https://huggingface.co/becruily/mel-band-roformer-karaoke)은 선택 시 별도 다운로드합니다(약 1.72 GB).

기존 사용자는 업데이트 아이콘에서 설치 버전에 맞는 패치를 받으세요. 편집 내용을 저장하고 앱을 종료한 뒤 기존 설치 폴더에 적용하세요. 1.63.6에서 1.65.0으로 업데이트하는 패치는 1,877,008바이트입니다.

[공식 SEREN 사전학습 모델](https://github.com/vmsystem/KLM-Trainer-Releases/releases/tag/ptm-seren-v1.6) · [Applio 3.7.2 플러그인](https://github.com/vmsystem/KLM-Trainer-Releases/releases/tag/plugin-seren-v1.6)

KLM Trainer 1.65.0 includes KLM-AURA Direct and LEXA-FX8E. The internal update version is 1.65.0. KLM_Vela is integrated for non-commercial use only. See the notices for component-specific terms.

Press Space in the Music Cover mixer or on an inference track to pause and resume at the current position. The square Stop button in the mixer returns to the playback start.

Music Cover keeps voice selections when you separate a new song. The pitch tuner now handles octave shifts. You can mix harmonies automatically or place them on a separate track. Drag the zoomed timeline ruler to either edge to scroll. In the pitch tuner, select a pitch line and click it again to add a control point. Use Bridge to connect adjacent lines, compare the preview with the original, then apply your edits. Save your project and close the app before installing a patch.
