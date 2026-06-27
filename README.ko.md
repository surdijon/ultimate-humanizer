<div align="center">

# Ultimate Humanizer

**Claude Code, Open Code 및 Hermes Agent를 위한 가장 포괄적인 안티-AI-슬롭 스킬.**

[![Version](https://img.shields.io/badge/version-0.2.0-8B5CF6?style=flat-square)]()
[![License](https://img.shields.io/badge/license-MIT-8B5CF6?style=flat-square)]()
[![Patterns](https://img.shields.io/badge/patterns-50-8B5CF6?style=flat-square)]()
[![Agents](https://img.shields.io/badge/Claude%20Code%20-%20Open%20Code%20-%20Hermes-8B5CF6?style=flat-square)]()

> 5개의 오픈소스 프로젝트의 장점을 통합: **blader/humanizer**, **stop-slop**, **Lynote.ai humanize-text**, **Humanizer-zh**, **hallmark**.
> 57개 이상의 원시 패턴을 **50개의 고유 패턴**으로 정리, 우선순위 지정, 2패스 자체 감사, 정량화된 5차원 점수 제공.
> 모든 언어에서 작동. 프랑스어에서 특히 강력함. 시간이 지남에 따라 자동으로 개선됨.

</div>

**언어** : **한국어** | [English](README.md) | [Français](README.fr.md) | [简体中文](README.zh.md) | [Español](README.es.md) | [日本語](README.ja.md) | [Deutsch](README.de.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [العربية](README.ar.md)

---

## 기능

단일 명령으로 모든 텍스트에서 **AI 작성 패턴을 감지하고 제거**하여, 진정한 인간의 글쓰기로 대체합니다. 단순히 "정리"만 하는 것이 아니라, 목소리, 리듬, 의도적인 불완전함을 더합니다.

이 스킬은 **모든 언어**에서 작동합니다. 프랑스어가 가장 풍부한 패턴 라이브러리(전용 구문 카탈로그)를 보유하고 있습니다. 영어는 잘 지원됩니다(P41-P50 및 패턴 적응). 다른 언어는 보편적 개념을 통해 작동합니다.

## 주요 특징

| 특징 | 설명 |
|---------|---------------|
| **50개 패턴** | 40개 범용 + FR/EN 변형이 있는 4개 범용 패턴 + 6 Google 스팸 보호. 중복 없음. 각각 우선순위 지정. |
| **2패스 프로세스** | 패스 1: 감지 및 재작성. 패스 2: 자체 감사 및 점수화. 절대 루프하지 않음. |
| **5차원 점수화** | 직접성, 리듬, 신뢰도, 진정성, 밀도 — 각 1-10점, 객관적 검증 카운터 포함. 기준: >35/50. |
| **자가 진화** | 사용 후 패턴이 기록됨. 10회 사용마다 스킬이 반복 구문을 새 패턴으로 제안할지 묻고(`evolution/proposals.md`에 기록). |
| **음성 보정** | `--voice`와 함께 2-3단락의 작성문을 제공. 스킬이 문장 길이, 어휘 수준, 언어적 특성을 분석하여 사용자의 음성을 재현. |
| **보호 규칙** | 코드, 숫자, 이름, 인용, 마크다운 구조는 절대 수정하지 않음. 프롬프트 인젝션을 방지하는 안티우회 장치. |
| **드라이런 모드** | `--dry-run`은 텍스트를 건드리지 않고 감지된 패턴만 나열. |
| **오류 처리** | 빈 텍스트, 순수 코드 또는 10단어 미만은 감지하여 그대로 둠. |
| **오탐지 방지** | 약한 패턴만 있을 경우(곱따옴표, 고립된 아첨 어조, 제목 대문자) 재작성하지 않음. P20/P27/P18은 약한 패턴으로 표시됨. |
| **범용 언어** | FR, EN, DE, ES, ZH, JA 등 모든 언어에서 작동. 프랑스어가 아닌 입력 언어로 응답. |

## Ultimate Humanizer가 다른 점

| 다른 스킬 | Ultimate Humanizer |
|-------------|-------------------|
| 패턴을 우선순위 없이 나열 | **공격 순서** 정의: P1-P5, P7, P13, P14 우선 |
| 검증 프로세스 없음 | **2패스 자체 감사** + 정량화된 점수 |
| 인간 텍스트도 재작성 | **제로 패턴 감지**: 이미 인간적이면 알려주고 중단 |
| 제한 없음 (무한 루프) | **엄격한 중단**: 최대 2회 반복, 항상 결과 제공 |
| 주관적 점수 | **객관적 카운터**: "메타 코멘트 수(P31): 0 = 8-10점, 3+ = 1-3점" |
| 자기모순 | **자체 일관성**: 스킬이 스스로 실천, 파일에 em dash 0개 |
| 너무 많은 패턴 | **빠른 요약**: "인간이 쓰지 않는 것" 10개 이상 포인트 |
| 코드와 인용 무시 | **명시적 보호 규칙**: 코드, 숫자, 이름, 인용 절대 수정 안 함 |
| 언어 제한 | **범용**: 모든 언어에서 감지, FR 최대, EN 잘 지원 |
| 정적 | **자동 진화**: 로그가 시간이 지남에 따라 새 패턴 제안 |

## 패턴 요약

### 핵심 패턴 (P1-P6) - 높은 우선순위
P1: 중요성 부풀리기 ("plays a crucial role")  
P2: 모호한 네임드로핑 ("featured in Forbes")  
P3: -ing 분석 ("symbolizing...", "reflecting...")  
P4: 홍보성 언어 ("exceptional", "unique")  
P5: 모호한 출처 ("experts believe", "studies show")  
P6: 형식화된 구조 ("Challenges & Perspectives")

### 언어 패턴 (P7-P14) - P7, P13, P14 높은 우선순위
P7: 금지 어휘 (전체 목록: `references/phrases.md`)  
P8: être 동사 회피 ("serves as" → "is")  
P9: 부정 평행 구조 ("it's not just X, it's Y")  
P10: 삼위일체 법칙 (강제 3항목 목록)  
P11: 동의어 순환 (같은 개념을 문장마다 다른 단어로)  
P12: 허위 범위 ("from X to Y" 실제 척도 없음)  
P13: 이분법적 대비 ("it's not X, it's Y" - 18개 변형)  
P14: 허위 주체 ("the data tells us", "the market demands")

### 스타일 패턴 (P15-P24)
P15: Em dash 남용 (텍스트당 최대 1개)  
P16: 과도한 굵게  
P17: 인라인 불릿 제목  
P18: 제목 대문자 (영어 특화)  
P19: 제목 내 이모지  
P20: 곱따옴표 (단독으로는 약한 패턴)  
P21: 하이픈 연결 쌍 ("data-driven")  
P22: 같은 길이의 3개 연속 문장  
P23: 부사 남용 (`references/phrases.md` 참조)  
P24: 과시적 강조 ("Full stop.", "Make no mistake.")

### 필러 패턴 (P25-P31)
P25: 챗봇 흔적 ("Hope this helps!")  
P26: 지식 차단 면책 문구  
P27: 아첨 어조 ("Excellent question!")  
P28: 필러 구문 ("in order to", "it should be noted")  
P29: 헤징 중첩 ("might potentially perhaps")  
P30: 일반적 긍정 결론 ("the future looks bright")  
P31: 메타 코멘터리 ("let's explore", "as we will see")

### 고급 패턴 (P32-P40)
P32: 설득적 권위 인물  
P33: 수사학적 도입 ("Honestly?", "The thing is...")  
P34: 극적 단편화  
P35: 격언 공식 ("X is the language of Y")  
P36: 인공적 펀치라인  
P37: 거리 둔 화자 ("no one designed this")  
P38: 스트립-티즈 부정  
P39: 수사학적 설정 ("What if...?")  
P40: Diff 기반 글쓰기

### 범용 패턴 (P41-P44)
P41: 일반적 도입 ("In today's rapidly evolving landscape")  
P42: Not-only-but-also  
P43: 순서 부사 문자열 ("Moreover, Furthermore, Additionally")  
P44: 필러 공지 ("It is important to note that")

## Google 스팸 보호 (P45-P50)

P45-P50은 Google June 2026 Spam Update의 신호를 대상으로 합니다: 키워드 스터핑, 도시/지역 스터핑, 인공 FAQ, 상호 교환 가능한 콘텐츠, 푸터 SEO 덤프, 얇은 제휴 콘텐츠. 이 패턴들은 Rank & Rent 및 로컬 SEO 사이트를 Google 제재로부터 보호합니다.

| # | 패턴 | 대상 |
|---|------|------|
| P45 | 키워드 스터핑 | 문단당 동일 키워드 3x+ |
| P46 | 도시/지역 스터핑 | 지역 맥락 없이 5+ 도시 나열 |
| P47 | 인공 FAQ | 정확한 키워드를 포함한 질문, 페이지당 8+ |
| P48 | 상호 교환 가능 콘텐츠 | 위치만 다른 페이지 |
| P49 | 푸터 SEO 덤프 | 푸터에 10+ 도시 링크 |
| P50 | 얇은 제휴 | 복사된 판매처 설명, 실제 테스트 없음 |

## 빠른 예제

**Before** (AI): *In today's rapidly evolving landscape, our platform plays a crucial role in helping businesses navigate digital transformation. Moreover, it fosters collaboration between teams. Not only does it save time, but it also reduces errors.*

**After** (human): *Our platform helps businesses with digital transformation. Teams collaborate better. It saves time and reduces errors.*

**제거된 패턴**: P41 (일반적 도입), P1 (중요성 부풀리기), P7 (금지 어휘), P43 (순서 부사), P42 (not-only-but-also)

## 설치

### Claude Code
```bash
mkdir -p ~/.claude/skills/ultimate-humanizer
cp -r ultimate-humanizer/* ~/.claude/skills/ultimate-humanizer/
```
활성화: `/ultimate-humanizer`

### Open Code
```bash
mkdir -p ~/.config/opencode/skills/ultimate-humanizer
cp -r ultimate-humanizer/* ~/.config/opencode/skills/ultimate-humanizer/
```

### Hermes Agent
`SKILL.md`의 내용을 시스템 프롬프트 또는 스킬 설정에 추가하세요.

### 설치 확인
```bash
ls ultimate-humanizer/
# Should show: SKILL.md, README.md, references/, evolution/
```

## 사용법

```bash
/ultimate-humanizer [humanize할 텍스트]
```
또는:
```
Humanize this text: [text]
```

**음성 보정** (선택사항):
```bash
/ultimate-humanizer --voice [2-3 paragraphs of your writing] -- [text to humanize]
```

**드라이런** (재작성 없이 패턴 확인):
```bash
/ultimate-humanizer --dry-run [text]
```

**결과만 보기** (분석 없음):
```
Just the text: [text]
```

## 자동 진화 시스템

스킬은 **별도 설정 없이** 시간이 지남에 따라 개선됩니다:

1. 사용할 때마다 발견된 패턴이 `evolution/log.md`에 기록됨
2. 10회 사용 후 스킬이 질문: *"[phrase] appears in X/10 texts and is not in the 50 patterns. New pattern? (yes/no)"*
3. 예라고 답하면 후보를 `evolution/proposals.md`에 기록
4. 나중에 제안을 검토하고 수동으로 `SKILL.md`에 통합

참조 파일은 절대 자동으로 수정되지 않습니다. 사용자가 결정합니다.

## 파일 구조

```
ultimate-humanizer/
├── SKILL.md                     Core instruction for the AI agent (294 lines)
├── README.md                    This file
├── references/
│   ├── phrases.md               Phrase catalogs: blacklist, agency, contrasts, filler, adverbs, openers
│   ├── patterns.md              50 patterns with detailed before/after (471 lines, FR + EN examples)
│   └── examples.md              3 complete transformations with modifications
├── evolution/
│   ├── log.md                   Auto-generated pattern log
│   ├── stats.md                 Auto-generated pattern statistics
│   └── proposals.md             User-approved candidate patterns
└── LICENSE                      MIT
```

## 크레딧

[SurDijon](https://github.com/SurDijon)이 5개의 훌륭한 오픈소스 프로젝트를 모아 제작:

| 프로젝트 | 저자 | 사용된 부분 |
|---------|--------|---------------|
| [humanizer](https://github.com/blader/humanizer) | blader | 33개 패턴, 2패스 프로세스, 음성 보정 |
| [stop-slop](https://github.com/hvpandya/stop-slop) | Hardik Pandya | 허위 주체, 이분법적 대비, 구문 카탈로그 |
| [humanize-text](https://github.com/LynoteAI/humanize-text) | Lynote.ai | 다단계 파이프라인, 금지 어휘 목록 |
| [Humanizer-zh](https://github.com/Alwayssssssss/Humanizer-zh) | Alwayssssssss | 5차원 점수화, 빠른 체크리스트 |
| [hallmark](https://github.com/togethercomputer/hallmark) | Together AI | 안티패턴 접근법, 슬롭 테스트 게이트 |

---

이 스킬이 더 나은 콘텐츠를 만드는 데 도움이 되었다면: **[github.com/SurDijon/ultimate-humanizer](https://github.com/SurDijon/ultimate-humanizer)에 ⭐를 남겨주세요**.
