### ❓  요구사항

데이터를 localStorage나 props만으로 관리하기 힘들어 전역으로 관리해줄 방법이 필요함.

### ❗ 선택지

- redux
- reduxToolkit

### ✅  결정

- Redux Toolkit

### 🗣️ 결정이유

1. action type이나 action creator를 따로 생성해주지 않아도 되기 때문에 보일러 플레이트를 줄일 수 있음.
2. immer가 내장되어 있어 mutable 객체를 편리하게 사용할 수 있음.
3. 내장된 redux-thunk를 통해 비동기 처리를 더욱 수월하게 할 수 있음.
4. 유틸리티 함수들이 대부분 포함되어 있어 Redux사용에 추가적인 라이브러리 설치가 필요 없음.