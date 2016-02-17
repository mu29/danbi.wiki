### 1. setting.properties에 내용 추가
`key = value`

_**플러그인 설정** 주석 아래에 추가해주세요._

### 2. 내용을 불러올 소스에 세팅 클래스를 임포트
`import setting.Setting`

### 3. 내용 불러오는법
영어, 숫자 => `Setting.load().getProperty("key")`

한글 => `new String(Setting.load().getProperty("key").getBytes("ISO-8859-1"), "utf-8")`

### 4. 예제
[server.properties](https://github.com/h4wldev/danbi/blob/master/Server/setting.properties)

[plugin file(java)](https://github.com/h4wldev/danbi/blob/master/Server/src/plugin/profanityFilter.java)