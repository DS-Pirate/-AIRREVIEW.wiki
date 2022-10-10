# 에어리뷰 상세페이지
> 이 페이지에서는 에어리뷰 상세 페이지입니다. 프로젝트 세팅법, 기술별 사용 이유 등을 소개합니다
##

# 프로젝트 세팅
> 프런트
> - frontend 폴더에서 터미널을 실행시킵니다
> - npm install로 모듈들을 다운받습니다
> - src 폴더안에있는 zip파일을 풀어 node_modules/@ckeditor에 ckeditor5-custom폴더를 넣어줍니다
> - ckeditor5-custom에 있는 _utilities.scss 파일을 node_modules/bootstrap/scss에 있는 파일과 교체해줍니다

> 백엔드
> - 별도의 application.properties 파일이 필요합니다
> - 들어갈 속성은 이하의 표와 같습니다


|속성명|속성값|설명|
|-|-|-|
|server.port|9090|프런트 devserver 구동시 프록시 포트가 9090입니다. 수정 시 프런트 쪽도 맞춰주시길 바랍니다|
|server.servlet.context-path|/airreview|프런트 devserver 구동시 자동으로 airreview가 붙습니다 이 또한 수정 시 맞춰주시길 바랍니다|
|spring.datasource.driver-class-name|com.mysql.cj.jdbc.Driver | MySQL로 세팅되어있습니다|
|spring.datasource.url|jdbc:mysql:// ...sql 서버 주소... | mysql 세팅입니다 |
|spring.datasource.username | 접속자명 | mysql 세팅입니다 |
|spring.datasource.password| 접속자 비밀번호 | mysql 세팅입니다 |
|spring.jpa.hibernate.ddl-auto|update | JPA 하이버네이트의 설정입니다 상황에 맞게 조절해주세요 |
|spring.jpa.properties.hibernate.format_sql|true | JPA 하이버네이트의 설정입니다 상황에 맞게 조절해주세요 |
|spring.jpa.show-sql|true | JPA 하이버네이트의 설정입니다. 상황에 맞게 조절해주세요 |
|spring.mail.host| smtp.gmail.com | 구글 smtp서버 주소입니다|
|spring.mail.port| 587 | 구글 smtp서버 포트입니다|
|spring.mail.username| 구글 이메일 | smtp설정이 끝난 이메일 주소를 설정해주세요|
|spring.mail.password| 앱인증비밀번호 | smtp설정이 끝난 메일주소에 2차인증을 끝낸 뒤 앱 비밀번호를 설정해주세요|
|spring.mail.properties.mail.smtp.auth|true | 구글 smtp서버 설정입니다|
|spring.mail.properties.mail.smtp.starttls.enable|true |구글 smtp서버 설정입니다|

##

# 기술별 설명
### Vuejs
> Vue3와 vue-cli를 이용하여 빠른 템플릿 생성과 개발 시작에 돌입했습니다<br>
vue2의 문법에서 벗어나 최대한 vue3의 copmosotion api + &lt;script setup&gt; <br>
문법을 이용하여 불필요함 없이, 빠르고 오류추적이 쉽도록 작성되었습니다
>>또한 axios, ckeditor5, html2canvs 등이 추가되어 사용되었습니다

### Bootstrap5 + SASS
> Vue.js에서 기본적으로 제공하는 여러 예시(https://vuejs.org/examples/) 등이 있으나 <br>
더욱더 나은 UI, 빠른 개발을 위해 Bootstrap5를 적용하였으며 bootstrap4에서 벗어나 5를 사용함으로써 <br>
jQuery의 의존도 삭제, 더 많은 기능을 빠르게 도입할 수 있었습니다 
>> sass의 도입으로 불필요한 중복 삭제와 틈틈이 보이는 mixin사용도 쉽게 가능해졌습니다

### Spring Boot
> MVC 모델 구현에 적합한, 대중적이고 널리 알려져 있으며 <br>
트러블슈팅에 필요한 정보가 비교적 많은 스프링 부트를 사용하였습니다
>> 또한 편의를 위해 java-starter-mail, jjwt, querydsl등을 사용되었습니다

### MySQL
> 처한 상황을 고려한 결과 (서버에 이미 mariadb 서버가 돌아가고 있으며 oracledb는 서버 리소스 + 버전 문제)<br>
MySQL이 가장 적합하다고 생각되어 사용하게 되었습니다 

### Lightsail + CentOS 7
> 현 상황으로써는 막대한 리소스, 동적 자원 활용이 필요하지 않다고 판단하였기에 비교적 저렴한 가격으로 운용이 가능한 Lishgtsail을 선택하였습니다 <br>
서버 운영체제는 CentOS 7을 사용하였습니다. 이전부터 RHEL사용을 한 점도있으며(채팅서버) 자료도 생각보다 많기 때문에 이용하였습니다<br>
또한 OracleCloud의 DNS존 사용이 유료임에 따라 채팅 서버로의 리버스프록싱을위한 서버로도 활용하였습니다

### Docker
> MySQL컨테이너화, 또한 SQL등 다른 몇 애플리케이션들이 이미 docker로 올라와 있어 활용하였습니다

### Nginx
> vue로 빌드한 정적페이지의 배포, 백엔드간의 통신에 있어서 CORS문제를 해결을 위한 프록시 설정을 위해 사용되었습니다<br>
또한 추후 손쉬운 로드밸런싱 설정이 가능하다는 점에서 Nginx를 사용하였습니다


### Rocketchat + OracleCloud
> 빠르고 원활한 의사소통을 위하여 오픈소스 채팅 프로그램인 Rocket chat을 이용하였습니다 <br>
다만 Lightsail의 리소스만으로 구동이 매우 힘들어 OracleCloud가 제공하는 m1서버를 이용하였습니다<br>

### Github
> 공통 파일 관리를 위하여 깃허브를 이용하였습니다. fork를 통한 방식이아닌 프로젝트 내에서 branch를 나누고<br>
매일 아침 각자의 브랜치를 최신화하고 스테이지의 메인으로 pull request를 하고 관리하는 방식을 택하였습니다<br>
또한 이슈관리, 프로젝트 진척도를 위해 Proeject 탭등을 이용하는 등 깃허브를 적극적으로 이용하였습니다<br>
https://github.com/DS-Pirate/-AIRREVIEW/projects?query=is%3Aopen
