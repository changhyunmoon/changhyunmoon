# Changhyun Moon

꾸준히 성장하는 백엔드 개발자 문창현입니다.<br>
Java와 Spring을 중심으로 서비스를 개발하며, 화면 구현부터 배포·운영까지 경험을 넓혀가고 있습니다.

## Projects

### 돈독 (Dondok) <a href="https://github.com/prgrms-aibe-devcourse/AIBE5_FinalProject_OIT_BE"><img src="https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white" alt="Repository" /></a>

> 보증금과 지분율로 서로의 습관 유지를 돕는 지분 기반 습관 형성 플랫폼

#### 담당 파트

**⚙️ Backend**

- **JWT 기반 회원 인증**<br>토큰 발급부터 검증, 재발급, 소셜 로그인까지 인증 전반 구현
  - 회원가입 · 로그인 · 로그아웃 - JWT Access/Refresh Token 발급, 쿠키 기반 토큰 전달
  - JWT 인증 필터 - 요청마다 토큰을 검증하고 인증 실패 시 공통 에러 응답 반환
  - Refresh Token 재발급 - 동시 재발급 상황 처리, CSRF 방어 필터 적용
  - Google OAuth2 로그인 - 소셜 로그인 후 일회용 코드로 토큰을 교환하는 방식 설계
- **공통 구조 설계**<br>서비스 전반에서 쓰는 보안 설정과 예외 처리 구조 설계 및 구현
  - Spring Security 설정 - 인증이 필요한 API 범위와 환경(프로필)별 보안 설정 구성
  - 전역 예외 처리 구조 설계 및 구현 - 도메인별 에러 코드와 공통 에러 응답 형식 정의
- **비즈니스 로직 설계 및 구현**<br>방장의 미션 인증 검토와 미처리 인증 자동 판정 로직 구현
  - 방장 미션 인증 승인 · 거절 - 크루원 인증 사진 검토 API, 검토 이력 관리
  - 미션 검토 목록 조회 - 검토 상태별 분류와 건수 제공
  - 미션 자동 인증 스케줄러 - 기한이 지난 미처리 인증을 EXIF 위험도 기반으로 자동 판정
- **테스트 · 문서화**<br>안정적인 협업을 위한 테스트 코드와 API 문서 작성
  - 인증 테스트 - 컨트롤러 · 서비스 · 리포지토리 단위 테스트와 인증 플로우 통합 테스트
  - API 명세서 - 인증 · 회원 · 미션 API 명세 작성 및 에러 코드명 통일
  - Swagger 문서 - 컨트롤러에 @Tag, @Operation 어노테이션 추가

**🚀 Infra**

- **배포 자동화 및 운영 환경 구축**<br>서비스를 중단 없이 배포하고 운영 상태를 확인할 수 있는 환경 구축
  - CI/CD 파이프라인 - GitHub Actions로 빌드부터 배포까지 자동화
  - Blue/Green 무중단 배포 - Docker + Nginx, 헬스체크 후 트래픽 전환
  - 모니터링 - Prometheus + Grafana 구성

---

### UNIBUSK <a href="https://github.com/SWYP12-UNIBUSK/unibusk-backend"><img src="https://img.shields.io/badge/Repository-181717?style=flat-square&logo=github&logoColor=white" alt="Repository" /></a>

> 거리 공연 아티스트와 관객을 연결하는 지도 기반 버스킹 통합 플랫폼

#### 담당 파트

**⚙️ Backend**

- **공연 등록**<br>버스커가 직접 공연 정보를 등록하는 기능 구현
  - 공연 등록 API - 공연 · 공연자 · 이미지 정보를 함께 등록
  - 예외 처리 - 공연 등록 도메인 예외 정의 및 요청 검증
- **공연 장소 검색**<br>장소명으로 버스킹 장소를 찾는 기능 구현
  - 공연 장소 키워드 검색 API - 장소명 기반 검색
  - 키워드 검증 - 빈 값 · 길이 제한 예외 처리
- **공연 장소 데이터 일괄 등록**<br>Excel과 이미지 파일로 전국 버스킹 장소 데이터를 한 번에 등록하는 기능 구현
  - Excel 일괄 등록 - Excel 파일을 읽어 장소 데이터를 자동 저장 (Apache POI)
  - 주소 → 좌표 변환 - Kakao Map API로 장소 주소를 위도·경도로 변환
  - 장소 이미지 일괄 업로드 - Excel과 이미지 파일을 함께 업로드해 장소 이미지 등록
- **API 문서화**<br>프론트엔드 협업을 위한 API 문서 작성
  - Swagger 문서 - 공연 등록 · 장소 검색 API 문서 작성

## Tech Stack

| Category | Stack |
| :-- | :-- |
| **Language** | ![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white) |
| **Backend** | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white) ![Spring Batch](https://img.shields.io/badge/Spring_Batch-6DB33F?style=flat-square&logo=spring&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white) ![OAuth 2.0](https://img.shields.io/badge/OAuth_2.0-34495E?style=flat-square) ![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white) |
| **Data** | ![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat-square&logo=spring&logoColor=white) ![QueryDSL](https://img.shields.io/badge/QueryDSL-0769AD?style=flat-square) ![MyBatis](https://img.shields.io/badge/MyBatis-000000?style=flat-square) ![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white) |
| **Database** | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white) |
| **Frontend** | ![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?style=flat-square&logo=thymeleaf&logoColor=white) ![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=flat-square&logo=jquery&logoColor=white) |
| **Cloud** | ![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square) ![AWS RDS](https://img.shields.io/badge/AWS_RDS-527FFF?style=flat-square) ![AWS S3](https://img.shields.io/badge/AWS_S3-569A31?style=flat-square) |
| **Infra** | ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![Apache HTTP Server](https://img.shields.io/badge/Apache_HTTP_Server-D22128?style=flat-square&logo=apache&logoColor=white) ![Tomcat](https://img.shields.io/badge/Tomcat-F8DC75?style=flat-square&logo=apachetomcat&logoColor=black) |
| **CI/CD** | ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![GitLab CI/CD](https://img.shields.io/badge/GitLab_CI%2FCD-FC6D26?style=flat-square&logo=gitlab&logoColor=white) |
| **Monitoring** | ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) ![Loki](https://img.shields.io/badge/Loki-F46800?style=flat-square&logo=grafana&logoColor=white) ![Spring Boot Actuator](https://img.shields.io/badge/Spring_Boot_Actuator-6DB33F?style=flat-square&logo=springboot&logoColor=white) |
| **Tools** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![DBeaver](https://img.shields.io/badge/DBeaver-382923?style=flat-square&logo=dbeaver&logoColor=white) ![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat-square&logo=figma&logoColor=white) ![Slack](https://img.shields.io/badge/Slack-4A154B?style=flat-square&logo=slack&logoColor=white) ![Discord](https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white) |

## Contact

- Email : [jake123456@naver.com](mailto:jake123456@naver.com)
- GitHub : [github.com/changhyunmoon](https://github.com/changhyunmoon)
