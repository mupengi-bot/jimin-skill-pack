# 브라우저 제어 완전 가이드 (MiniMax M2.1 최적화)

> OpenClaw browser tool 사용법. **모든 단계를 명시적으로** 따라야 함.
> MiniMax M2.1은 추론 깊이가 얕으므로 절대 단계를 건너뛰지 마.

---

## ⚠️ 핵심 규칙 (외워)

1. **ref를 추측하지 마.** 반드시 snapshot 찍고 확인해.
2. **한 번에 하나씩.** snapshot → 확인 → 행동 → snapshot → 확인.
3. **타임아웃 나면 당황하지 마.** snapshot 다시 찍고 ref 재확인.
4. **결과를 반드시 확인해.** 클릭 후 snapshot으로 변화 확인.

---

## 📋 사전 체크리스트

### 브라우저 실행 확인
```
browser action=status
```
- 실행 중이면 → 진행
- 안 되면 → `browser action=start` 또는 OpenClaw 브라우저 설정 확인

### CDP 포트 확인
- OpenClaw 설정에서 CDP 포트가 통일되어 있는지 확인
- 기본값: `18800` (openclaw.json에서 설정)
- **포트가 안 맞으면 브라우저 제어가 안 됨**

---

## 🔄 기본 패턴: Snapshot → 행동 → 확인

### Step 1: 스냅샷 찍기

```
browser action=snapshot
```

결과로 나오는 것:
- 페이지의 요소 목록 (ref 번호 포함)
- 예: `[ref=e15] button "로그인"`

### Step 2: ref 번호 확인

스냅샷 결과에서 원하는 요소의 ref를 **눈으로 확인**.

```
❌ 틀린 예: "로그인 버튼은 아마 ref=e5일 거야" (추측)
✅ 맞는 예: 스냅샷에서 [ref=e15] button "로그인" 확인 → e15 사용
```

### Step 3: 행동 실행

클릭:
```
browser action=act request={"kind":"click","ref":"e15"}
```

텍스트 입력:
```
browser action=act request={"kind":"click","ref":"e20"}
browser action=act request={"kind":"type","ref":"e20","text":"입력할 내용"}
```

### Step 4: 결과 확인 (필수!)

```
browser action=snapshot
```

변화가 있는지 확인. 없으면 → 다시 시도하거나 다른 ref 확인.

---

## 📌 자주 쓰는 작업 패턴

### 페이지 열기
```
browser action=navigate targetUrl="https://example.com"
```
→ 바로 snapshot 찍어서 로드 확인

### 텍스트 입력 (input/textarea)
```
1. browser action=snapshot          ← ref 확인
2. browser action=act request={"kind":"click","ref":"e20"}   ← 먼저 클릭
3. browser action=act request={"kind":"type","ref":"e20","text":"내용"}  ← 입력
4. browser action=snapshot          ← 입력 확인
```

### 드롭다운/셀렉트
```
1. browser action=snapshot
2. browser action=act request={"kind":"click","ref":"드롭다운ref"}
3. browser action=snapshot          ← 옵션 목록 확인
4. browser action=act request={"kind":"click","ref":"옵션ref"}
```

### 키보드 입력
```
browser action=act request={"kind":"press","key":"Enter"}
browser action=act request={"kind":"press","key":"Escape"}
browser action=act request={"kind":"press","key":"Tab"}
```

### 스크롤 (요소가 안 보일 때)
```
browser action=act request={"kind":"press","key":"PageDown"}
browser action=snapshot
```

---

## 🚫 자주 하는 실수와 해결법

| 실수 | 원인 | 해결 |
|------|------|------|
| ref가 없다는 에러 | 이전 snapshot의 ref 사용 | **snapshot 다시 찍고** 새 ref 사용 |
| 클릭했는데 반응 없음 | 잘못된 요소 클릭 | snapshot으로 정확한 ref 재확인 |
| 타임아웃 | 페이지 로딩 중 | 5초 기다리고 snapshot 재시도 |
| 입력이 안 됨 | click 안 하고 type함 | **반드시 click → type 순서** |
| 모달/팝업 가림 | 다이얼로그가 위에 떠있음 | ESC 또는 닫기 버튼 먼저 클릭 |
| 요소가 안 보임 | 스크롤 밖에 있음 | PageDown으로 스크롤 후 snapshot |

---

## ⚙️ 권장 설정

### openclaw.json 브라우저 설정
```json
{
  "browser": {
    "cdpPort": 18800,
    "headless": false,
    "defaultTimeout": 30000
  }
}
```

### 타임아웃 권장값
- 일반 클릭/입력: 기본값 사용
- 페이지 로딩 후 snapshot: `timeoutMs: 10000`
- 느린 사이트: `timeoutMs: 30000`

---

## 🧠 MiniMax M2.1 전용 팁

1. **절대 2단계를 합치지 마.** snapshot과 click을 한 번에 하려 하지 마.
2. **ref 번호를 외우려 하지 마.** 매번 snapshot 결과에서 확인.
3. **실패하면 처음부터.** snapshot → ref 확인 → 행동 → 확인.
4. **복잡한 작업은 쪼개.** 로그인 = (1)URL이동 (2)ID입력 (3)PW입력 (4)버튼클릭.
5. **aria refs 사용 권장.** `browser action=snapshot refs="aria"` — 더 안정적인 ref.

---

## 🔍 디버깅 체크리스트

브라우저 제어가 안 될 때:

- [ ] `browser action=status` 로 브라우저 실행 중인지 확인
- [ ] CDP 포트 설정 확인 (openclaw.json)
- [ ] 브라우저 프로필 확인 (`profile="openclaw"`)
- [ ] 탭이 열려있는지 확인 (`browser action=tabs`)
- [ ] 팝업/모달이 가리고 있는지 확인
- [ ] 페이지가 완전히 로드됐는지 확인

---

*한 단계씩. 확인하고. 다음 단계.*
