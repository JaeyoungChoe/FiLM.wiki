## 1. 논문
### 1-1) 논문
- [FinBERT : A Pre-trained Financial Language Representation Model for Financial Text Mining (**Zhuang Liu, 2021**)](https://www.ijcai.org/proceedings/2020/0622.pdf)
- [FinBERT : Financial Sentiment Analysis with Pre-trained Language Models (**Dogu Tan Araci, 2019**)](https://arxiv.org/pdf/1908.10063.pdf)
- [FinBERT: A Pretrained Language Model for Financial Communications (**Yi Yang, 2020**)](https://arxiv.org/pdf/2006.08097.pdf)
### 1-2) 사전학습 데이터
| 사용한 모델 | 데이터 이름 | 크기 정보 | 상세 설명 |
| --- | --- | --- | --- |
| Zhuang Liu 2021 | [CommonCrawlNews](https://commoncrawl.org/) | 밑의 FINWEB과 합쳐서 | 2013.07~2019.12 |
| Zhuang Liu 2021 | [FINWEB](https://www.finweb.com/index.html) | 24GB, 6.38 words | 페이지에 날짜 없음 |
| Zhuang Liu 2021 | [Yahoo Finance](https://finance.yahoo.com/) | 19GB, 4.71B words | (논문발행년도) 최근 4년간 |
| Zhuang Liu 2021 | [Reddit Finance QA](https://www.reddit.com/) | 5GB, 1.62B words |  |
| Dogu Tan Araci 2019 | [TRC2-financial](https://trec.nist.gov/data/reuters/reuters.html) | 46143 docs, 29M words | 금융 키워드 필터링 함 |
| Yi Yang 2020 | [Corporate Reports 10-K & 10-Q](https://www.sec.gov/edgar.shtml) | - | 상장기업 연간보고서 |
| Yi Yang 2020 | [Earnings Call Transcripts](https://seekingalpha.com/) | - | 회사 경영진 및 투자자들의 분기별 컨퍼런스 내용 |
| Yi Yang 2020 | Analyst Reports | - | 정량적 정보 및 분석 제공 |

## 2. 데이터
### 2-1) 크롤링 데이터
| 데이터 이름 | 크기 정보 | 상세 설명 | 논문 데이터 여부 | 
| --- | --- | --- | --- |
| FINWEB | 18.6MB | 8012 articles | Zhuang Liu 2021 |
### 2-2) 데이터 형식
```json
[
    {
        "title" : "제목",
        "contents" : "내용",
        "date" : "날짜",
        "platform" : "플랫폼 : cnn, finweb 등",
        "category" : "카테고리 : 뉴스, 논문 등",
        "url" : "크롤링한 url"
    },
    {
        ...
    }
]
```

## 3. 랩미팅
