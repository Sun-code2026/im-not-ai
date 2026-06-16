# PubMed E-utilities API 가이드

## 기본 정보

- Base URL: `https://eutils.ncbi.nlm.nih.gov/entrez/eutils`
- 필수 파라미터: `tool=auto_paper_writer&email=insulin2021@gmail.com`
- Rate limit: API key 없음 → 초당 3회, API key 있음 → 초당 10회

## ESearch — PMID 검색

```
GET {BASE}/esearch.fcgi?db=pubmed&term={query}&retmode=json&retmax=10&sort=relevance&tool=auto_paper_writer&email=insulin2021@gmail.com
```

응답 파싱:
```json
{ "esearchresult": { "idlist": ["12345678", "23456789"] } }
```

## ESummary — 메타데이터 조회

```
GET {BASE}/esummary.fcgi?db=pubmed&id={pmids}&retmode=json&version=2.0&tool=auto_paper_writer&email=insulin2021@gmail.com
```

응답 파싱:
```json
{
  "result": {
    "12345678": {
      "uid": "12345678",
      "title": "...",
      "fulljournalname": "...",
      "pubdate": "2023 Jan",
      "authors": [{"name": "Kim J"}],
      "articleids": [{"idtype": "doi", "value": "10.xxxx/..."}]
    }
  }
}
```

## EFetch — Abstract 수집

```
GET {BASE}/efetch.fcgi?db=pubmed&id={pmid}&rettype=abstract&retmode=text&tool=auto_paper_writer&email=insulin2021@gmail.com
```

## 3종 쿼리 전략

각 자리표시자마다 3종 쿼리 생성:

| 종류 | 예시 | 목적 |
|------|------|------|
| 좁은 | `PHF20 AND sarcopenia` | 정확도 우선 |
| 넓은 | `PHF20 OR sarcopenia AND skeletal muscle` | 재현율 보완 |
| 리뷰 | `sarcopenia AND mitochondria review[pt]` | 배경 근거 |

## 연도 필터 적용

```
term={query} AND ("{현재연도-N}"[Date - Publication] : "3000"[Date - Publication])
```

## 에러 처리

| 상황 | 처리 |
|------|------|
| HTTP 429 | 1초 대기 후 재시도 (최대 3회) |
| 결과 0건 | status: no_results 기록 |
| abstract 없음 | abstract: "Abstract not available" |
| 네트워크 오류 | 3회 재시도 후 skip |
