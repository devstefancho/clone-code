# Voice Toggle Mode: Hold 1초 후 Lock 방식으로 변경

## Context
현재 voice는 space를 계속 hold하고 있어야 녹음이 유지되는 push-to-talk 방식. 
space를 계속 누르고 있는 것이 불편하므로, **1초 이상 hold하면 lock 모드로 전환**되어 space를 떼도 녹음이 유지되고, **space를 다시 누르면 녹음 종료**되도록 변경한다.

## 동작 변경
- **기존**: space hold → 녹음 시작 → space 떼면(auto-repeat 멈추면 200ms 후) 녹음 종료
- **변경**: space hold → 녹음 시작 → **1초 이상 hold하면 lock 모드 진입** → space 떼도 녹음 유지 → **space 다시 누르면 녹음 종료**
  - 1초 미만 hold 후 떼면 기존처럼 녹음 종료 (짧은 tap 동작 유지)

## 수정 파일

### 1. `src/hooks/useVoice.ts` — 핵심 로직
- **새 ref 추가**: `lockedRef = useRef(false)` — lock 모드 여부
- **새 ref 추가**: `holdStartTimeRef = useRef(0)` — hold 시작 시간
- **새 상수**: `LOCK_THRESHOLD_MS = 1000` — lock 전환 기준 시간

#### `handleKeyEvent` 수정 (line ~1022):
- **idle 상태에서 첫 keypress**: `holdStartTimeRef.current = Date.now()` 기록, 녹음 시작
- **recording 상태에서 keypress (auto-repeat)**:
  - `Date.now() - holdStartTimeRef.current >= LOCK_THRESHOLD_MS` 이면 `lockedRef.current = true` 설정
  - 기존처럼 release 타이머 리셋
- **release 타이머 만료 시** (key를 뗐을 때):
  - `lockedRef.current === true`이면 `finishRecording()` 호출하지 않음 (녹음 유지)
  - `lockedRef.current === false`이면 기존대로 `finishRecording()` 호출

#### lock 해제 로직 (handleKeyEvent에 추가):
- **recording + locked 상태에서 새 keypress** (idle→recording이 아닌, gap 후 새 press):
  - `lockedRef.current === true`이고, 이전 release 타이머가 만료된 후 새 keypress가 들어온 경우
  - → `finishRecording()` 호출하여 녹음 종료
  - `lockedRef.current = false` 리셋

#### cleanup 시 리셋:
- `lockedRef.current = false`, `holdStartTimeRef.current = 0`

### 2. `src/hooks/useVoiceIntegration.tsx` — 키 이벤트 핸들러
- **`useVoiceKeybindingHandler`** (line ~468 `handleKeyDown`):
  - lock 모드에서 space를 떼도 recording이 유지되므로, recording 상태에서 space가 다시 눌렸을 때 toggle-off 처리
  - `isHoldActiveRef` 외에 lock 상태도 고려해야 함
  - locked + recording 상태에서 새 space press → `voiceHandleKeyEvent()` 호출 (useVoice에서 finishRecording 처리)

### 3. `src/components/PromptInput/VoiceIndicator.tsx` — (선택) UI 표시
- lock 모드 진입 시 사용자에게 시각적 피드백 (예: indicator 변경)
- 이건 선택사항으로, 핵심 동작 먼저 구현 후 검토

## 구현 순서
1. `useVoice.ts`에 lock 관련 ref/상수 추가
2. `handleKeyEvent`에서 lock 진입/해제 로직 구현
3. release 타이머 만료 시 lock 여부 체크
4. `useVoiceIntegration.tsx`에서 lock 상태의 toggle-off 키 이벤트 처리
5. 테스트

## 검증
1. `bun run dev`로 실행
2. `/voice`로 voice 활성화
3. space 짧게 tap (<1초) → 녹음 시작 후 바로 종료 (기존 동작 유지 확인)
4. space 1초 이상 hold → space 뗌 → 녹음 계속 유지 확인
5. 녹음 유지 중 space 다시 tap → 녹음 종료 확인
