# Gemini to ChatGPT Skill Converter

Gemini용 스킬이나 프롬프트를 유료 ChatGPT 사용자에게 바로 배포할 수 있는 **ChatGPT 패키지**(기본: `SKILL.md` 표준, 선택: ChatGPT Projects / 일반 프롬프트)로 이식·변환해 주는 스킬입니다.

Gemini 환경에 맞춰 설계되었으며(저장된 Gemini 스킬 이름 직접 조회 지원), 프롬프트 원문을 붙여넣거나 파일로 첨부하는 방식으로는 **ChatGPT 및 Claude에서도 동일하게 실행**할 수 있습니다. 모든 진단표·가이드·요약은 한국어로 출력하며, 변환된 프롬프트 본문 내부의 원문 언어 정책은 그대로 보존합니다.

## 주요 기능

- **3가지 입력 수용 & 엄격한 수동 격리 (Strict Passive Isolation)**
  - 프롬프트 텍스트 붙여넣기, 파일 첨부, 저장된 Gemini 스킬 이름 지정(Gemini 환경 전용)을 모두 지원합니다.
  - 메타 스킬이나 지시문이 강한 프롬프트를 넣어도 해당 프롬프트를 실행하거나 역할극에 빠지지 않고, 순수 변환 대상 데이터로만 격리해 처리합니다.
- **대상 형식 및 자동 워크플로우 라우팅**
  - **기본 출력 대상**: **ChatGPT Skills (`SKILL.md` 표준)**. 요청 시 **ChatGPT Projects**(YAML 프론트매터 제외) 또는 **일반 채팅 프롬프트**로 전환합니다.
  - **Phase 1 필수 실행**: Gemini 전용 도구(스킬 자동 저장 도구, 자율 Google Drive/Docs/Workspace 작업, NotebookLM 전제, Gemini 전용 시스템 규칙)나 `references/` 분리가 필요한 긴 정적 템플릿이 포함된 경우 호환성 감사 단계를 먼저 실행합니다.
  - **순수 텍스트 단축 경로 (Pure-Text Shortcut)**: 플랫폼 종속 도구나 시스템 전제가 없는 순수 텍스트·추론 프롬프트는 Phase 1을 건너뛰고 Phase 2로 바로 변환합니다.
- **2단계 호환성 감사 및 배포 패키지 출력**
  - **Phase 1 (Compatibility Audit and Mapping)**: Gemini 전용 요소를 추출해 `제미나이 원문 요소 | ChatGPT 제약/차이 | 권장 대체 매핑` 표로 정리하고, 사용자 승인을 받은 뒤 변환합니다.
    - Gemini 자동 저장 도구 → `@skill-creator` 미리보기 + 수동 `Install` 확인 또는 `SKILL.md` 복사·업로드
    - 자율 Google Drive/Docs 작업 → 연결된 ChatGPT Apps/MCP + 미연결 환경용 폴백(파일 업로드, Canvas 편집, Code Interpreter 내보내기)
    - 긴 정적 템플릿·참조표·결정론적 검증 → `references/`, `assets/`, `scripts/` 분리 옵션
  - **Phase 2 (Distribution Package Output)**: 아래 4개 섹션으로 배포 패키지를 출력합니다.
    1. `SKILL.md` 전문 (또는 `변환된 지시사항 전문`)
    2. 보조 파일 분리 가이드 (해당 시)
    3. 수신자용 간단 설치 가이드 (`플러그인 -> 스킬` 등록 및 Skills 탭 미지원 계정용 프로젝트 지시사항 폴백 안내)
    4. 변환 변경점 요약 & 테스트 프롬프트 2종 (자동 발동 테스트 1종 + `@[skill-name]` 명시 호출 테스트 1종)
- **변환 무결성 가드레일**
  - 핵심 워크플로우 로직, 승인 게이트, 짝을 이룬 금지·대체 규칙, `Correct`/`Wrong` 대조 예시, 출력 형식을 100% 보존하고 플랫폼 종속 계층만 대체합니다.
  - Gemini 잔여 표현(`save_skill`, NotebookLM 등)과 불가능한 무인 자동 설치 표현을 제거하고, YAML `description`은 2~3문장으로 압축합니다.

## 설치 및 사용 방법

### Gemini에서 사용하기 (권장 · 저장된 스킬 이름 조회 지원)

1. [이 저장소](https://github.com/SeungHyuk-Sun/Korean-ai-skills/blob/main/Gemini/gemini-to-chatgpt-skill-converter/SKILL.md)에서 `SKILL.md` 파일을 다운로드하거나 내용을 복사합니다.
2. 상단 YAML 프론트매터의 `name`과 `description`을 각각 스킬 이름과 설명(트리거 조건)에 입력하고, `# Gemini to ChatGPT Skill Converter` 이하 본문을 요청사항에 붙여넣어 저장합니다. (또는 `SKILL.md`를 채팅창에 첨부해 스킬 저장을 요청합니다.)

### ChatGPT · Claude에서 사용하기 (텍스트 붙여넣기 / 파일 첨부 방식)

- **Skills 등록**: `SKILL.md` 파일을 ChatGPT 또는 Claude의 Skills 메뉴에 그대로 업로드합니다.
- **Projects 등록**: `SKILL.md`에서 상단 `---` YAML 프론트매터를 제외한 본문만 복사해 프로젝트 지시사항에 붙여넣습니다.
- *(참고: ChatGPT·Claude에서는 Gemini 계정에 저장된 스킬 이름 조회는 불가하므로, 변환할 프롬프트 원문을 직접 붙여넣거나 파일로 첨부해 사용하세요.)*

## 사용 예시 프롬프트

- **저장된 Gemini 스킬을 ChatGPT Skill(`SKILL.md`)로 변환하기 (Gemini 환경)**

```text
내 Gemini에 저장된 `skill-architect` 스킬을 유료 ChatGPT 사용자에게 배포할 수 있게 ChatGPT Skill(SKILL.md) 패키지로 변환해 줘.
```

- **붙여넣은 Gemini 프롬프트를 ChatGPT Skill로 이식하기 (Gemini / ChatGPT / Claude 공통)**

```text
아래 Gemini용 프롬프트를 ChatGPT Skills(SKILL.md)용으로 포팅해 줘. Google Drive 연동 부분은 ChatGPT 환경에 맞게 호환성 감사표부터 보여줘.

[여기에 Gemini 프롬프트 원문 붙여넣기]
```

- **ChatGPT Projects용 지시사항으로 변환하기**

```text
첨부한 Gemini 스킬 파일을 ChatGPT Projects 지시사항 형식으로 변환해 줘.
```

## 라이선스

이 프로젝트는 [MIT License](../../LICENSE)에 따라 배포됩니다.
