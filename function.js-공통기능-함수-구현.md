아래 '비동기' 함수들 중 리스트를 반환하는 함수는 기본적으로 10개의 요소를 반환하도록 설정되어 있습니다:

- `getTopRated()`: `비동기` TMDB의 최고 평점 영화의 리스트를 불러오는 함수
- `getDailyRanking()`: `비동기` 영화진흥위원회의 일별 박스오피스의 리스트를 불러온다
- `getWeeklyRanking(range = 0)`: `비동기` 영화진흥위원회의 주간 박스오피스 리스트를 불러온다 
  - range 값 | 0 : 월-일 / 1 : 금-일 / 2 : 월-목 | 기본값 : 0 (월~일)

- `searchMovieByName()`: `비동기` 영화 이름을 기준으로 TMDB에서 검색한 뒤 포스터 URL, 평점, 줄거리를 추가한다. 
  - 추가한 데이터는 TMDB.posterUrl / TMDB.vote_average / TMDB.overView로 접근 가능하다.

- `addPosterToTopRanking()`: `비동기` function.js 외부에서 영화진흥원의 정보를 받기 위한 API. 
  - 매개변수로는 "day"나 "week"가 필요하며 대소문자는 구분하지 않는다. 
  - day의 경우 `getDailyRanking()`의 값이 `searchMovieByName()` 함수를 거쳐 반환된다. 
  - week의 경우 `getWeeklyRanking(range = 0)`의 값이 `searchMovieByName()` 함수를 거쳐 반환된다. 
  - 해당 함수는 리스트 내의 각 영화마다 한 번의 TMDB API 호출이 발생한다. 
  - 즉 `addPosterToTopRanking("week")`와 같이 호출할 경우 최소 10번 이상의 TMDB API 호출이 발생하게 된다. 
  - 데이터 호출에 따른 지연시간을 방지하기 위해 캐시 처리가 권장된다.

- `findToMovieName`: `비동기` 영화 이름을 기반으로 영화진흥위원회에서 값을 찾은 뒤 포스터 이미지, 줄거리, 평점을 TMDB로부터 요청한다. 
  - 영화진흥위원회의 데이터를 바탕으로 `searchMovieByName()` 함수를 거쳐 값이 반환된다.

- `addSpace`: `내부` 시리즈물 번호 사이를 띄워주는 함수. 
  - TMDB의 영화 이름 검색은 시리즈물에 포함된 시리즈 번호 앞에 띄워쓰기가 없으면 검색이 안된다. 
  - 쿵푸팬더4=X / 쿵푸팬더 4=O. 
  - TMDB에서 데이터를 검색하는 `searchMovieByName()` 함수의 문자열 처리 과정 중에 포함되어 있다.

- `altSearchPoster()`: `비동기` `내부` 구글 커스텀 검색 API. 
  - `searchMovieByName()` 함수, 즉 TMDB에 검색에도 포스터가 나오지 않을 때 실행되며, 자동으로 나무위키의 포스터 데이터를 가져온다.
