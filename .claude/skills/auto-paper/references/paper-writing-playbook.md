# 학술논문 작성 플레이북

## §0 핵심 원칙

1. **Evidence First**: PubMed PMID 없는 주장은 [citation needed]
2. **No Hallucination**: AI가 상상한 논문·저자·DOI 금지
3. **Claim-Grounded**: 수집된 article list 내 논문만 인용
4. **Original > Review**: 기전 주장에는 원저 우선

## §1 장르별 섹션 구조

### review
1. Introduction (배경, 문제 제기, 리뷰 범위)
2. Background (관련 개념, 역학)
3. Mechanisms (분자 기전, 신호 경로)
4. Clinical Implications (임상적 의의, 치료 표적)
5. Future Directions (한계, 향후 연구 방향)
6. Conclusion

### research_article
1. Introduction
2. Materials and Methods
3. Results
4. Discussion
5. Conclusion

### mini_review
1. Introduction
2. Main Topic 1
3. Main Topic 2
4. Conclusion

### case_report
1. Introduction
2. Case Presentation
3. Discussion
4. Conclusion

## §2 자리표시자 작성 기준

| 주장 유형 | 검색식 예시 |
|----------|------------|
| 분자 기전 | `"PHF20 AND YY1 AND transcription"` |
| 질환 연관성 | `"sarcopenia AND insulin resistance"` |
| 역학/유병률 | `"sarcopenia prevalence AND older adults"` |
| 치료/중재 | `"sarcopenia AND exercise intervention"` |
| 리뷰 전반 | `"sarcopenia review[pt] AND 2020:2024[dp]"` |

## §3 인용 우선순위

1. 최신 원저 (5년 이내)
2. 고인용 원저 (1990년대라도 기반 논문)
3. 최신 리뷰 (systematic review / meta-analysis 우선)
4. 오래된 리뷰 (10년+ → 최신 대체 권장)

## §4 [citation needed] 처리 기준

| 상황 | 처리 |
|------|------|
| ESearch 결과 0건 | [citation needed — 검색 결과 없음] |
| Abstract 불일치 | [citation needed — abstract와 주장 불일치] |
| PMID summaries에 없음 | [citation needed — hallucination 경보] |

## §5 참고문헌 형식 (Vancouver)

```
1. Kim SJ, Lee MH, Park JY. Title of the article. J Muscle Res Cell Motil. 2023;44(1):15-28. PMID: 12345678.
2. ...
```

DOI 있는 경우:
```
1. Kim SJ, et al. Title. Journal. 2023;44:15-28. doi:10.1234/jmrc.2023.001. PMID: 12345678.
```

## §6 과장 표현 금지

- "최초로 밝혀진", "완전히 해명된", "확실히 입증된" → 근거 없으면 사용 금지
- "강력히 시사한다", "명백히" → abstract 표현 그대로 따름
- 단일 연구 → "제안된 바 있다", "보고되었다" (단정 금지)
