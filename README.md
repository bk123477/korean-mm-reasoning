# Korean Multimodal Reasoning Dataset

한국어 멀티모달 리즈닝 SFT(Supervised Fine-Tuning) 데이터셋 생성 파이프라인.

각 서브 데이터셋은 소스가 다르지만, **전처리 → 질문 생성 → 리즈닝 생성 → 품질 재구성** 의 동일한 4단계 파이프라인을 공유한다.

---

## 데이터셋 구성

| 디렉토리 | 소스 설명 |
|---|---|
| `cultural_ground/` | Wikidata 기반 한국 문화 엔티티 이미지 + Cultural Ground 벤치마크 (MCQ / OE) |
| `education/` | 고등학교 교과서 이미지 (국어, 수학, 과학, 사회, 기술가정, 정보 등) |
| `external_knowledge_multimomdal_qa/` | 외부 지식 기반 멀티모달 QA 데이터 |
| `k_viscuit/` | K-Viscuit 벤치마크 (한국 문화 이해 VQA, arXiv 2024) |
| `korean_visual/` | 한국적 영상 이해 데이터 |
| `manual/` | 수동 어노테이션 샘플 |
| `multimodal/` | 한국어 멀티모달 정보검색 데이터 |
| `visualized_data/` | 공공 행정·과학기술·교육·교통 등 15개 분야 한국 정부 공개 시각화 자료 |

---

## 전체 파이프라인

```
┌─────────────────────────────────────────────────────────────┐
│  Step 0. 소스 데이터                                         │
│                                                             │
│  A) 이미지 + 기존 QA 포함  →  cultural_ground, education,  │
│                               k_viscuit, external_knowledge │
│                                                             │
│  B) 이미지만 있음          →  multimodal, visualized_data,  │
│                               korean_visual                 │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  Step 1. 전처리  (preprocessing.py)                         │
│                                                             │
│  - 소스 이미지를 images/part_{N}/{index}.png 으로 정규화    │
│  - 1000장 단위로 part 폴더 분할                              │
│  - 이미지-경로 매핑 테이블 생성 (mapping.jsonl)              │
│  - SFT seed 데이터 JSONL 생성                               │
└──────────────────────────┬──────────────────────────────────┘
                           │
          [소스 타입 B만]  ▼
┌─────────────────────────────────────────────────────────────┐
│  Step 2. 질문 생성  (generate_question.py)  ← 타입 B만      │
│                                                             │
│  - 이미지를 LLM에 전달하여 Q&A 쌍 자동 생성                  │
│  - 단순 OCR / 단일 값 읽기가 아닌 추론 요구 문항 생성         │
│    (비교·집계·추세·다서 종합·제도/문화 지식 활용)            │
│  - 결과: question + ground_truth per image                  │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  Step 3. 리즈닝 생성  (sft_reason*.py)                      │
│                                                             │
│  모델: Qwen3.5-397B (OpenRouter, async 병렬 처리)           │
│                                                             │
│  입력:  이미지 + 질문 + 정답 (+ 리즈닝 워크플로우 템플릿)    │
│  출력:  <REASONING> 내부 추론 </REASONING>                  │
│         + 한국어 최종 응답 (response)                       │
│                                                             │
│  - MCQ / OE (Open-Ended) 유형별 별도 스크립트               │
│  - 실패 항목은 *_failed.jsonl 에 기록                       │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  Step 4. 품질 재구성  (sft_reconstruct.py)                  │
│                                                             │
│  모델: DeepSeek-v3.2 (OpenRouter, async 병렬 처리)          │
│                                                             │
│  품질 검사 항목 (C1~C6):                                     │
│    C1 — 레퍼런스/프롬프트 오염 (reference contamination)    │
│    C3 — 리즈닝 내 비허용 문자 (언어 혼용)                   │
│    C4 — 응답 내 비허용 문자                                 │
│    C5 — 내부 단계 라벨 노출 (phase/step/analysis leak)      │
│    C6 — XML 태그 노출                                       │
│                                                             │
│  - 문제 감지 시 최대 3회 재생성 후 클린 판정                 │
│  - 최종 결과: sft_reconstruct.jsonl                         │
└─────────────────────────────────────────────────────────────┘
```

---

## 최종 레코드 스키마

```jsonc
{
  "image_path":  "../images/part_1/0.png",
  "question":    "<image>\n질문 텍스트...",
  "ground_truth": "A",                       // MCQ: 정답 선택지 / OE: 정답 문자열
  "reasoning":   "내부 추론 과정 (한국어/영어)",
  "response":    "최종 응답 (한국어)",
  "workflow":    "Question-Guided Search (QGS)",
  "detected_issues": { "c1": true, "c3": false, "c4": false, "c5": false, "c6": false },
  "final_issues":    { "c1": false, "c3": false, "c4": false, "c5": false, "c6": false },
  "fixed": true,
  "iterations": 1,
  "status": "fixed"                          // "clean" | "fixed" | "failed"
}
```

---

## 디렉토리 구조 (공통 패턴)

```
<dataset>/
├── data/                    ← 원본 소스 데이터 (이미지 폴더 또는 seed JSONL)
├── images/
│   ├── part_1/              ← 정규화된 이미지 (최대 1000장/폴더)
│   ├── part_2/
│   └── ...
├── generated_samples/
│   ├── sft_reasoning.jsonl       ← Step 3 출력 (리즈닝 포함)
│   ├── sft_reasoning_failed.jsonl
│   ├── sft_reconstruct.jsonl     ← Step 4 출력 (최종 SFT 데이터)
│   └── sft_reconstruct_failed.jsonl
└── src/
    ├── preprocessing.py     ← Step 1
    ├── generate_question.py ← Step 2 (타입 B 소스만)
    ├── sft_reason*.py       ← Step 3
    └── sft_reconstruct.py   ← Step 4
```

---

## 생성량 현황

| 데이터셋 | sft_reconstruct 레코드 수 |
|---|---|
| cultural_ground | ~21,000 |
| education | ~3,050 |
| external_knowledge_multimomdal_qa | ~850 |
| k_viscuit | ~656 |

---

## 환경

```bash
# ~/.env
OPENROUTER_API_KEY="sk-or-..."
```

Step 3/4 스크립트는 모두 `~/.env`에서 API 키를 자동 로드한다.
