# 스프링 프로젝트 기초
* 톰캣(tomcat)은 자바로 만든 웹 어플리케이션을 실행시켜주는 웹서버 역할. 톰캣처럼 자바 웹 어플리케이션을 실행시켜주는 프로그램을 WAS(Web Application Server)라고 함.
* 외부 연동 정보는 root-context에서 설정한다.
* XML파일 수정하면 project clean 해주자.(미확실)

# 트러블 슈팅
* web.xml 'cvc-id.3: A field of identity constraint 'web-app-filter-name-uniqueness' matched element 'web-app', but this element 
 does not have a simple type.' 에러 발생
--> xsi:schemaLocation="http://java.sun.com/xml/ns/javaee https://java.sun.com/xml/ns/javaee/web-app_2_5.xsd 에서 java --> Java