# auto-paper — 자동 학술논문 작성기 v1.0

## 트리거

다음 중 하나가 입력되면 이 스킬을 실행한다:
- "논문 써줘", "논문 작성", "자동 논문", "auto-paper"
- "학술 논문 작성해줘", "리뷰 논문", "연구 논문 작성"
- `/auto-paper [주제]`

## 개요

AI가 문장을 쓰고, PubMed E-utilities가 실제 근거를 대고, Review agent가 unsupported claim을 걷어내는 6단계 파이프라인.

```
입력(주제 + 키워드 + 장르)
    ↓ Phase 1
[paper-outline-agent]  — 섹션 구조 + 주요 주장 목록
    ↓ Phase 2
[paper-draft-agent]    — 초안 작성 (주장마다 [Ref:query] 자리표시자 삽입)
    ↓ Phase 3
[paper-evidence-agent] — PubMed ESearch/ESummary/EFetch 호출 → 실제 PMID 매핑
    ↓ Phase 4
[paper-rewriter-agent] — 실증 인용 기반 재작성 (hallucinated ref 전면 교체)
    ↓ Phase 5
[paper-review-agent]   — unsupported claim · weak evidence · outdated citation 검토
    ↓ Phase 6
오케스트레이터 종합 → final_paper.md + reference_list.md
```

## 철칙

1. **Evidence First** — 실제 PMID 없는 citation 금지. 없으면 [citation needed] 표시.
2. **No Hallucination** — AI가 상상한 논문명·저자·DOI 사용 금지.
3. **Claim-Grounded** — 모든 주장은 수집된 article list 내 논문으로만 뒷받침.
4. **Original vs Review 구분** — 기전 주장에는 원저 우선, 전반 현황에는 리뷰 허용.

## 입력 파라미터

```
주제: [논문 주제 — 필수]
키워드: [PubMed 검색 핵심어, 쉼표 구분 — 필수]
장르: research_article | review | mini_review | case_report  (기본: review)
언어: ko | en  (기본: ko — 한국어 논문)
섹션수: 3~8  (기본: 5)
최대참고문헌: 10~50  (기본: 20)
연도필터: 최근 N년  (기본: 10)
NCBI_API_KEY: [선택 — 없으면 초당 3회 제한 적용]
```

## 6단계 파이프라인 상세

### Phase 0 — 초기화

```
run_id = _workspace/papers/{YYYY-MM-DD-NNN}/
```

파일 구조:
```
_workspace/papers/{run_id}/
├── 00_meta.json          # 입력 파라미터 + run_id
├── 01_outline.json       # 섹션 구조 + 주요 주장 목록
├── 02_draft.md           # 초안 (with [Ref:query] 자리표시자)
├── 03_evidence/
│   ├── queries.json      # 섹션별 PubMed 쿼리 목록
│   ├── pmids.json        # 검색된 PMID 맵
│   ├── summaries.json    # ESummary 결과 (title·authors·journal·date)
│   └── abstracts.json    # EFetch 결과 (abstract 전문)
├── 04_rewrite.md         # 실증 인용 기반 재작성본
├── 05_review.json        # 리뷰 결과 (unsupported·weak·outdated 목록)
├── final_paper.md        # 최종 논문
└── reference_list.md     # 참고문헌 목록 (Vancouver 형식)
```

### Phase 1 — 아웃라인 생성

`paper-outline-agent` 호출:
- 입력: 주제 + 키워드 + 장르 + 섹션수
- 출력: `01_outline.json`

```json
{
  "title": "논문 제목",
  "abstract_plan": "초록 작성 방향",
  "sections": [
    {
      "id": "S1",
      "title": "Introduction",
      "key_claims": [
        {"claim": "주요 주장 1", "evidence_type": "review_or_primary"},
        {"claim": "주요 주장 2", "evidence_type": "primary"}
      ]
    }
  ]
}
```

### Phase 2 — 초안 작성

`paper-draft-agent` 호출:
- 입력: `01_outline.json`
- 출력: `02_draft.md`

초안 규칙:
- 각 주장 뒤에 `[Ref:"{검색 질의}"]` 자리표시자 삽입
- 실제 논문명·저자 사용 금지
- placeholder 형식: `[Ref:"PHF20 AND sarcopenia AND muscle atrophy"]`

### Phase 3 — 근거 수집 (PubMed 연동)

`paper-evidence-agent` 호출:
- 초안을 파싱해 `[Ref:...]` 자리표시자 추출
- 섹션별 3종 쿼리 생성 (좁은·넓은·리뷰 우선)
- NCBI E-utilities 순서대로 호출:

```
ESearch  → PMID 리스트 확보  → 03_evidence/pmids.json
ESummary → title/authors/journal/date → 03_evidence/summaries.json
EFetch   → abstract 전문     → 03_evidence/abstracts.json
```

NCBI API 엔드포인트:
```
BASE = https://eutils.ncbi.nlm.nih.gov/entrez/eutils
tool  = auto_paper_writer
email = insulin2021@gmail.com
```

진행률 보고 형식:
```
[근거 수집 중] S1/Introduction: "PHF20 AND sarcopenia" → PMID 8건 수집 ✓
[근거 수집 중] S2/Background:   "sarcopenia AND YY1"  → PMID 3건 수집 ✓
[경고] S3/Methods: "novel pathway X" → 검색 결과 없음 — 재작성 시 제거됩니다
진행률: ████████░░ 80% (4/5 섹션 완료)
```

### Phase 4 — 실증 인용 재작성

`paper-rewriter-agent` 호출:
- 입력: `02_draft.md` + `03_evidence/` 전체
- 출력: `04_rewrite.md`

재작성 규칙:
- `[Ref:...]` 자리표시자를 실제 PMID 인용으로 교체
- PMID 없는 자리표시자 → 해당 문장에 `[citation needed]` 표시
- 인용 형식: 화면 표시용 `(Park et al., 2024)` + 시스템용 `PMID:12345678`
- abstract 내용을 근거로 주장 보강 허용 (원문 의미 오염 금지)
- article list 외 논문 인용 절대 금지

### Phase 5 — 리뷰

`paper-review-agent` 호출:
- 입력: `04_rewrite.md` + `03_evidence/summaries.json`
- 출력: `05_review.json`

검토 항목:
```json
{
  "unsupported_claims": [...],
  "weak_evidence": [...],
  "citation_mismatch": [...],
  "outdated_citations": [...],
  "overall_score": 0-100,
  "decision": "accept | revise | hold"
}
```

### Phase 6 — 최종 출력

오케스트레이터가 종합 판정:
- `accept` → `final_paper.md` 생성 + `reference_list.md` 생성
- `revise` → Phase 4 재호출 (최대 2회)
- `hold` → 사람 검토 권고 보고서

`final_paper.md` 헤더:
```markdown
<!-- PAPER-SUMMARY
grade: A|B|C|D
pubmed_citations: N건
unsupported_claims: N건
overall_score: N/100
run_id: {run_id}
-->
```

## 오케스트레이터 판정 기준

| 등급 | 조건 | 처리 |
|------|------|------|
| A | unsupported 0건, score ≥ 80 | accept |
| B | unsupported ≤ 2건, score ≥ 60 | accept with note |
| C | unsupported 3~5건 또는 score 40~59 | revise (Phase 4 재호출) |
| D | unsupported > 5건 또는 score < 40 | hold — 사람 검토 |

## PubMed API 제한 및 안전장치

- API key 없음: 초당 3회 → 쿼리 간 0.4초 대기
- API key 있음: 초당 10회 → 쿼리 간 0.1초 대기
- 단일 쿼리 최대 PMID: retmax=10 (기본)
- 캐싱: 동일 쿼리는 세션 내 재사용 (`03_evidence/pmids.json`)
- 실패 시: 3회 재시도 후 "검색 결과 없음" 처리

## 사용 예시

```
/auto-paper
주제: PHF20-YY1 axis in sarcopenia and skeletal muscle atrophy
키워드: PHF20, YY1, sarcopenia, skeletal muscle, mitochondria
장르: review
섹션수: 6
최대참고문헌: 30
연도필터: 10
```
