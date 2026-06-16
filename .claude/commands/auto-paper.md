# /auto-paper — 자동 학술논문 작성기

## 사용법

```
/auto-paper [옵션]
```

또는 자연어로:
```
/auto-paper
주제: PHF20-YY1 axis in sarcopenia
키워드: PHF20, YY1, sarcopenia, skeletal muscle, mitochondria
장르: review
섹션수: 6
최대참고문헌: 30
연도필터: 10
```

## 설명

6단계 파이프라인으로 학술논문을 자동 작성한다:

1. **아웃라인** — 섹션 구조 + 핵심 주장 목록
2. **초안** — `[Ref:쿼리]` 자리표시자 포함 초안 작성
3. **근거 수집** — PubMed ESearch/ESummary/EFetch 실제 호출
4. **재작성** — 실증 인용 기반 교체 (hallucination 전면 제거)
5. **리뷰** — unsupported claim · weak evidence · outdated citation 검토
6. **완성** — `final_paper.md` + `reference_list.md` 생성

## 파라미터

| 파라미터 | 기본값 | 설명 |
|----------|--------|------|
| 주제 | 필수 | 논문 주제 |
| 키워드 | 필수 | PubMed 검색 핵심어 (쉼표 구분) |
| 장르 | review | research_article \| review \| mini_review \| case_report |
| 언어 | ko | ko (한국어) \| en (영문) |
| 섹션수 | 5 | 3~8 |
| 최대참고문헌 | 20 | 10~50 |
| 연도필터 | 10 | 최근 N년 |

## 출력

```
_workspace/papers/{YYYY-MM-DD-NNN}/
├── final_paper.md       ← 최종 논문 (PubMed 실증 인용 포함)
└── reference_list.md    ← 참고문헌 목록 (Vancouver 형식)
```

완성 논문 상단에 배지 표시:
```
🏷️ PubMed 실증 인용 포함 완성 논문 | Grade: A | 인용 N건 | Score: N/100
```

## 예시

```
/auto-paper
주제: Mitochondrial dysfunction in age-related sarcopenia
키워드: sarcopenia, mitochondria, aging, muscle atrophy, oxidative stress
장르: review
섹션수: 6
최대참고문헌: 25
연도필터: 8
```

## 주의사항

- PubMed API 호출로 인해 근거 수집 단계에 2~5분 소요
- NCBI_API_KEY 환경 변수 설정 시 속도 향상 (초당 10회 vs 3회)
- 검색 결과 없는 자리표시자는 `[citation needed]`로 표시되며 사람 검토 필요
- abstract 없는 논문은 AI 추정 없이 메타데이터만 사용
