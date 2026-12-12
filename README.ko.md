[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | **한국어**

<p align="center">
  <img src="https://img.shields.io/badge/VRChat_SDK-3.10.7-00b4d8?style=for-the-badge" alt="VRChat SDK" />
  <img src="https://img.shields.io/badge/UdonSharp-C%23_%E2%86%92_Udon-5C2D91?style=for-the-badge&logo=csharp&logoColor=white" alt="UdonSharp" />
  <img src="https://img.shields.io/badge/AI_Agent-Skills_%26_Rules-ff6b35?style=for-the-badge" alt="에이전트 스킬" />
  <img src="https://img.shields.io/github/license/niaka3dayo/agent-skills-vrc-udon?style=for-the-badge" alt="라이선스" />
</p>

<p align="center">
  <img src="https://img.shields.io/npm/v/agent-skills-vrc-udon?style=flat-square&label=npm" alt="npm 버전" />
  <img src="https://img.shields.io/npm/dm/agent-skills-vrc-udon?style=flat-square&label=downloads" alt="npm 다운로드" />
  <img src="https://img.shields.io/github/actions/workflow/status/niaka3dayo/agent-skills-vrc-udon/ci.yml?branch=dev&style=flat-square&label=CI" alt="CI" />
</p>

<h1 align="center">Agent Skills for VRChat UdonSharp</h1>

<p align="center">
  <b>AI 코딩 에이전트가 올바른 UdonSharp 코드를 생성하도록 돕는 스킬, 규칙, 검증 훅</b>
</p>

<p align="center">
  <a href="#about">소개</a> &bull;
  <a href="#install">설치</a> &bull;
  <a href="#structure">구조</a> &bull;
  <a href="#skills">스킬</a> &bull;
  <a href="#rules">규칙</a> &bull;
  <a href="#hooks">훅</a> &bull;
  <a href="#contributing">기여</a> &bull;
  <a href="#disclaimer">면책 조항</a>
</p>

---

<h2 id="about">소개</h2>

**UdonSharp**(C# → Udon Assembly)을 사용한 VRChat 월드 개발에는 일반 C#과 크게 다른 엄격한 컴파일 제약이 있습니다. Udon runtime에서 실행되는 코드에서는 `List<T>`, `async/await`, `try/catch`, LINQ, 람다 등의 기능을 사용하면 **컴파일 오류**가 발생합니다. Editor에서 평가되는 필드 초기화는 별도의 C# 실행 컨텍스트이므로, 최종적으로 Udon이 보관할 수 있는 필드 값을 생성하는 데 일부 기능을 사용할 수 있습니다.

이 리포지토리는 AI 코딩 에이전트가 처음부터 올바른 UdonSharp 코드를 생성할 수 있도록 필요한 지식을 제공합니다.

| 문제 | 해결 방안 |
|------|-----------|
| AI가 Udon runtime 코드에 `List<T>`, `async/await` 등을 생성함 | 규칙 + 훅이 자동 감지 및 경고 |
| 동기화 변수 비대화 | 의사 결정 트리 + 데이터 예산 |
| 잘못된 네트워킹 패턴 | 패턴 라이브러리 + 안티패턴 |
| SDK 버전별 기능 차이 | 기능 매핑이 포함된 버전 테이블 |
| Late Joiner 상태 불일치 | 동기화 패턴 선택 프레임워크 |

**이 프로젝트는 다음이 아닙니다:**
- VRChat SDK 또는 UdonSharp 배포판
- Unity 프로젝트 (실행 가능한 코드 없음)
- [공식 VRChat 문서](https://creators.vrchat.com/)의 대체품
- 모든 AI 동작에 대한 보증

> **이슈**: 버그 리포트와 지식 요청은 [GitHub Issues](https://github.com/niaka3dayo/agent-skills-vrc-udon/issues)를 통해 언제든 환영합니다.
> **PR**: Pull Request는 받지 않습니다. 자세한 내용은 [CONTRIBUTING.md](CONTRIBUTING.md)를 참조하세요.

---

<h2 id="install">설치</h2>

> **fork/clone에서 마이그레이션하시나요?** — 이 리포지토리를 더 이상 fork하거나 clone할 필요가 없습니다. VRChat Unity 프로젝트 내에서 아래 설치 명령 중 하나를 실행하세요. 이전에 clone한 경우, 전환한 뒤 해당 디렉터리를 삭제해도 됩니다.

### 방법 1: skills CLI (권장)

```bash
npx skills add niaka3dayo/agent-skills-vrc-udon
```

[skills.sh](https://skills.sh) 생태계를 사용하여 프로젝트에 스킬을 설치합니다. skills CLI를 실행하려면 Node.js 22.20 이상이 필요합니다.

### 방법 2: Claude Code 플러그인

```bash
claude plugin install vrc-udon-skills --marketplace niaka3dayo/agent-skills-vrc-udon
```

Claude Code 2.1.292 이전 버전에서는 먼저 `claude plugin marketplace add niaka3dayo/agent-skills-vrc-udon`을 실행한 다음 `claude plugin install vrc-udon-skills@agent-skills-vrc-udon`을 실행하세요.

### 방법 3: git clone

```bash
git clone https://github.com/niaka3dayo/agent-skills-vrc-udon.git
```

### 특정 버전 설치

공개된 모든 버전은 npm과 git 태그 양쪽에 영구적으로 남습니다. 삭제되지 않습니다.

```bash
# skills CLI (git 태그 지정)
npx skills add https://github.com/niaka3dayo/agent-skills-vrc-udon/tree/v2.3.0

# npm (v1.0.0 이상의 모든 공개 버전). 스킬은 node_modules/agent-skills-vrc-udon/skills/에 위치합니다
npm install --save-exact agent-skills-vrc-udon@2.3.0

# git 태그
git clone --branch v2.3.0 https://github.com/niaka3dayo/agent-skills-vrc-udon.git
```

---

<h2 id="structure">구조</h2>

```text
skills/                                  # 모든 스킬
  unity-vrc-udon-sharp/                 # UdonSharp 핵심 스킬
    SKILL.md                              # 스킬 정의 + 프론트매터
    LICENSE.txt                           # MIT License
    CHEATSHEET.md                         # 빠른 참조 (1페이지)
    rules/                               # 제약 규칙
      udonsharp-constraints.md
      udonsharp-networking.md
      udonsharp-sync-selection.md
    hooks/                               # PostToolUse 검증
      validate-udonsharp.sh
      validate-udonsharp.ps1
    assets/templates/                    # 코드 템플릿 (17개 파일)
    references/                          # 상세 문서 (25개 파일)
  unity-vrc-world-sdk-3/                # VRC World SDK 스킬
    SKILL.md, LICENSE.txt, CHEATSHEET.md, references/ (8개 파일)
templates/                               # AI 도구 설정 템플릿
  CLAUDE.md  AGENTS.md  GEMINI.md        # 프로젝트 지침 템플릿 (수동으로 복사)
.claude-plugin/marketplace.json         # Claude Code 플러그인 등록
hooks/hooks.json                        # Claude Code 플러그인 훅 등록
CLAUDE.md                               # 개발 가이드 (이 리포지토리 전용)
```

---

<h2 id="skills">스킬</h2>

### unity-vrc-udon-sharp

UdonSharp 스크립팅 핵심 스킬. 컴파일 제약, 네트워킹, 이벤트, 템플릿을 다룹니다.

| 영역 | 내용 |
|------|------|
| **제약** | Udon runtime에서 차단된 C# 기능과 대안 (`List<T>` → `DataList`, `async` → `SendCustomEventDelayedSeconds`), Editor 필드 초기화 경계 |
| **네트워킹** | Ownership 모델, Manual/Continuous 동기화, FieldChangeCallback, 안티패턴 |
| **NetworkCallable** | SDK 3.8.1에서 도입된 매개변수화된 네트워크 이벤트 (최대 8개 인수) |
| **Persistence** | SDK 3.7.4에서 도입된 PlayerData/PlayerObject API |
| **Dynamics** | SDK 3.10.0에서 도입된 PhysBones, Contacts, VRC Constraints for Worlds |
| **웹 로딩** | String/Image 다운로드, VRCJson, VRCUrl 제약 |
| **템플릿** | 17개 템플릿 (인터랙션, 동기화 패턴, 지속성, 에디터 유틸리티 등) |

### unity-vrc-world-sdk-3

월드 레벨의 씬 설정, 컴포넌트 배치, 최적화.

| 영역 | 내용 |
|------|------|
| **씬 설정** | VRC_SceneDescriptor, 스폰 포인트, Reference Camera |
| **컴포넌트** | VRC_Pickup, Station, ObjectSync, Mirror, Portal, CameraDolly |
| **레이어** | VRChat 예약 레이어 및 충돌 매트릭스 |
| **퍼포먼스** | FPS 목표, Quest/Android 제한, 최적화 체크리스트 |
| **라이팅** | 베이크드 라이팅 모범 사례 |
| **오디오/비디오** | 공간 오디오, 비디오 플레이어 선택 (AVPro vs Unity) |
| **업로드** | 업로드 전 체크리스트, AI 사용 내역 공개, 빌드 및 게시 절차 |

---

<h2 id="rules">규칙</h2>

규칙은 코드 생성 전에 AI 에이전트를 안내하는 제약 파일입니다.

| 규칙 파일 | 내용 |
|-----------|------|
| `udonsharp-constraints` | 차단된 C# 기능, 코드 생성 규칙, 어트리뷰트, 동기화 가능 타입 |
| `udonsharp-networking` | Ownership 모델, 동기화 모드, 안티패턴, NetworkCallable 제약 |
| `udonsharp-sync-selection` | 동기화 의사 결정 트리, 데이터 예산 목표, 6가지 최소화 원칙 |

**네트워크 규칙:** 이름이 `_`로 시작하지 않는 매개변수 없는 `public` 메서드는 레거시 네트워크 호출에 노출됩니다. 로컬 전용/사용자 정의 `public` 메서드에는 `_`를 붙이고, 필요한 진입점만 `[NetworkCallable]`로 명시적으로 공개하세요. 송신자 권한을 확인할 때는 먼저 `NetworkCalling.InNetworkCall`을 확인한 후 `NetworkCalling.CallingPlayer`를 읽고, 수신 측 소유권과 별도로 검사해야 합니다. 인스턴스 마스터를 보안 또는 접근 제어 경계로 사용하지 마세요.

### 동기화 의사 결정 트리

```text
Q1: 다른 플레이어에게 보여야 하나요?
    아니오 --> 동기화 불필요 (0 bytes)
    예    --> Q2

Q2: Late Joiner가 현재 상태를 알아야 하나요?
    아니오 --> 이벤트만 사용 (0 bytes)
    예    --> Q3

Q3: 지속적으로 변하나요? (위치/회전)
    예    --> Continuous sync
    아니오 --> Manual sync (최소한의 [UdonSynced])
```

**목표**: Behaviour당 50 bytes 미만. 소규모~중규모 월드: 총 100 bytes 미만.

---

<h2 id="hooks">검증 훅</h2>

에이전트가 `.cs` 파일을 작성하거나 편집할 때마다 PostToolUse 훅이 내용을 검사하고 그 결과를 에이전트에 보고합니다.

**Claude Code 플러그인** &mdash; 자동으로 등록됩니다. 플러그인은 Bash 검증기를 실행하므로 `bash`가 `PATH`에 있어야 합니다. Windows에서는 Git Bash만 있으면 되며 `jq`는 필요하지 않습니다.

**skills CLI 또는 git clone** &mdash; 훅을 직접 등록해야 합니다. Claude Code의 경우 `.claude/settings.json`에 다음 내용을 추가하세요.

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$CLAUDE_PROJECT_DIR/.claude/skills/unity-vrc-udon-sharp/hooks/validate-udonsharp.sh\""
          }
        ]
      }
    ]
  }
}
```

PowerShell 검증기를 사용하려면 command를 `pwsh -NoProfile -File "$CLAUDE_PROJECT_DIR/.claude/skills/unity-vrc-udon-sharp/hooks/validate-udonsharp.ps1"`로 설정하세요.

| 카테고리 | 검사 항목 | 심각도 |
|----------|-----------|--------|
| 컨텍스트 의존 기능 | `List<T>`, LINQ, 람다 (Udon runtime에서는 차단되지만 Editor 필드 초기화에서는 유효할 수 있음) | WARNING |
| Runtime 차단 기능 | `async/await`, `try/catch`, 코루틴 | ERROR |
| 차단된 패턴 | `AddListener()`, `StartCoroutine()` | ERROR |
| 네트워킹 | `[UdonSynced]` 사용 시 `RequestSerialization()` 누락 | WARNING |
| 네트워킹 | `[UdonSynced]` 사용 시 `Networking.SetOwner()` 누락 | WARNING |
| 동기화 비대화 | Behaviour당 동기화 변수 6개 이상 | WARNING |
| 동기화 비대화 | `int[]`/`float[]` 동기화 (더 작은 타입 권장) | WARNING |
| 설정 불일치 | `NoVariableSync` 모드에서 `[UdonSynced]` 필드 사용 | ERROR |
| 설정 불일치 | `None` 모드에서 `[NetworkCallable]` 사용 또는 자기 자신에 대한 `SendCustomNetworkEvent` 호출(이벤트가 전달되지 않음) | WARNING |

**Bash** (`validate-udonsharp.sh`)와 **PowerShell** (`validate-udonsharp.ps1`) 모두 지원합니다.

검출 결과는 해당 편집에 대한 추가 컨텍스트로 에이전트에게 전달되며, 수동 실행 시에는 동일한 내용이 stderr로도 출력됩니다. 훅이 편집을 차단하지는 않습니다.

훅 입력이나 파일을 읽을 수 없는 경우처럼 검증을 수행하지 못하면 `VALIDATOR-WARNING: validation skipped (<사유>)`를 보고하며, 검증 성공으로 처리하지 않습니다.

Codex는 `apply_patch`로 파일을 편집하며, 훅에는 파일 경로 대신 패치 본문을 전달합니다. 두 검증기 모두 이 입력을 받아 패치에 포함된 `.cs` 파일을 각각 검증합니다.

---

## SDK 버전

**현재 지원 / 마지막 검증**: VRChat SDK 3.10.7

v4.0.0부터는 최신 안정 SDK만 지원하며, 새 안정 버전으로의 지원 전환은 이 저장소에서 검증한 뒤에만 진행합니다. 안정 버전이 되었다는 이유만으로 자동 지원하지 않습니다. 현재 마지막으로 검증한 대상은 3.10.7입니다.

아래 표에는 마이그레이션에 참고할 수 있는 기능 도입 이력을 남겨 두었습니다. SDK 3.7.1-3.10.6 항목은 과거 기록일 뿐이며, 이 Skill의 지원 또는 검증 대상이 아닙니다. 이는 이 Skill의 지원 범위이며 VRChat 자체의 SDK 정책을 뜻하지 않습니다.

| SDK 버전 | 주요 기능 | 상태 |
|:--------:|:----------|:----:|
| **3.7.1** | `StringBuilder`, `Regex`, `System.Random` | 과거 기록 |
| **3.7.4** | Persistence API (PlayerData / PlayerObject) | 과거 기록 |
| **3.7.6** | 멀티 플랫폼 빌드 & 퍼블리시 (PC + Android) | 과거 기록 |
| **3.8.0** | PhysBone 종속성 정렬, Force Kinematic On Remote | 과거 기록 |
| **3.8.1** | `[NetworkCallable]` 매개변수화된 이벤트, `Others`/`Self` 타겟 | 과거 기록 |
| **3.9.0** | Camera Dolly API, Auto Hold pickup | 과거 기록 |
| **3.10.0** | VRChat Dynamics for Worlds (PhysBones, Contacts, VRC Constraints) | 과거 기록 |
| **3.10.1** | 버그 수정, 안정성 개선 | 과거 기록 |
| **3.10.2** | EventTiming.PostLateUpdate/FixedUpdate, PhysBones 수정, 셰이더 시간 글로벌 변수 | 과거 기록 |
| **3.10.3** | `VRCPlayerApi.isVRCPlus`, VRCRaycast (아바타), Mirror 렌더 순서 수정 | 과거 기록 |
| **3.10.4** | VRCTween, Box형 Contacts, Global Avatar PhysBone Colliders, 월드 `VRCPhysBoneCollider` Udon 접근, DataList/DataDictionary 용량 API | 과거 기록 |
| **3.10.5** | WorldQualitySettings, VRCQualitySettings 쓰기, Assembly Version Defines, Pickup Outline Renderers, Pipeline Manager 검증 | 과거 기록 |
| **3.10.6** | VRCBillboard, VRCVelocityTracker, VRCPlacementZone, Constraint source 조작 메서드와 Smoothing Factor, Interact Outline Renderers, UdonSharp enum 비교·명명된 인수 수정 | 과거 기록 |
| **3.10.7** | 월드 업로드 시 AI 사용 내역 공개 추가. 기존 월드는 게시 전에 Save Changes로 선택 사항 저장 | 현재 지원 / 마지막 검증 |

> **참고**: 게시하기 전에 프로젝트에서 VRChat이 현재 지원하는 SDK 버전을 사용하고 있는지 확인하세요.

---

## 공식 리소스

| 리소스 | URL |
|--------|-----|
| VRChat Creators Docs | https://creators.vrchat.com/ |
| UdonSharp API Reference | https://udonsharp.docs.vrchat.com/ |
| VRChat Forums (Q&A) | https://ask.vrchat.com/ |
| VRChat Canny (버그/기능 요청) | https://feedback.vrchat.com/ |
| VRChat Community GitHub | https://github.com/vrchat-community |

---

<h2 id="community-contributors">커뮤니티 기여자</h2>

구체적인 Issue를 제보하고 검증과 수정 방향을 함께 다듬어 주신 분들께 감사드립니다.

<!-- community-contributors:start -->
<p>
<a href="https://github.com/KatanoShingo" title="@KatanoShingo"><img src="https://github.com/KatanoShingo.png?size=64" width="64" height="64" alt="@KatanoShingo"></a>
<a href="https://github.com/Guribo" title="@Guribo"><img src="https://github.com/Guribo.png?size=64" width="64" height="64" alt="@Guribo"></a>
<a href="https://github.com/haru0416-dev" title="@haru0416-dev"><img src="https://github.com/haru0416-dev.png?size=64" width="64" height="64" alt="@haru0416-dev"></a>
<a href="https://github.com/Yodokoro" title="@Yodokoro"><img src="https://github.com/Yodokoro.png?size=64" width="64" height="64" alt="@Yodokoro"></a>
<a href="https://github.com/tetradice" title="@tetradice"><img src="https://github.com/tetradice.png?size=64" width="64" height="64" alt="@tetradice"></a>
<a href="https://github.com/owlboy" title="@owlboy"><img src="https://github.com/owlboy.png?size=64" width="64" height="64" alt="@owlboy"></a>
<a href="https://github.com/nomlasvrc" title="@nomlasvrc"><img src="https://github.com/nomlasvrc.png?size=64" width="64" height="64" alt="@nomlasvrc"></a>
<a href="https://github.com/ureishi" title="@ureishi"><img src="https://github.com/ureishi.png?size=64" width="64" height="64" alt="@ureishi"></a>
<a href="https://github.com/irucaVRC" title="@irucaVRC"><img src="https://github.com/irucaVRC.png?size=64" width="64" height="64" alt="@irucaVRC"></a>
</p>
<!-- community-contributors:end -->

---

<h2 id="contributing">기여</h2>

**이슈는 언제든 환영합니다** -- 버그 리포트와 지식 요청은 이 프로젝트를 개선하는 데 도움이 됩니다.

**Pull Request는 받지 않습니다** -- 모든 수정과 업데이트는 관리자가 직접 진행합니다.

자세한 내용은 [CONTRIBUTING.md](CONTRIBUTING.md)를 참조하세요.

---

<h2 id="disclaimer">면책 조항</h2>

> **이 프로젝트는 VRChat Inc.와 제휴 관계가 없습니다. 공식적인 지지, 파트너십, 또는 관련성을 의미하지 않습니다.**
>
> "VRChat", "UdonSharp", "Udon" 및 관련 명칭/로고는 VRChat Inc.의 상표입니다. 모든 상표는 해당 소유자에게 귀속됩니다.
>
> 이 리포지토리는 AI 코딩 에이전트가 올바른 UdonSharp 코드를 생성하기 위한 **개인 지식 베이스**입니다. VRChat SDK나 UdonSharp 컴파일러의 어떤 부분도 배포하지 않습니다.

### 정확성

- 콘텐츠는 어떠한 보증 없이 **"있는 그대로"** 제공됩니다. [LICENSE](LICENSE)를 참조하세요.
- 이것은 개인 프로젝트입니다. **오류, 오래된 정보, 불완전한 내용이 있을 수 있습니다.** 반드시 [공식 VRChat 문서](https://creators.vrchat.com/)와 대조하여 확인하세요.
- 이 리포지토리로 인해 발생하는 문제(빌드 오류, 업로드 거부, 예상치 못한 월드 동작 등)에 대해 저자는 어떠한 책임도 지지 않습니다.
- 현재 지원하는 SDK는 마지막으로 검증한 3.10.7뿐입니다. 이전 버전 항목은 마이그레이션을 위한 역사적 정보이며, 해당 SDK를 검증하거나 수정한다는 약속이 아닙니다. 새로운 VRChat 릴리스에 따라 동작이 변경될 수 있습니다.

### AI 지원 제작

이 지식 베이스는 AI 도구(Claude, Gemini, Codex)의 도움을 받아 작성 및 유지 관리되었습니다. 모든 콘텐츠는 검토를 거쳤으나, AI가 생성한 부분에는 미묘한 오류가 포함될 수 있습니다. 사용에 따른 책임은 본인에게 있습니다.

---

## 라이선스

이 프로젝트는 **MIT License** 하에 제공됩니다. 자세한 내용은 [LICENSE](LICENSE)를 참조하세요.

MIT License 조건에 따라 자유롭게 fork, 수정, 재배포할 수 있습니다. 이 라이선스는 이 리포지토리의 문서, 규칙, 템플릿, 훅에 적용됩니다. VRChat의 SDK, UdonSharp 컴파일러, 기타 VRChat 지적 재산에 대한 어떠한 권리도 부여하지 **않습니다**.
