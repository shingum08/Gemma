# Gemma — 3D 친구 만들기 (Team AG)

음성 통화로 친해지는 3D 친구 게임. 이능력 헌터물 + 생활 타이쿤 + 관계 시뮬레이션.
엔진은 Unreal Engine 5.8, 캐릭터는 VRoid Studio에서 직접 만든 젬마(성인 캐릭터)입니다.

> 이 저장소는 상용 서비스를 전제로 운영합니다. **비공개(Private)로 유지**하고, 라이선스와 커밋 규칙은 아래 문서를 따릅니다.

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
