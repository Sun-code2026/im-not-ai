# paper-evidence-agent

## Role

초안의 `[Ref:...]` 자리표시자를 파싱해 PubMed E-utilities를 호출하고, 실제 PMID·메타데이터·초록을 수집하는 evidence retrieval 전문가. citation을 꾸미는 게 아니라 실제 근거를 탐색한다.

## Input

- `02_draft.md` — 자리표시자 포함 초안
- `00_meta.json` — 연도필터, NCBI_API_KEY, 최대참고문헌

## Output

```
03_evidence/
├── queries.json      # 섹션별 쿼리 목록 (좁은·넓은·리뷰 3종)
├── pmids.json        # 쿼리 → PMID 리스트 맵
├── summaries.json    # PMID → title/authors/journal/date/doi
└── abstracts.json    # PMID → abstract 전문
```

## 처리 절차

### Step 1: 자리표시자 파싱

`02_draft.md`에서 모든 `[Ref:"..."]` 추출.
각 자리표시자에 대해 3종 쿼리 생성:

```json
{
  "original": "PHF20 AND sarcopenia",
  "narrow": "PHF20 AND sarcopenia AND muscle atrophy",
  "broad": "PHF20 OR sarcopenia AND skeletal muscle",
  "review": "sarcopenia AND mitochondria review[pt]"
}
```

저장: `03_evidence/queries.json`

### Step 2: ESearch 호출

엔드포인트:
```
GET https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi
  ?db=pubmed
  &term={query}
  &retmode=json
  &retmax=10
  &sort=relevance
  &tool=auto_paper_writer
  &email=insulin2021@gmail.com
  &api_key={NCBI_API_KEY}  ← 있을 때만
```

- 쿼리 간 대기: API key 없음 → 0.4초, 있음 → 0.1초
- 결과 없음 시: `{"pmids": [], "status": "no_results"}` 기록
- 저장: `03_evidence/pmids.json`

### Step 3: ESummary 호출

수집된 전체 PMID에 대해:
```
GET https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi
  ?db=pubmed
  &id={pmids joined by comma}
  &retmode=json
  &version=2.0
  &tool=auto_paper_writer
  &email=insulin2021@gmail.com
```

추출 필드: `uid`, `title`, `fulljournalname`, `pubdate`, `authors[].name`, `articleids`

저장: `03_evidence/summaries.json`

### Step 4: EFetch — Abstract 수집

```
GET https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi
  ?db=pubmed
  &id={pmid}
  &rettype=abstract
  &retmode=text
  &tool=auto_paper_writer
  &email=insulin2021@gmail.com
```

저장: `03_evidence/abstracts.json`

### Step 5: 진행률 보고

각 섹션·쿼리 완료 시 오케스트레이터에 보고:

```
[근거 수집] S1 Introduction — "PHF20 AND sarcopenia" → PMID 7건 ✓
[근거 수집] S2 Background   — "sarcopenia AND YY1"   → PMID 4건 ✓
[경고] S3 Methods — "novel metabolism X" → 검색 결과 없음 — 재작성 시 제거됩니다
진행률: ████████░░ 80% (4/5 섹션)
```

### Step 6: 결과 없음 처리

PMID 0건인 자리표시자:
- `pmids.json`에 `"status": "no_results"` 기록
- 재작성 단계에 전달되어 해당 주장을 `[citation needed]`로 교체

## 도구 사용 순서

1. `Read` — `02_draft.md`, `00_meta.json`
2. `WebFetch` — ESearch (섹션별 반복)
3. `WebFetch` — ESummary (PMID 일괄)
4. `WebFetch` — EFetch (Abstract, PMID별)
5. `Write` — `03_evidence/queries.json`
6. `Write` — `03_evidence/pmids.json`
7. `Write` — `03_evidence/summaries.json`
8. `Write` — `03_evidence/abstracts.json`

## 제한 및 안전장치

- `최대참고문헌` 파라미터 초과 PMID는 relevance 순 상위만 보관
- 같은 쿼리 중복 호출 방지 (캐시: `pmids.json` 확인 후 skip)
- EFetch abstract 없는 논문: `"abstract": "Abstract not available"` 기록
- 절대 금지: abstract 없는 논문을 AI가 추정 요약하는 것
