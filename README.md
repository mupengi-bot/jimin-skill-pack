# jimin-skill-pack 🎯

> MiniMax M2.1 + OpenClaw 환경에 최적화된 에이전트 스킬 패키지.
> 브라우저 제어, 도구 호출, 기억 시스템을 **바로 쓸 수 있게** 만든 가이드 모음.

---

## 📦 파일 구성

| 파일 | 설명 |
|------|------|
| **AGENTS.md** | 에이전트 운영 규칙 (세션 시작, 기억, 안전) |
| **SOUL-TEMPLATE.md** | 에이전트 자아 템플릿 (커스터마이징용) |
| **BROWSER-GUIDE.md** | 브라우저 제어 완전 가이드 (MiniMax 최적화) |
| **TOOL-CALLING-GUIDE.md** | 도구 호출 패턴 가이드 |
| **MEMORY-SETUP.md** | 기억 시스템 설치/사용 가이드 |
| **README.md** | 이 파일 |

---

## 🚀 설치 방법

### 1. 파일 복사

```bash
# 워크스페이스로 복사
cp AGENTS.md /home/watch/.openclaw/workspace/
cp SOUL-TEMPLATE.md /home/watch/.openclaw/workspace/SOUL.md

# 가이드 파일도 복사 (참조용)
cp BROWSER-GUIDE.md /home/watch/.openclaw/workspace/
cp TOOL-CALLING-GUIDE.md /home/watch/.openclaw/workspace/
cp MEMORY-SETUP.md /home/watch/.openclaw/workspace/

# 기억 폴더 생성
mkdir -p /home/watch/.openclaw/workspace/memory/weekly
touch /home/watch/.openclaw/workspace/MEMORY.md
```

### 2. SOUL.md 커스터마이징

`SOUL.md`를 열어서 빈칸(`[...]`)을 자기 스타일로 채우기:
- 에이전트 이름
- 역할
- 성격
- 인간 정보

### 3. openclaw.json 설정

`/home/watch/.openclaw/openclaw.json`에 권장 설정:

```json
{
  "model": "minimax/m2.1",
  "browser": {
    "cdpPort": 18800,
    "headless": false,
    "defaultTimeout": 30000
  },
  "agent": {
    "workspaceFiles": [
      "AGENTS.md",
      "TOOLS.md"
    ]
  }
}
```

> ⚠️ openclaw.json 구조는 OpenClaw 버전에 따라 다를 수 있음. `openclaw help` 참조.

### 4. 첫 세션 시작

에이전트에게 말하기:
```
"SOUL.md, AGENTS.md 읽고 세션 시작해. SELF.md 없으면 만들어."
```

---

## 🧠 MiniMax M2.1 최적화 포인트

### 왜 이 패키지가 필요한가

MiniMax M2.1은:
- **코딩 특화** — 코드 생성/수정은 잘함
- **추론 깊이 얕음** — 복잡한 멀티스텝 추론이 약함
- **tool calling 불안정** — 파라미터를 추측하거나 단계를 건너뛰는 경향

### 이 패키지의 해결 방법

1. **모든 단계를 명시적으로** — "알아서 해"가 아니라 step-by-step
2. **ref 추측 금지** — snapshot으로 반드시 확인
3. **한 번에 하나씩** — 동시 호출 금지
4. **결과 확인 필수** — 행동 후 반드시 확인 단계

### 권장 프롬프트 팁

AGENTS.md의 `workspaceFiles`에 포함시켜서 매 세션 자동 로드되게 하면, 
에이전트가 가이드를 참조할 수 있음.

BROWSER-GUIDE.md와 TOOL-CALLING-GUIDE.md는 필요할 때 `Read`로 읽게 해도 됨.

---

## ❓ 문제 해결

| 문제 | 해결 |
|------|------|
| 브라우저 제어 안 됨 | BROWSER-GUIDE.md의 디버깅 체크리스트 확인 |
| tool calling 실패 | TOOL-CALLING-GUIDE.md의 에러 핸들링 참조 |
| 기억이 안 남음 | MEMORY-SETUP.md 따라 폴더/파일 구조 확인 |
| 에이전트가 단계를 건너뜀 | AGENTS.md에 "한 번에 하나씩" 규칙 강조 |

---

## 📝 크레딧

무펭이즘 agent-memory-kit 기반으로 MiniMax M2.1 환경에 맞게 제작.

---

**jimin-skill-pack v1.0** | 2026-02-12
