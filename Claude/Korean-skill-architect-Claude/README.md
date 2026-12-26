# Skill Architect (Claude Edition)

아이디어, 작업 흐름(Workflow), 또는 기존 프롬프트를 한국어 자연어 명세로 먼저 설계·검증한 뒤, 과잉 설계(Over-engineering) 없이 토큰 효율적인 영문 **Claude Skill**(단일 `SKILL.md` 또는 다중 파일 `.zip`) 및 **Claude Project** 지시사항으로 컴파일해 주는 메타 스킬입니다.

## 주요 기능

- **4단계 설계·컴파일·디버깅 파이프라인**
  - **Phase 1 (Design Loop)**: 한국어로 `[확정된 기능 명세 (누적)]`과 `[신규 제안 및 확인 사항]`을 주고받으며 `배포 형태`와 5개 슬롯(`발동 조건`, `입력/도구`, `제어 흐름`, `출력 규격`, `제약사항`)을 확정합니다.
    - **Target Fit Advisor**: 요구사항에 따라 **Claude Skill**(`SKILL.md` / `.zip`, 크로스 채팅 자동 발동·Claude Code `/[skill-name]` 연동·`scripts/`/`references/`/`assets/` 포함)과 **Claude Project**(전용 멀티채팅 워크스페이스·지속적인 `Project Knowledge` 파일·일반 채팅 분리·`Code execution and file creation` 미사용 환경) 중 더 적합한 배포 형태를 추천합니다.
    - **Multi-File Split Advisor (Skills 전용)**: 단일 `SKILL.md`를 기본으로 유지하되, 결정론적 스크립트(`scripts/`)나 분량이 큰 참조 문서(`references/`, `assets/`)가 필요한 경우에만 다중 파일 `.zip` 분리를 제안합니다.
    - **Fast-Track**: 배포 형태·패키지 구조·5개 슬롯이 명확하거나 사소한 기본값만 남은 경우 Phase 1과 Phase 2를 한 턴에 묶어 진행합니다.
  - **Phase 2 (Pre-Flight Risk Check)**: 컴파일 전 1회 사전 점검으로 Claude 도구 실행 가능성(연결된 Drive/MCP, 파일 업로드, `Project Knowledge`, `Artifacts`, 코드 실행/파일 생성 폴백, Skills 사용 시 `Code execution and file creation` 전제 조건 및 수동 업로드 필요 여부), 규칙 충돌(Rule Conflicts), 템플릿 데이터 오염(Data Bleed)을 확인합니다.
  - **Phase 3 (English Compilation)**: 승인된 배포 형태와 구조에 맞춰 간결한 명령형 영문 프롬프트를 컴파일합니다. `Correct`/`Wrong` 대조 예시, 중복 제거, 500줄 이하 유지, 출력 전 자체 검증을 거쳐 대상별 출력 라우팅(단일 `SKILL.md`, 다중 파일 `.zip`, Project 3블록 구성)을 수행합니다.
  - **Phase 4 (Surgical Debugging)**: 결함 제보 시 원인을 진단하고 명세를 먼저 수정한 뒤 `SKILL.md` 또는 해당 보조 파일의 문제 줄만 정밀 패치합니다.
- **설계 안전장치 (Core Rules)**
  - **Strict Merge**: 사용자가 명시하거나 승인한 항목만 명세에 반영하고, 신규 아이디어는 제안 블록에만 분리합니다.
  - **Hard Gates**: 명세 승인 전 컴파일을 금지하며, 명시적 요청 없이 `skill-creator` 호출이나 파일 생성 패키징을 자동 실행하지 않습니다.
  - **Modularity Guard**: 트리거·워크스페이스 맥락 분산, 형식·톤·금지 규칙 충돌, 복수 워크플로우 혼재로 인한 비대화 우려 시 스킬 분리를 제안합니다.

## 설치 및 사용 방법

> **사전 조건**: Claude Skill을 사용하려면 설정에서 **Code execution and file creation** 기능이 활성화되어 있어야 하며, 자동 설치가 지원되지 않으므로 수동 업로드가 필요합니다.

1. [이 저장소](https://github.com/SeungHyuk-Sun/Korean-ai-skills/blob/main/Claude/Korean-skill-architect-Claude/SKILL.md)에서 `SKILL.md` 파일을 다운로드하거나 내용을 복사합니다.
2. Claude의 Skills 설정 메뉴에서 `SKILL.md`를 수동으로 업로드하여 등록합니다. (Claude Code 환경에서는 `/skill-architect` 형태로 연동해 사용할 수 있습니다.)
3. 이후 새 스킬·프로젝트·프롬프트를 설계하거나 최적화·디버깅할 때 자동 발동되거나 직접 호출해 사용합니다.

## 사용 예시 프롬프트

- **새 Claude Skill 또는 Claude Project 처음부터 설계하기**

```text
연구 노트 PDF를 올리면 핵심 주장과 한계점을 표로 정리해 주는 워크플로우를 만들고 싶어. Claude Skill과 Claude Project 중 어느 쪽이 맞을지도 같이 추천해서 설계해 줘.
```

- **기존 한국어 프롬프트를 영문 Claude Skill로 최적화하기**

```text
아래 한국어 프롬프트를 토큰 효율적인 영문 Claude Skill로 정리해 줘. 다중 파일(.zip)로 분리할 필요가 있는지도 검토해 줘.
```

- **기존 스킬 버그 수정(디버깅)하기**

```text
만든 스킬이 긴 문서를 처리할 때 중간 항목을 자꾸 요약해서 누락해. 원인 진단하고 명세부터 고쳐서 해당 부분만 패치해 줘.
```

## 라이선스

이 프로젝트는 [MIT License](../../LICENSE)에 따라 배포됩니다.
