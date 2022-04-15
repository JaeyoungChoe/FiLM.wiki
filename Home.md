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

### 1-3) 성능 비교
| 모델 | Financial PhraseBank | FiQA Task 1 |
| --- | --- | --- |
| Zhuang Liu 2021 | 
| Dogu Tan Araci 2019 |
| Yi Yang 2020 |

## 2. 데이터
### 2-1) 크롤링 데이터
| 데이터 이름 | 크기 정보 | 상세 설명 |   
| --- | --- | --- |
| FINWEB | 18.6MB | 8012 articles |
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
