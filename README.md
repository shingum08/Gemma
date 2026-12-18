# Gemma — 3D 친구 만들기 (Team AG)

**전화를 걸면, 자기 하루를 살던 친구가 받는다.**
음성 통화로 이야기하는 카툰풍 3D 캐릭터 게임입니다. Unreal Engine 5.8, **개발 중**.
캐릭터 젬마(성인)는 VRoid Studio로 직접 만들었습니다.

> 이 저장소는 **개발 과정 공개용**입니다. 실행에 필요한 일부 외부 에셋(에픽게임즈·Fab)은 라이선스상 포함하지 않습니다(아래 "필요한 외부 에셋").
> 키(API 키 등)·목소리 원본·개인 데이터는 이 저장소에 포함하지 않습니다.

## 필요한 외부 에셋
에픽게임즈·Fab 콘텐츠는 라이선스 때문에 이 저장소에 포함하지 않았습니다. 프로젝트를 열기 전에 아래를 직접 받아 같은 폴더에 넣어 주세요.

| 에셋 | 받는 곳 | 넣을 폴더 | 비용 |
|---|---|---|---|
| Gym Equipment Assets Pack (PixelForgeESP) | https://www.fab.com/listings/98aaf7b6-f4bf-43da-a75a-9df0003624bd | `Content/GymEAP` | 무료(개인용) |
| Character Interaction Add-On Vol.01 (ZzGERTzZ) | https://www.fab.com/listings/b451d0b5-424c-4671-bf7d-2c92df836e9a | `Content/Interaction` | Fab 페이지 확인 |
| Sport Gym Fitness Workout animations Wheelchair (TricksUp) | https://www.fab.com/listings/335e3b0d-dcf9-4678-a1ab-2290ae2112e0 | `Content/WheelchairAnimPack` | Fab 페이지 확인 |
| TricksUp 스포츠 애니 팩 | Fab에서 "SportDemoAnimPack" (판매자 TricksUp) | `Content/SportDemoAnimPack` | Fab 페이지 확인 |
| Water Bottle Free (elixonline, CC-BY) | https://www.fab.com/listings/1e0e6092-f4e1-4711-8dcf-909f28b1f261 | `Content/Fab/Water_Bottle_Free` | 무료 |
| 마시기·요가 애니 팩 | Fab (DrinkAnim, Sits on stool and Drinks, Fitness & Yoga Mocap) | `Content/Fab/…` | Fab 페이지 확인 |
| Game Animation Sample (Epic) | Fab "Game Animation Sample Project" | `Content/ThirdParty/GASP` (서기·걷기·뛰기 3개와 UEFN 마네킹만) | 무료 |
| 3인칭 템플릿 콘텐츠 (마네킹·LevelPrototyping·Input) | 언리얼 에디터 → 추가 → 기능 또는 콘텐츠 팩 → 3인칭 | `Content/Characters/Mannequins`, `Content/LevelPrototyping`, `Content/ThirdPerson`, `Content/Input` | 무료(엔진 포함) |

에픽 콘텐츠 라이선스 때문에 저장소에는 포함하지 않았습니다. 위 에셋을 리타깃해 만든 젬마용 애니메이션도 같은 이유로 빠져 있어, 받은 뒤 `RTG_Gemma`로 다시 리타깃해야 합니다.

## 문서
| 문서 | 내용 |
|---|---|
| `Docs/깃허브_운영규칙.md` | 언제, 무엇을, 어떻게 커밋하는지 |
| `Docs/상용화_체크리스트.md` | 엔진·에셋·글꼴·음성 라이선스 점검 |
| `Docs/에셋_출처.md` | 외부 에셋과 직접 만든 에셋 목록 (프로젝트에 이미 있음) |
| `LICENSE.md` | 저작권 (All rights reserved) |

## 처음 받는 PC에서
```
git lfs install
git clone https://github.com/shingum08/Gemma.git
```
그다음 `GemmaProject.uproject`를 열면 됩니다. `Binaries`, `Intermediate`, `Saved`, `DerivedDataCache`는 언리얼이 다시 만듭니다.

## 폴더 (예정)
| 위치 | 내용 |
|---|---|
| `Content/Characters/Gemma/<의상>` | 의상별 젬마 모델 (VRoid → VRM4U) |
| `Content/_Archive` | 교체된 옛 버전 (지우지 않고 보관) |
| `Content/Gemma/Blueprints` | BP_Gemma 등 게임 로직 |
| `Content/Gemma/Maps` | 장면 레벨 |
| `Docs/` | 기획·운영 문서 |
