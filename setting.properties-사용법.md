### 1. setting.properties에 내용 추가
`key = value`

_**플러그인 설정** 주석 아래에 추가해주세요._

### 2. 내용을 불러올 소스에 세팅 클래스를 임포트
`import setting.Setting`

### 3. 내용 불러오는법
`Setting.load().getProperty("key")`