# egovframe-simple-homepage-template
Simple Homepage Template

### Boot 전환
- 홒페이지 접근 주소: http://localhost:8080/sht_webapp/cmm/main/mainPage.do
- 수정 내용

| 파일                        | 내용                                                | 비고            |
|---------------------------|---------------------------------------------------|---------------|
| context-common.xml        | MultipartResolver 타입의 빈이 2개에 대한 primary="true" 처리 | 에러처리          |
| egov-com-servlet.xml      | resources로 복사                                     | boot에서 파일을 인식 |
| application.properties 생성 | context 경로 처리</p> 빈 등록시 중복처리 해결                   | 설정추가          |
| pom.xml                   | boot관련 설정 추가                                      | 설정추가          |
| EgovBootApplication.java  | Boot 기동설정                                         | 설정추가          |

