# url crawler
- 네이버 검색 결과의 뉴스 url 수집
- 날짜 범위 지정 가능
- 실행 함수 : crawl_url()

### crawl_url() 설정값
- search_keyword: 검색어
- start_date : 날짜 범위 - 시작일 (YYYY-MM-DD 형식)
- end_date : 날짜 범위 - 종료일 (YYYY-MM-DD 형식)

### results 파일 columns 
- search_keyword : 검색어
- created_date : 뉴스 생성 날짜 (YYYY-MM-DD 형식)
- url : 뉴스 url

### logs 파일 columns 
- crawler_type : 크롤러 타입 (naver_news_url_craler)
- search_keyword : 검색어
- row_count : 수집된 정보 개수
- crawling_duration : 크롤링에 걸린 시간


# text crawler
- 뉴스 본문 text를 비롯한 뉴스 기사의 정보를 수집 
- 실행 함수 : crawl_text()

### crawl_text() 설정값
- keyword : 검색어

### results 파일 columns 
- search_keyword : 검색어
- created_date : 뉴스 생성 날짜 (YYYY-MM-DD 형식)
- created_time : 뉴스 생성 시간 (HH:MM:SS 형식)
- media : 언론사
- title : 뉴스 제목
- text : 뉴스 본문 text
- url : 뉴스 url

### logs 파일 columns 
- crawler_type : 크롤러 타입 (naver_news_text_craler)
- search_keyword : 검색어
- url_count : 입력받은 url 개수
- text_count : 수집된 text 정보 개수
- error_count : 오류 발생한 row 개수
- crawling_duration : 크롤링에 걸린 시간

### errors 파일 columns
- crawler_type : 크롤러 타입 (naver_news_text_craler)
- created_date : 에러가 발생한 뉴스가 만들어진 날짜. 특정 날짜를 기점으로 html 형식이 바뀐 경우도 있기 때문에 수집한다.
- error_message : 에러 메세지
- url : 에러가 발생한 뉴스 url