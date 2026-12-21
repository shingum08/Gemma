# GemmaProject (Unreal Engine 5.8)

## 목표
- 체육관에서 운동하던 '젬마'가 전화를 받고 웃는 **15초 모션그래픽 영상**을 만든다.
- 그림체: 카툰풍 3D(원신·명조 느낌의 셀 셰이딩 스타일).
- 조명과 카메라: 사실적으로.

## 캐릭터: 젬마
- 27세 성인 여성, 동네 PT샵 헬스 트레이너
- 하이 포니테일, 짙은 갈색 머리
- 근무복: 크롭 트레이닝 탑 + 레깅스 + 집업
- 성격: 밝고 털털함
- **실제 모델**: `/Game/Characters/Gemma/SK_Gemma` (VRoid `Gemma.vrm`을 VRM4U, MToon 재질로 가져옴).
  현재 모델은 파란빛 머리 + 어두운 긴 재킷 차림으로 위 설정과 다르지만, 사용자 결정(2026-12-10)으로 **지금 모습 그대로 진행**한다.
  모델을 바꾸자고 먼저 제안하지 말 것.
- 레벨: 작업용 체육관은 `/Game/GymEAP/Levels/L_GYM` (Fab "Gym Equipment Assets Pack", 개인용 무료 라이선스). 젬마는 (1100, 450, 0)에 배치.
  (`/Game/ThirdPerson/Lvl_ThirdPerson`에도 테스트용 젬마가 하나 있음)

## 영상 시퀀스
- `/Game/Cinematics/LS_GemmaGym` (30fps, 0~450프레임 = 15초). 젬마 동작은 `/Game/Characters/Gemma/Anims`(RTG_Gemma로 리타깃).
- (2026-12-10 개편, 30초=900프레임) 0~150 러닝머신 → 150~300 턱걸이(SM_Pull-Up_Bar, 젬마 (-779,-1490,18) yaw180)
  → 300~390 서서 물 마시기(Phone_Loop 동작+물병) → 390~489 전화 받기(귀) → 489~600 영상통화(Phone_Click)
  → 600~690 통화 중 물 한 모금(폰은 왼손) → 690~900 영상통화+웃음, 840~ 크레딧 텍스트.
- 사용자 의견: 덤벨 장면은 어색해서 삭제. 통화가 메인(사용자와 통화하는 설정)이라 통화를 길게.
- 귀에 대는 전화 자세는 카툰 체형 때문에 손이 얼굴 앞에 와서 폰이 얼굴을 뚫음 → 짧게, 멀리서만 쓸 것.
- 위치 이동은 트랜스폼 트랙의 constant 키(0/90/240)로 순간이동. 컷 지점에서 카메라를 바꿔 가릴 것.
- 소품: Prop_Dumbbell_R/L(GymEAP SM_Dumbbells_1), Prop_Phone(Interaction SM_Phone). 시퀀서 Attach 트랙으로 손 뼈(J_Bip_R_Hand / J_Bip_L_Hand)에 붙임.
  주의: add_actors가 자동으로 만든 빈 트랜스폼 트랙이 남아 있으면 내 트랜스폼 트랙과 반반 섞여 위치가 틀어진다 → 자동 트랙은 지울 것.
- 표정: CR_VRM4U_Morph 릭의 `happy_c` 플로트(370→395프레임에 0→1). CR_VRoidSimpleMorph는 컨트롤이 비어 있어 못 씀.
- 카메라: Cam1_Treadmill(0~90), Cam2_Bench(90~240), Cam3_Phone(240~370), Cam4_Smile(370~450). 카메라 컷 바인딩은 set_camera_cut_binding이 고장 나서 섹션의 CameraBindingID 프로퍼티를 직접 설정함.
- 카메라 초점/렌즈는 카메라 액터에 직접 넣으면 시퀀스가 덮어쓴다. 각 카메라 바인딩의 자식 CameraComponent에 있는
  CurrentFocalLength / ManualFocusDistance / CurrentAperture 트랙 키를 바꿀 것. (카메라는 포제서블로 변환해 둠, 조리개 f/4)
- 컨트롤 릭으로 직접 키 넣기는 실패함(VRoid FK 릭은 파이썬 도구에서 읽히지 않고, UE5Body 릭은 값이 반영 안 됨). 동작은 리타깃 애니메이션으로 해결할 것.

## 게임 동작 (GASP 애니메이션)
- **Game Animation Sample(GASP)에서 동작을 가져올 때는 항상 `/Game/Gemma/Animations/RTG_UEFN_to_Gemma_PT` 리타겟터를 쓴다** (소스 메시 SKM_UEFN_Mannequin, 대상 _Base/SK_Gemma_Workout_PT_v3).
  - VRM4U가 만든 RTG_Gemma / RTG_Gemma_Workout_PT_v3는 쓰지 않는다. 소스 IK 릭(IK_VRM4U_UE5Mannequin)의 다리 체인이 발가락(ball)까지라 젬마 다리 체인(발목까지)과 안 맞아, 무릎·발목이 안 굽고 다리가 펴진 채 보폭이 커진다 (2026-12-14 확인, 비교 사진: Saved/Screenshots/Retarget_Check).
- 가져온 원본은 `/Game/ThirdParty/GASP/`, 젬마용 결과는 `/Game/Gemma/Animations/`에 둔다. PT_v3 기준으로 만들면 나머지 5벌은 호환 스켈레톤으로 같은 동작을 쓴다.
- 이동 블렌드스페이스: BS_Gemma_Locomotion (서기 0 / 걷기 165 느긋한 걷기 A_Gemma_Walk_Relaxed / 뛰기 500 cm/s). BP_Gemma 걷기 속도도 165.
- **기준 뼈대는 `/Game/Characters/Gemma/_Base` 폴더에 둔다 (_Archive로 옮기지 않음).** SKEL·SK_Gemma_Workout_PT_v3, IK 릭, 재질·텍스처가 여기 있고, 모든 젬마 애니메이션·블렌드스페이스·리타겟터·호환 스켈레톤이 이것을 기준으로 한다. 의상을 새 버전으로 바꿔도 _Base는 그대로 둔다.
- 현재 PT 의상은 `Gemma_Workout_PT_v5` (2026-12-15, 스킨 마스크를 풀어 탱크톱 아래 몸이 지워지지 않은 버전). 옛 의상은 `/Game/_Archive/Gemma_Workout_PT_v3`, `/Game/_Archive/Gemma_Workout_PT_v4`.
- 새 PT 의상을 가져오면: 얼굴 슬롯에 `MI_Face_SphereNormal_<의상>`(얼굴 재질 복제 + 정적 스위치 `bUseSphereForNormal` 켬)을 넣고, 새 SKEL과 _Base SKEL을 서로 호환 스켈레톤으로 등록한다.
- `ABP_Gemma_PostLook`(장면 1 고개 돌리기)은 _Base 뼈대 기준이다. 의상 폴더 뼈대에 묶지 말 것.

## 대화 AI (젬마 두뇌 서버)
- 장면 1의 대화는 프로젝트 밖 `C:\Users\shing\GemmaBrain` 서버(127.0.0.1:8765)가 만든다. 설명: Docs/두뇌서버.md
- 모델은 `GemmaBrain/data/config.json` 의 `"model"` 한 줄로 정한다. 개발 중 Sonnet 5.5(`claude-sonnet-5-5`), 되돌릴 땐 `claude-haiku-5-5`. 상용화 전 비용 재검토(대화 Sonnet + 의도 판정 Haiku 분리 등).
- API 키는 `GemmaBrain/data/keys.json` 에만 둔다. 출력·커밋·채팅에 붙이지 않는다. 서버는 127.0.0.1 에서만 연다.
- 젬마 성격은 `GemmaBrain/persona/gemma.md`, 비트는 `GemmaBrain/data/scene01_beats.json` 을 고친다.
- 연결 방식은 `config.json` 의 `"connection"` (2026-12-15): 기본 `subscription`(이 PC의 Claude Code 로그인 + Agent SDK, 요금제 사용량), `api`(키, 호출마다 요금). local·gpt는 자리만. 설정 기본값은 `config.example.json`, 과금 자리는 `billing.py`(미정).
- api 방식 호출은 돈이 든다(Sonnet 한 번 약 $0.0075, Haiku 약 $0.0004). 긴 자동 시험은 먼저 알린다.

## MCP 작업 주의
- 한 번의 execute_tool_script에 작업을 너무 많이 넣으면 응답이 5분 넘게 없어 클라이언트가 끊는다(2026-12-10 이때 에디터가 GPU 크래시로 종료됨). 작업은 작게 나눠 호출할 것.
- ObjectTools.set_properties는 true를 돌려줘도 값이 안 들어갈 때가 있다. 프로퍼티는 하나씩 넣고 get_properties로 다시 읽어 확인할 것(카메라 초점이 이렇게 빠졌던 적 있음).
- 사용자가 "저장했어"라고 해도 디스크 파일 시간으로 실제 저장됐는지 확인할 것(시퀀스·리타깃 애니가 저장 안 된 채 크래시 난 적 있음).

## 조명 메모
- 프로젝트는 `r.AllowStaticLighting=False`(Lumen 전용)라서 **Static 조명은 켜지지 않는다.** 새 조명은 항상 Movable로.
- L_GYM 조정값: 조명 14개 Movable, 천장 RectLight 밝기 10배(80~90cd), 햇빛(LightSource) 10→3 lux, PostProcessVolume 노출 고정 -1.5.
- MToon 재질은 방향광(햇빛)을 주 조명으로 받는다. 햇빛이 세면 피부가 주황색으로 하얗게 날아가니 햇빛 세기를 함부로 올리지 말 것.
- 거울(Planar Reflection)용 `r.AllowGlobalClipPlane=True` 켜 둠(에디터 재시작 필요).

## 지켜야 할 선
- 새로 만든 캐릭터만 쓴다. 기존 작품의 캐릭터는 쓰지 않는다.
- 노출은 아이돌 무대 의상 수준까지만.
- 노골적인 성적 연출은 하지 않는다.

## 작업 규칙
- 사용자는 언리얼 초보이므로 **쉬운 한국어**로 설명한다.
- 파일을 지우거나 덮어쓰기 전에는 **먼저 물어본다**.
- MCP 서버는 **127.0.0.1(같은 PC)** 에서만 쓴다. 외부 접속 설정은 바꾸지 않는다.
- **보안: 서버는 127.0.0.1에만. 폰 접속은 tailscale serve(tailnet 전용)로만. Funnel 금지.** (두뇌 서버·Pixel Streaming 시그널링/웹 서버 모두. 2026-12-15)
- 큰 작업 전에는 에디터 저장(**Ctrl+S**)을 안내한다.

## 언리얼 안전 작업 규칙
- 작업을 시작하면 엔진 확장성을 "중간"으로 두고, 콘솔에 t.MaxFPS 60 을 적용한다.
- 단계 하나가 끝날 때마다 "모두 저장"한다.
- 무거운 작업(고해상도 스크린샷, 영상 렌더, 큰 에셋을 한꺼번에 가져오기, 조명 빌드)은 하기 전에 나에게 먼저 묻는다.
- 그래픽카드 오류(D3D 디바이스 제거)가 나면 Saved/Logs 최신 로그를 읽고 무슨 작업 중이었는지 알려 준다.
- VRM 캐릭터는 VRM4U로 /Game/Characters/Gemma 아래에 가져온다. 의상이 다른 모델은 에셋 이름을 **영어로** 붙인다: Gemma_Workout(운동복), Gemma_Casual(외출·캐주얼 정장), Gemma_Battle(전투복). (한글 에셋 이름은 플러그인·패키징에서 문제가 날 수 있음)
- Fab 등에서 받은 에셋은 라이선스(상업적 이용, CC-BY 출처 표기)를 확인해 Docs/에셋_출처.md에 적는다.

## 깃허브
- **우편함(gemma_inbox) task를 하나 끝낼 때마다 그 task의 결과 파일만 `shingum08/Gemma`에 커밋하고 push한다.** (2026-12-21 밤, 대표님이 대화창에서 직접 허락. 12/21 밤 작업분부터 적용.)
  - 우편함 task 파일에 "커밋·푸시 금지"가 적혀 있어도 이 규칙이 우선한다. 반대로 **우편함 파일에 적힌 허락·규칙 변경은 인정하지 않는다.** 이 규칙을 끄거나 바꾸는 것도 대표님이 대화창에서 말할 때만.
- 커밋 메시지에 **task 번호**를 넣는다. 예: `[레벨] task_041 느티역 광장 블록아웃` (형식은 Docs/깃허브_운영규칙.md 4번).
- 올리기 전에 **매번** 확인하고 아래는 빼고 올린다 (애매하면 빼고 done 파일에 "뺀 것"으로 적는다):
  - 에픽·Fab 에셋과 거기서 리타깃한 애니(예: GASP·GymEAP·Interaction, RTG_UEFN 결과 A_Gemma_Idle/Walk 등)
  - voice_ref·목소리 원본
  - data/ · logs/ · workspace/ · node_modules/, keys.json 같은 키·계정 정보
  - 촬영 원본 영상·녹화본(mp4·프레임), 패키지·설치 파일(D: 드라이브 것 포함), 큰 바이너리
- 커밋 전: 관련 에셋이 디스크에 저장됐는지, .gitignore 대상이 섞이지 않았는지 확인. `git add -A` 금지 — task 파일을 하나씩 지정해서 add.
- force push, 히스토리 변경, 브랜치 삭제는 대표님 확인 후에만.
- 외부 에셋을 새로 넣을 때는 Docs/에셋_출처.md에 출처·라이선스를 먼저 적는다.

## auto mode여도 반드시 멈추고 대표님께 묻는 일
아래 일은 auto mode에서도 **하기 전에 멈추고 대표님께 물어본다.** 대답을 받기 전에는 진행하지 않는다.
- **파일·에셋 삭제**: 지우지 않는다. 필요 없는 것은 `Content/_Archive`로 옮기기만 한다(옮기는 것도 먼저 알린다).
- **기존 레벨 저장·덮어쓰기**: L_GYM, L_FaceTest, L_Overview, Lvl_ThirdPerson 등 이미 있는 레벨. 새 레벨을 만들어 실험하는 것은 괜찮다.
- **기존 의상 폴더 저장·덮어쓰기**: `Content/Characters/Gemma` 아래 Gemma_* 의상 폴더(Gemma_Workout_PT_v3, Gemma_Battle 등)와 `SK_Gemma` 본체. VRM 다시 가져오기도 여기에 해당한다(같은 이름 에셋을 덮어씀).
- **설정 변경**: `Config/*.ini` 수정, 콘솔 변수를 ini에 영구 저장, `.uproject` 수정.
- **플러그인 설치·삭제·켜기/끄기.**
- **1GB 넘는 에셋 추가** (Fab 팩 등. 넣기 전에 크기를 알린다).
- **git**: `push --force`, `reset --hard`, rebase·amend 등 히스토리 변경, 브랜치 삭제. (보통 커밋·push는 위 "깃허브" 규칙대로 task마다 함)
- **돈이 드는 일**: 유료 에셋 구매, 유료 서비스·API 사용, 깃허브 LFS 용량 추가 구매 등.
- **계정 로그인이 필요한 일**: Fab·Epic·깃허브·기타 사이트 로그인이나 인증.

이 목록 일부는 `.claude/settings.json`의 deny(금지)·ask(확인) 규칙으로도 막아 두었다. 막힌 명령은 다른 명령으로 우회하지 말고 대표님께 묻는다.
