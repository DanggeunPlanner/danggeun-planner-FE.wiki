### ❓ 요구사항

SSE 연결 요청 시 헤더에 토큰을 담아서 보내줘야 하나, 계속해서 끊기는 문제가 발생.

### ❗ 해결방안

1. 라이브러리를 사용하지 않고 기본 지원하는 **`EventSource`** 을 사용한다.
2. `**event-source-polyfill**` 을 사용한다.

### ✅  결정

SSE를 연결할 때 header에 안정적으로 토큰을 담아 보내기에 event-source-polyfill 이 더 적합함

### 🗣️ 결정이유

기본 지원하는 **`EventSource`**는 인터넷 익스플로러를 지원하지 않지만, `**event-source-polyfill`은** IE10+, Firefox 3.5+, Chrome 3+, Safari 4+, Opera 12+ 등 다양한 인터넷 브라우저를 지원.