
# Restored Claude Code Source


![Preview](preview.png)


  This repository is a restored Claude Code source tree reconstructed primarily from source maps and missing-module backfilling.

  Original source: https://github.com/oboard/claude-code-rev

  It is not the original upstream repository state. Some files were unrecoverable from source maps and have been replaced with compatibility shims or degraded implementations so the
  project can install and run again.

  ## Current status

  - The source tree is restorable and runnable in a local development workflow.
  - `bun install` succeeds.
  - `bun run version` succeeds.
  - `bun run dev` now routes through the restored CLI bootstrap instead of the temporary `dev-entry` shim.
  - `bun run dev --help` shows the full command tree from the restored CLI.
  - A number of modules still contain restoration-time fallbacks, so behavior may differ from the original Claude Code implementation.

  ## Restored so far

  Recent restoration work has recovered several pieces beyond the initial source-map import:

  - the default Bun scripts now start the real CLI bootstrap path
  - bundled skill content for `claude-api` and `verify` has been rewritten from placeholder files into usable reference docs
  - compatibility layers for Chrome MCP and Computer Use MCP now expose realistic tool catalogs and structured degraded-mode responses instead of empty stubs
  - several explicit placeholder resources have been replaced with working fallback prompts for planning and permission-classifier flows

  Remaining gaps are mostly private/native integrations where the original implementation was not recoverable from source maps, so those areas still rely on shims or reduced behavior.

  ## Why this exists

  Source maps do not contain a full original repository:

  - type-only files are often missing
  - build-time generated files may be absent
  - private package wrappers and native bindings may not be recoverable
  - dynamic imports and resource files are frequently incomplete

  This repository fills those gaps enough to produce a usable, runnable restored workspace.

  ## Run

  Requirements:

  - Bun 1.3.5 or newer
  - Node.js 24 or newer

  Install dependencies:

  ```bash
  bun install
  ```

  Run the restored CLI:

  ```bash
  bun run dev
  ```

  Print the restored version:

  ```bash
  bun run version
  ```

  ## 한국어 설명

  # 복원된 Claude Code 소스 코드

  ![Preview](preview.png)

  > 원본 출처: https://github.com/oboard/claude-code-rev

  이 저장소는 Claude Code의 source map을 역공학하여 복원하고, 빠진 모듈을 채워 넣어 만든 소스 코드입니다.

  원본 저장소 그대로는 아닙니다. source map만으로는 복구할 수 없는 파일들이 있어서, 설치와 실행이 가능하도록 호환용 shim이나 간소화된 구현체가 일부 포함되어 있습니다.

  ### 현재 상태

  - 로컬에서 설치하고 실행할 수 있습니다.
  - `bun install` 정상 동작
  - `bun run version` 정상 동작
  - `bun run dev` 실행 시 임시 `dev-entry`가 아닌 실제 CLI bootstrap으로 시작됩니다.
  - `bun run dev --help`로 전체 명령어 목록을 확인할 수 있습니다.
  - 일부 모듈에는 복원 당시의 fallback이 남아 있어서, 원본 Claude Code와 동작이 다를 수 있습니다.

  ### 복원된 내용

  초기 source-map 추출 이후 추가로 복구된 주요 항목:

  - 기본 Bun 스크립트가 실제 CLI bootstrap 경로를 타도록 변경
  - `claude-api`, `verify`의 bundled skill이 placeholder에서 실제 참조 문서로 복원
  - Chrome MCP, Computer Use MCP 호환 레이어가 빈 stub 대신 실제와 유사한 도구 목록과 구조화된 응답을 반환
  - placeholder 리소스 일부가 planning/permission-classifier용 fallback prompt로 교체

  아직 남은 부분은 대부분 private/native 통합 영역으로, source map으로는 완전 복원이 어려워 shim이나 간소화된 동작으로 대체되어 있습니다.

  ### 이 저장소가 존재하는 이유

  source map에는 원본 저장소의 모든 것이 담겨 있지 않습니다:

  - 타입 전용 파일이 빠져 있는 경우가 많음
  - 빌드 시 생성되는 파일이 없을 수 있음
  - private 패키지 래퍼나 native 바인딩은 복구 불가능한 경우가 있음
  - 동적 import나 리소스 파일이 불완전한 경우가 많음

  이 저장소는 이런 빈틈을 메워서 실제로 설치하고 실행할 수 있는 상태로 만드는 것이 목표입니다.

  ### 실행 방법

  필요 환경:

  - Bun 1.3.5 이상
  - Node.js 24 이상

  의존성 설치:

  ```bash
  bun install
  ```

  CLI 실행:

  ```bash
  bun run dev
  ```

  버전 확인:

  ```bash
  bun run version
  ```
