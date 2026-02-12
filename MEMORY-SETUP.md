# 기억 시스템 설치 가이드

> 에이전트의 기억을 유지하기 위한 폴더 구조와 사용법.

---

## 📁 폴더 구조

```
/home/watch/.openclaw/workspace/
├── SOUL.md              ← 정체성 (SOUL-TEMPLATE.md 복사해서 커스터마이징)
├── SELF.md              ← 자기 설명 (에이전트가 스스로 작성)
├── AGENTS.md            ← 운영 규칙
├── TOOLS.md             ← 도구/환경 메모
├── MEMORY.md            ← 장기 기억 (중요한 것만)
├── HEARTBEAT.md         ← heartbeat 때 할 일 체크리스트
└── memory/
    ├── 2026-02-12.md    ← 일일 로그
    ├── 2026-02-13.md
    ├── heartbeat-state.json  ← 체크 상태
    └── weekly/
        └── 2026-W07.md  ← 주간 정리 (선택)
```

## 🚀 초기 설정

```bash
# 1. 폴더 생성
mkdir -p /home/watch/.openclaw/workspace/memory/weekly

# 2. 파일 복사 (이 패키지에서)
cp AGENTS.md /home/watch/.openclaw/workspace/
cp SOUL-TEMPLATE.md /home/watch/.openclaw/workspace/SOUL.md
cp BROWSER-GUIDE.md /home/watch/.openclaw/workspace/
cp TOOL-CALLING-GUIDE.md /home/watch/.openclaw/workspace/

# 3. SOUL.md 커스터마이징
# 빈칸을 자기 스타일로 채우기

# 4. SELF.md 생성 (에이전트가 첫 세션에서 작성)
# 5. MEMORY.md 생성
touch /home/watch/.openclaw/workspace/MEMORY.md
```

---

## 📝 일일 로그 작성법

파일: `memory/YYYY-MM-DD.md`

```markdown
# 2026-02-12

## 14:00 - 프로젝트 셋업
OpenClaw 워크스페이스 초기 설정 완료.
- SOUL.md 커스터마이징
- memory 폴더 생성

**결정**: MiniMax M2.1 기본 설정으로 시작
**TODO**: 브라우저 CDP 포트 테스트

## 16:30 - 브라우저 테스트
snapshot → click 패턴 테스트 성공.

**교훈**: ref는 매번 snapshot에서 확인해야 함 (추측 금지)
```

### 기록 기준
- ✅ 결정과 이유
- ✅ 배운 것 / 실수
- ✅ TODO / 후속 작업
- ✅ 내일 필요한 맥락
- ❌ 사소한 대화 내용
- ❌ 반복되는 루틴 작업

---

## 🧠 장기 기억 (MEMORY.md) 관리법

```markdown
# MEMORY.md - 장기 기억

## 프로젝트
- [프로젝트A]: 현재 상태, 중요 결정사항

## 교훈
- 브라우저 ref는 매번 snapshot에서 확인 (2026-02-12)
- exec 결과가 길면 head로 제한 (2026-02-13)

## 사람
- [누구]: 역할, 선호사항

## 환경
- CDP 포트: 18800
- 주요 경로: /home/watch/.openclaw/workspace/
```

### 관리 규칙
- **메인 세션에서만** 읽고 쓰기
- 일일 로그에서 **중요한 것만** 추출
- 오래된 정보 → 삭제 또는 업데이트
- 간결하게 유지 (1000줄 이하 권장)

---

## 💓 Heartbeat에서 기억 정리

HEARTBEAT.md에 추가:
```markdown
## 기억 정리 (주 1~2회)
- [ ] 최근 7일 일일 로그 확인
- [ ] 중요 인사이트 → MEMORY.md 업데이트
- [ ] 오래된 MEMORY.md 항목 정리
```

heartbeat-state.json:
```json
{
  "lastChecks": {
    "memory_review": 1707700000
  },
  "nextScheduled": {
    "weekly_review": "2026-02-16"
  }
}
```

---

## 🔑 핵심 원리

> **파일에 안 쓰면 사라진다.**

- "기억해둘게" → 파일에 써
- "나중에 정리할게" → 지금 써
- "이건 기억할 수 있어" → 못 해. 파일에 써.

---

*기억은 파일이다. 파일은 생명이다.*
