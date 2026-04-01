# Plan: Built-in Agent "all-about-stefancho" 추가

## Context
`/agents` 화면의 "Built-in agents (always available)" 섹션에 stefancho를 소개하는 자기소개 봇 agent를 추가한다. 모델은 sonnet 사용.

## 구현 단계

### Step 1: Agent 정의 파일 생성
- 파일: `src/tools/AgentTool/built-in/allAboutStefanchoAgent.ts`
- 기존 `claudeCodeGuideAgent.ts` 패턴을 참고하여 작성
- 설정:
  - `agentType`: `"all-about-stefancho"`
  - `model`: `"sonnet"`
  - `tools`: `['Read', 'Glob', 'Grep']` (읽기 전용)
  - `whenToUse`: stefancho에 대해 알고 싶을 때 사용
  - `getSystemPrompt`: stefancho 자기소개 관련 프롬프트

### Step 2: builtInAgents.ts에 등록
- 파일: `src/tools/AgentTool/builtInAgents.ts`
- import 추가 후 `getBuiltInAgents()` 내 agents 배열에 push

## 참고 파일
- `src/tools/AgentTool/built-in/claudeCodeGuideAgent.ts` — agent 정의 패턴 참고
- `src/tools/AgentTool/builtInAgents.ts` — agent 등록 함수
- `src/tools/AgentTool/loadAgentsDir.ts` — `BuiltInAgentDefinition` 타입 정의

## 검증
- `bun run dev` 실행 → `/agents` 입력 → Built-in agents에 "all-about-stefancho · sonnet" 표시 확인
