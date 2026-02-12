# 보령 머드축제 관광 데이터 분석

**2025년 문화체육관광 통계데이터 활용대회 최우수상 수상 프로젝트**

관광 빅데이터와 국민여행조사 등을 활용한 보령 머드축제 관련 동향 탐색 및 관광지 입장객 분석 프로젝트입니다.

---

## 📁 프로젝트 구조

```
├── README.md
├── docs/                    # 문서
│   ├── contest_report.pdf   # 공모전 본 보고서
│   └── summary_report.hwp   # 요약 보고서
├── 01_data_preprocessing.ipynb
├── 02_cluster_analysis.ipynb
├── 03_core_quantitative_analysis.ipynb
├── 04_supplementary_quantitative_analysis.ipynb
├── 05_supplementary_qualitative_analysis.ipynb
├── data/                    # 데이터
│   ├── preprocessing/      # 전처리 결과물
│   ├── processed/          # 분석 최종 산출물 (보령 관광지별 입장객 등)
│   └── ...                  # 원시 데이터 (국민여행조사, 신한카드 등)
└── reference/               # 참고문헌
```

---

## 🛠 실행 환경

- **Python** 3.8+
- **주요 라이브러리**: pandas, numpy, matplotlib, scipy, scikit-learn, statsmodels, kmodes, gower

```bash
pip install pandas numpy matplotlib scipy scikit-learn statsmodels kmodes gower openpyxl pyreadstat
```

노트북은 **프로젝트 루트**를 작업 디렉토리로 두고 실행해야 합니다.  
(Jupyter에서 이 폴더를 연 뒤 01 → 05 순서로 실행하세요.)

- 보고서 원본(공모전 보고서.pdf, 요약 보고서.hwp)은 `docs/`에 영문 파일명으로 복사해 두었습니다.
- 보령 관광지별 결과는 `data/processed/boryeong_attraction_stats.csv`로 저장됩니다.

---

## 📓 분석 흐름

| 순서 | 노트북 | 설명 |
|------|--------|------|
| 1 | `01_data_preprocessing.ipynb` | 국민여행조사 원자료 로드 및 전처리, 군집 분석용 데이터 생성 |
| 2 | `02_cluster_analysis.ipynb` | 지역축제 참여 집단 군집 분석 (Gower 거리, K-Prototypes 등) |
| 3 | `03_core_quantitative_analysis.ipynb` | 신한카드 데이터·축제 일정 연계 등 핵심 정량 분석 |
| 4 | `04_supplementary_quantitative_analysis.ipynb` | 주요관광지점 입장객 통계 등 보조 정량 분석, 보령 관광지별 결과 저장 |
| 5 | `05_supplementary_qualitative_analysis.ipynb` | 보조 정성 분석 |

---

## 📂 원본 데이터 다운로드 (재현 시)

본 저장소에는 용량 및 저작권 이유로 원본 데이터가 포함되어 있지 않습니다.  
분석을 재현하려면 아래 출처에서 데이터를 받아 `data/` 아래에 해당 폴더 구조로 배치하세요.

| 데이터 | 출처 | 저장 경로 |
|--------|------|-----------|
| **국민여행조사** | [관광지식정보시스템](https://know.tour.go.kr/stat/nRawDataDownloadDis19Re.do) → 국민여행조사 > 데이터다운로드 | `data/국민여행조사/2024년_국민여행조사_원자료(국내여행)/2024년 국민여행조사 국내여행 RAWDATA.xlsx` |
| **주요관광지점 입장객 통계** | [관광지식정보시스템](https://know.tour.go.kr/stat/visitStatDis/table.do) → 통계표 조회/다운로드 | `data/주요관광지점 입장객 통계/2024년 주요관광지점 입장객통계(조정대상지).xlsx` |
| **신한카드 데이터** | 2025년 문화체육관광 통계데이터 활용대회 참가 시 제공 | `data/신한카드 데이터_2025문화체육관광통계데이터활용대회/` |
| **충청남도 보령시 관광데이터** | [공공데이터포털](https://www.data.go.kr) (충청남도 보령시 검색) | `data/충청남도 보령시_관광지별관광객현황_*.csv` 등 |
| **기상청 보령시 데이터** | [기상자료개방포털](https://data.kma.go.kr) | `data/기상청데이터_보령/` |
| **문화향수실태조사** | [KOSIS](https://kosis.kr) 등 | `data/문화향수실태조사/` |

- 국민여행조사: 회원가입 후 개인정보·사용목적 입력 필요  
- 신한카드 데이터: 대회 참가팀에 한해 제공되며, 별도 공개 다운로드는 없습니다.

---

## 📄 라이선스 및 출처

- 데이터: 문화체육관광부·한국문화관광연구원 등 공개 통계·조사 자료
- 본 프로젝트는 2025년 문화체육관광 통계데이터 활용대회 출품작이며, 최우수상을 수상하였습니다.
