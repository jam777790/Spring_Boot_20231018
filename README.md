# 🚀 Spring Boot 개발환경 설정 및 테스트

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=java&logoColor=white)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-005F0F?style=for-the-badge&logo=thymeleaf&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)W

---

## 👤 작성자 정보

* **학번:** `20231018`
* **이름:** `이환희`

---

## 📅 주차별 수업 및 실습 내용

### 📌 2주차: Spring Boot 개발 환경 구축 및 기초 URL 매핑

#### 🛠️ 실습 내용

1. **웹 트렌드 분석 및 프레임워크 이해**
   * **Spring Boot의 등장:** 기존 Spring Framework(2004년)의 높은 XML 설정 장벽을 개선하여 자동 환경 설정 및 단순 서블릿 관리 기능 제공 (2014년 등장)
   * **전자정부 표준프레임워크(eGov):** 국내 공공기관 주요 프레임워크로, 최근 5.x 버전부터 Spring Boot 지원 시작
   * **개발 환경:** 기존 Eclipse/IntelliJ 대신 **VS Code** 기반으로 개발 환경 구성

2. **VS Code 기반 Spring Boot 개발 환경 설정**
   * **JDK 설치:** Java 25 LTS (최소 Java 17 이상 권장) 설치 및 `settings.json` 환경변수(`java.jdt.ls.java.home`) 경로 추가
   * **VS Code 필수 확장 모듈:** `Extension Pack for Java`, `Spring Boot Extension Pack` 설치
   * **Spring Initializr 프로젝트 생성:** `Ctrl` + `Shift` + `P` ➡️ Spring Maven Project 생성 (Java, Jar, Spring Boot 3.3.x)
   * **의존성(Dependencies) 추가:** `Spring Boot DevTools`, `Lombok`, `Spring Web`, `Spring Web Services`, `Thymeleaf`, `Spring Data JPA`, `MySQL Driver`

3. **스프링 부트 동작 구조 및 메인 페이지 실행**
   * **서버 및 아키텍처:** 내장 톰캣(Apache Tomcat, 8080 포트) 기반 실행 및 `DispatcherServlet`(Front Controller)을 통한 요청/응답 처리
   * **MVC 패턴 적용:** Controller(흐름 제어) ↔ Model(데이터 전달) ↔ View(Thymeleaf 템플릿 엔진 렌더링)
   * **기본 화면 구동:** `src/main/resources/templates/index.html` 생성 후 localhost:8080 메인 페이지 호출 확인

4. **URL 매핑 및 Controller/Thymeleaf 연동**
   * **`DemoController.java` 작성:** `@Controller`, `@GetMapping("/hello")` 어노테이션을 이용해 URL 경로 매핑 및 `Model` 객체로 데이터 전달 (`model.addAttribute("data", "반갑습니다.")`)
   * **`hello.html` 작성:** Thymeleaf 문법 `<p th:text="${data}"></p>` 사용을 통한 동적 데이터 바인딩 테스트

#### ✏️ [과제 실습] 4개 기술 영역 완성 및 상세 페이지 구현
`/hello2` 매핑 추가:** 컨트롤러에 5개 속성 변수 추가 및 `hello2.html`을 통한 화면 출력 완료

### 💬 느낀점

처음 다뤄보는 Spring Boot와 VS Code의 확장 환경이 익숙지 않았지만, Spring Initializr를 통해 복잡한 XML 설정 없이 손쉽게 웹 프로젝트 생태계를 구축할 수 있어 흥미로웠습니다. 특히 DispatcherServlet과 Thymeleaf가 연동되어 컨트롤러에서 전달한 데이터가 HTML에 동적으로 렌더링되는 과정을 직접 확인하며 웹 MVC 아키텍처의 흐름을 명확하게 이해할 수 있었습니다.

<img width="559" height="243" alt="image" src="https://github.com/user-attachments/assets/4d6a7b90-6fc6-442b-a4b4-d2b2d466fda5" />\

<img width="566" height="264" alt="image" src="https://github.com/user-attachments/assets/1feb1dfd-31db-412b-9aa6-fb342180e3b1" />

<img width="569" height="449" alt="image" src="https://github.com/user-attachments/assets/001071ef-98b3-4961-a44b-5ae382fbbebb" />

<hr />

### 📌 3주차: Spring Boot 기반 개인 포트폴리오(프론트엔드) 구축

#### 🛠️ 실습 내용

1. **웹 트렌드 분석 및 프레임워크 이해**
   * **웹 호스팅 및 견적 분석:** 일반 웹 호스팅(카페24, 아임웹 등)과 맞춤형 VPS/클라우드 호스팅의 차이 이해 및 고객 요구사항별 최적 호스팅 환경 파악
   * **스프링 부트 기술 스택 적합성:** 맞춤형 웹 서비스 개발 및 VPS/클라우드 환경(예: Cafe24 VPS, Java 21, Spring Boot 3.5 기준)에서의 스프링 부트 구조(MVC 및 API 방식) 및 Tomcat WAS/MySQL 연동 구조 이해

2. **개인 포트폴리오 템플릿(Bootstrap 5) 이식**
   * **템플릿 다운로드 및 설정:** TemplateMo 578 (`First Portfolio`, Bootstrap 5 기반 원페이지 템플릿) 활용
   * **정적 자원 및 템플릿 정렬:** `index.html`은 `src/main/resources/templates/` 경로로 이동하고, 정적 자원(`css/`, `js/`, `images/`, `fonts/`)은 `src/main/resources/static/` 하위로 구조화
   * **Thymeleaf URL 매핑 적용:** `index.html` 상단에 `<html xmlns:th="http://www.thymeleaf.org">` 선언 및 상대경로 자원들을 Thymeleaf 문법(`th:href="@{/...}"`, `th:src="@{/...}"`)으로 전환

3. **프로필 수정 및 접근성/버그 개선**
   * **네비게이션 메뉴 한글화:** 네비바 항목(홈페이지, 소개, 기술, 프로젝트, 연락처) 한글화 및 CSS 수정(`--menu-font-size` 조정)을 통한 가시성 확보
   * **HTML 접근성 및 버그 수정:** 개발자 도구(F12)를 통해 Form 요소의 `<label for="...">`와 `<input id="...">` 불일치 버그를 수정하여 스크린 리더 접근성 및 입력창 포커싱 개선
   * **프로필 섹션 커스텀:** Hero 섹션 내 프로필 이미지(`profile.png`) 교체 및 개인 소개 키워드 설정

4. **기술/경험(Services) 섹션 및 정적 상세 페이지 구현**
   * **기술 분야 재구성:** 4가지 관심 분야(웹, AI, 보안, 게임 등)로 세부 영역 재구성 및 Bootstrap Icons(CDN/최신 아이콘 코드)을 통한 시각화
   * **정적 상세 페이지 추가:** 컨트롤러 연동 없이 바로 접근 가능한 `src/main/resources/public/` 경로에 정적 파일(`detailed_web.html` 등)을 생성하여 서비스 상세 연결 구현
   * **외부 링크 보안 처리:** Target 백링크 사용 시 `target="_blank" rel="noopener noreferrer"` 속성을 추가하여 피싱 예방 및 보안 강화

#### ✏️ [과제 실습] 4개 기술 영역 완성 및 상세 페이지 구현
* **기술/경험 아이콘 및 내용 완성:** 웹, AI, 보안, 게임 등 4개 영역의 아이콘 및 설명글 업데이트
* **세부 페이지 추가:** `detailed_web.html`을 참고하여 상세 페이지 작성 및 연동 링크 구축

### 💬 느낀점

<div align="center">
<p>
  <img src="https://github.com/user-attachments/assets/919d250e-3d72-43cd-82ed-90fad87874e0" width="600" alt="Lighthouse 성능 측정 결과 1" />
</p>
<p>
  <img src="https://github.com/user-attachments/assets/36e09ffc-c53a-4f7c-a4c3-9f736c9b083f" width="600" alt="Lighthouse 성능 측정 결과 2" />
</p>

<p>
  <img src="https://github.com/user-attachments/assets/599d07a8-efcb-4bb8-ac40-07bd3a51213e" width="800" alt="분석 결과 1" /><br />
  <img src="https://github.com/user-attachments/assets/b9a27816-0476-4030-95ec-26965af8cab2" width="800" alt="분석 결과 2" /><br />
  <img src="https://github.com/user-attachments/assets/7143043c-6440-4f0a-8dbf-79b4a3ec1a55" width="800" alt="분석 결과 3" /><br />
  <img src="https://github.com/user-attachments/assets/d45ef1ee-9025-4558-ad9e-4b2d824414dd" width="800" alt="분석 결과 4" />
</p>

</div>

<hr />

### 📌 4주차: Spring Boot 데이터베이스 연동 및 테스트

#### 🛠️ 실습 내용

1. **MySQL 데이터베이스 및 JPA 이해**
   * **데이터베이스 트렌드 분석:** Oracle, MySQL과 같은 관계형 데이터베이스(RDB)가 여전히 널리 사용되고 있으며, PostgreSQL, MariaDB, SQLite 등의 오픈소스 DBMS도 함께 활용되고 있음을 학습
   * **MySQL 이해:** 오픈소스 기반의 관계형 데이터베이스로 게시판, 블로그, CMS 등 다양한 웹 서비스에서 활용되는 MySQL의 특징과 활용 분야를 학습
   * **JPA(Java Persistence API):** 객체지향 프로그래밍의 객체와 데이터베이스 테이블을 매핑하는 ORM 기술로, SQL을 직접 작성하지 않고 Java 코드와 메서드를 통해 데이터의 조회·수정·생성·삭제가 가능함을 학습
   * **Hibernate:** JPA의 대표적인 구현체로 데이터베이스와 객체 사이의 매핑 및 영속성 관리를 담당하는 구조를 이해

2. **Spring Boot와 MySQL 데이터베이스 연동**
   * **MySQL 설치 및 데이터베이스 생성:** MySQL Server를 설치하고 `root` 계정을 설정한 후 `spring` 데이터베이스를 생성
   * **MySQL Connector 설정:** `pom.xml`에서 `mysql-connector-j` 의존성을 확인하고 Spring Boot 프로젝트에서 MySQL에 접근할 수 있도록 설정
   * **데이터베이스 접속 정보 설정:** `application.properties`에 데이터베이스 URL, 사용자 계정, 비밀번호, JDBC 드라이버 및 JPA 관련 설정을 추가
   * **데이터베이스 연결 확인:** Spring Boot 프로젝트 실행 후 HikariPool의 연결 완료 메시지를 확인하여 MySQL과 정상적으로 연결되는지 테스트
   * **VS Code MySQL 확장 활용:** VS Code의 데이터베이스 확장 기능을 사용하여 `spring` 데이터베이스에 직접 접속하고 테이블과 데이터를 확인

3. **Spring Boot 프로젝트 계층 구조 분리**
   * 기존 하나의 폴더에서 동작하던 프로젝트를 기능과 역할에 따라 여러 계층으로 분리
   * **Domain(Model):** 데이터베이스 테이블과 매핑되는 엔티티 객체를 관리
   * **Controller:** 사용자의 요청을 받아 처리하고 결과를 반환하는 흐름을 담당
   * **Service:** 데이터 가공 및 주요 비즈니스 로직을 처리
   * **Repository:** 데이터베이스에 접근하고 데이터를 조회·저장하는 기능을 담당
   * **View:** 기존 `templates` 폴더를 유지하여 사용자에게 화면을 출력
   * 계층별 역할을 분리하여 코드의 관리와 유지보수가 용이하도록 프로젝트 구조를 변경

4. **JPA를 활용한 데이터베이스 테스트 페이지 구현**
   * `TestDB.java` 엔티티 클래스를 생성하고 `@Entity`, `@Table`, `@Id`, `@GeneratedValue`, `@Column` 등의 JPA 어노테이션을 사용하여 데이터베이스 테이블과 Java 객체를 연결
   * `TestRepository.java`에서 `JpaRepository`를 상속하여 데이터베이스 제어 기능을 구현
   * `TestService.java`에서 Repository와 연동하여 이름으로 데이터를 조회하는 서비스 로직을 작성
   * Controller에서 `/testdb` URL을 매핑하고 Service를 통해 조회한 데이터를 Model에 전달
   * Thymeleaf 기반 `testdb.html`에서 전달받은 데이터의 ID와 이름을 화면에 출력하여 데이터베이스 연동을 확인

5. **데이터 추가 및 다수 사용자 출력 테스트**
   * VS Code의 MySQL 확장 기능을 이용하여 `testdb` 테이블에 사용자 데이터를 직접 INSERT
   * Spring Boot의 `/testdb` 페이지에서 데이터베이스에 저장된 사용자 정보를 조회하여 정상적으로 출력되는지 확인
   * `JpaRepository`에서 제공하는 `findAll()`, `findById()`, `save()`, `deleteById()`, `count()` 등의 메서드를 학습하여 데이터베이스의 기본적인 CRUD 작업 방식을 이해
   * Thymeleaf의 `th:each` 문법을 활용하여 데이터베이스에서 조회한 여러 사용자를 반복 출력하는 기능을 구현

#### ✏️ [과제 실습] 사용자 정보 수정 및 출력하기

* 기존 `TestDB` 엔티티에 나이와 성별 컬럼을 추가하여 데이터베이스 구조 확장
* MySQL 확장 기능을 활용하여 각 사용자의 정보를 직접 추가
* `INSERT` 문을 활용하여 데이터베이스에 사용자 정보를 저장
* `testdb.html`을 수정하여 추가된 사용자 정보를 웹 화면에 출력

<img width="298" height="277" alt="image" src="https://github.com/user-attachments/assets/f6336856-d75e-4cb7-9ae0-0304158d3634" />
<img width="1263" height="271" alt="image" src="https://github.com/user-attachments/assets/8f5dfdde-1b1c-403f-b5b5-3a6f64c80e2f" />
<img width="253" height="229" alt="image" src="https://github.com/user-attachments/assets/6036d147-05f1-4ab8-bbf8-0715f47fcf39" />

---

# 📌 5주차: Spring Security 기반 로그인/로그아웃 및 비밀번호 암호화

## 🛠️ 실습 내용

### 1. 웹 보안 트렌드 및 인증/인가 이해

* **웹 보안 트렌드:** OWASP Top 10(2025) 기준 접근 제어 실패(A01) 및 인증 실패(A07)가 주요 보안 위험 항목. 해킹 공격의 주요 시작점인 로그인/인증 검사 강화 필요.
* **인증 vs 인가:** 인증(Authentication, "너 누구야?")은 사용자 신원 확인, 인가(Authorization, "너 이거 해도 돼?")는 권한(USER/ADMIN) 검증.
* **비밀번호 저장 및 암호화:** 개인정보 안전성 확보조치 기준에 따라 단방향 해시(BCrypt) 저장. BCrypt는 매번 무작위 Salt(22자)를 자동 생성하여 동일한 비밀번호도 항상 다른 해시 결과로 저장하여 대입 공격을 방지.
* **인증 방식의 변화:** 세션(Session, JSESSIONID 쿠키 기반) ➡️ 토큰(JWT) ➡️ 소셜 로그인(OAuth2) ➡️ 패스키(Passkey).

### 2. 의존성 모듈 추가 및 보안 필터 체인(SecurityFilterChain) 구조

* **의존성(Dependencies) 추가:** `pom.xml`에 `spring-boot-starter-security` 및 `thymeleaf-extras-springsecurity6` 추가.
* **필터 기반 보안:** DispatcherServlet/Controller 도달 전 `SecurityFilterChain` 내의 여러 보안 필터(`CsrfFilter`, `UsernamePasswordAuthenticationFilter`, `LogoutFilter`, `AuthorizationFilter` 등)를 순차 통과하여 인증 및 권한을 검사.

### 3. 스프링 시큐리티 설정 및 회원 관리 아키텍처 구축

* **`SecurityConfig.java` 작성:**
  * `@Bean` 등록으로 `BCryptPasswordEncoder` 암호화 객체 제공.
  * `authorizeHttpRequests`: `/`, `/login`, `/signup`, 정적 리소스(`/css/**`, `/js/**` 등)는 `permitAll()`, 그 외 요청(`anyRequest()`)은 `authenticated()` 지정.
  * `formLogin`: 사용자 정의 로그인 페이지(`/login`), 성공 시 기본 URL(`/`), 실패 시 URL(`/login?error`) 설정.
  * `logout`: `/logout` 요청 시 세션 무효화(`invalidateHttpSession`) 및 `JSESSIONID` 쿠키 삭제 처리.
* **도메인 및 데이터 전달 객체:**
  * `Member.java` (`@Entity`): PK 자동 증가(`@GeneratedValue`), `username` (unique, 필수), BCrypt 암호화 값 `password`, `name`, `role` 필드 구성.
  * `MemberForm.java` (DTO): 화면 input 이름과 바인딩되는 DTO로 엔티티 직접 노출 방지 및 권한 조작 차단.
* **리포지토리 & 서비스:**
  * `MemberRepository.java`: `findByUsername()`, `existsByUsername()` 메소드 선언.
  * `MemberService.java`: `UserDetailsService` 인터페이스 구현, `loadUserByUsername()`을 오버라이딩하여 시큐리티 인증 프로세스와 DB 회원 데이터 연결. 회원가입 시 아이디 중복 체크 및 `passwordEncoder.encode()`로 암호화 후 DB 저장.

### 4. 컨트롤러 및 Thymeleaf 연동 (UI/UX)

* **`MemberController.java` 작성:** `@GetMapping("/login")`, `@GetMapping("/signup")`, `@PostMapping("/signup")` 처리 구현.
* **Thymeleaf Security 태그 사용:**
  * `sec:authorize="isAnonymous()"`: 비로그인 상태 시 로그인 버튼 노출.
  * `sec:authorize="isAuthenticated()"` 및 `sec:authentication="name"`: 로그인 성공 시 사용자 아이디 및 로그아웃 버튼 노출.

---

#### ✏️ [과제 실습]  로그인 기능 개선 및 검증 로직 구현

* **로그인 상태 유지(`remember-me`) 기능 추가**
* **회원가입 비밀번호 확인 검증 로직 구현**

<img width="1918" height="1109" alt="image" src="https://github.com/user-attachments/assets/663bd851-76b8-4eae-875a-a3d965f72fd6" />
<img width="1919" height="1025" alt="image" src="https://github.com/user-attachments/assets/13f55ade-ad5f-46d5-a2ca-5d3b737e2859" />
<img width="640" height="762" alt="image" src="https://github.com/user-attachments/assets/f4ae0ae0-99fd-4277-a784-bbcca905b74b" />
<img width="535" height="860" alt="image" src="https://github.com/user-attachments/assets/7bfe3850-ad75-444f-a650-d237f79c84ef" />
<img width="871" height="212" alt="image" src="https://github.com/user-attachments/assets/041cc66e-0334-4ae6-9b6d-90e26e7418b9" />
<img width="437" height="657" alt="image" src="https://github.com/user-attachments/assets/a7b35e01-3bce-47ec-8e5c-fa093e04cb95" />


# 📌 6주차: Spring Security 기반 권한 관리 및 관리자 페이지 구현

## 🛠️ 실습 내용

### 1. 웹 보안 트렌드 및 접근 제어 이해

* **OWASP Top 10 - 접근 제어 실패(A01):** 로그인한 사용자라도 권한 검사를 누락하면 관리자 페이지 접근, 타인 정보 조회(IDOR), 권한 상승 등의 보안 문제가 발생할 수 있음.
* **인증(Authentication) vs 인가(Authorization):** 인증은 사용자의 신원을 확인하는 과정이며, 인가는 사용자의 역할과 권한에 따라 접근 가능 여부를 검사하는 과정.
* **권한 관리 모델(RBAC):** 역할(Role)을 기반으로 권한을 관리하는 방식으로, `USER`, `MANAGER`, `ADMIN` 등의 역할을 사용하여 접근 권한을 구분.
* **최소 권한 원칙(Least Privilege):** 사용자에게 업무 수행에 필요한 최소한의 권한만 부여하여 보안 사고 발생 시 피해를 최소화.
* **핵심 보안 원칙:** 화면에서 메뉴를 숨기는 것만으로는 보안이 보장되지 않으며, 실제 요청과 기능 실행 단계에서 권한을 검사해야 함.

### 2. Spring Security 권한 제어 구조

* **URL 기반 접근 제어:** `SecurityConfig.java`의 `authorizeHttpRequests()`와 `requestMatchers()`를 사용하여 URL별 접근 권한 설정.
    * `permitAll()`: 누구나 접근 가능.
    * `authenticated()`: 로그인한 사용자만 접근 가능.
    * `hasRole("ADMIN")`: 관리자 권한을 가진 사용자만 접근 가능.
* **메서드 기반 접근 제어:** `@PreAuthorize`를 사용하여 서비스 메서드 실행 직전에 권한 검사.
    * `@EnableMethodSecurity`를 설정 클래스에 추가해야 메서드 보안이 활성화됨.
    * 회원 권한 변경 및 삭제 기능을 관리자 전용으로 제한.
* **이중 보안 구조:** URL 기반 검사와 메서드 기반 검사를 함께 적용하여 URL 설정 오류나 새로운 API 추가 등으로 발생할 수 있는 보안 취약점을 방지.
* **ROLE과 Authority:** `.roles("ADMIN")`은 내부적으로 `ROLE_ADMIN` 권한으로 변환됨. 따라서 `hasRole("ADMIN")`처럼 `ROLE_` 접두사를 제외한 역할 이름을 사용.

### 3. 로그인 사용자 정보 및 마이페이지 구현

* **`MemberService.java`:**
    * `findByUsername()` 메서드를 추가하여 로그인한 사용자의 회원 정보를 조회.
    * `findAll()` 메서드를 추가하여 전체 회원 목록을 조회하고 ID 순서로 정렬.
* **`MemberController.java`:**
    * `@GetMapping("/mypage")`를 사용하여 마이페이지 구현.
    * `Principal` 객체의 `getName()`으로 현재 로그인한 사용자의 아이디를 가져와 회원 정보 조회.
    * URL에 회원 ID를 직접 입력받는 대신 로그인 정보를 사용하여 IDOR 취약점 방지.
* **Thymeleaf Security 태그:**
    * `sec:authorize="isAuthenticated()"`: 로그인한 사용자에게만 내 정보 메뉴 표시.
    * `sec:authorize="hasRole('ADMIN')"`: 관리자에게만 관리자 메뉴 표시.
    * `sec:authentication="name"`: 로그인한 사용자의 아이디 표시.
* **세션 권한 관리:** 데이터베이스에서 회원의 역할을 변경해도 이미 로그인한 세션의 권한은 즉시 바뀌지 않으므로, 변경된 권한을 적용하려면 다시 로그인해야 함.

### 4. 관리자 계정 및 회원 관리 기능 구현

* **관리자 계정 생성:**
    * 회원가입 화면에서 `admin` 계정을 정상적으로 생성.
    * SQL을 이용하여 해당 회원의 `role`을 `ADMIN`으로 변경.
    * 로그아웃 후 다시 로그인하여 관리자 권한 적용 여부 확인.
    * 비밀번호는 BCrypt로 암호화된 값을 사용해야 하므로, 평문 비밀번호를 직접 SQL로 저장하지 않음.
* **`AdminController.java`:**
    * `@RequestMapping("/admin")`을 사용하여 관리자 페이지 URL을 분리.
    * `@GetMapping("/members")`를 통해 `/admin/members`에서 전체 회원 목록 조회.
    * `@PostMapping("/members/{id}/role")`로 회원 권한 변경 처리.
    * `@PostMapping("/members/{id}/delete")`로 회원 삭제 처리.
* **`MemberService.java`의 회원 관리 로직:**
    * `changeRole()` 메서드로 회원 권한 변경.
    * `deleteMember()` 메서드로 회원 삭제.
    * `findById()`를 이용해 회원 존재 여부를 확인한 후 변경 또는 삭제 수행.
    * `save()`는 기존 ID가 있으면 수정하고, 새로운 ID라면 삽입하는 방식으로 동작.
* **권한 화이트리스트(Whitelist):** 허용된 역할을 `USER`, `ADMIN`으로 제한하여 개발자 도구 등을 통해 `MANAGER`와 같은 임의의 값을 전달해도 거부하도록 검증.
* **PRG 패턴(Post-Redirect-Get):** 처리 후 `redirect:/admin/members`로 이동하고 `RedirectAttributes`의 Flash 메시지를 사용하여 새로고침에 따른 중복 요청을 방지.

### 5. URL 및 메서드 기반 보안 적용과 검증

* **URL 접근 제어 설정:** `SecurityConfig.java`에서 `/admin/**` 경로를 관리자 전용으로 제한.

  ```java
  .requestMatchers("/admin/**").hasRole("ADMIN")
  .anyRequest().authenticated()
  ```

* **메서드 보안 적용:** `SecurityConfig.java`에 `@EnableMethodSecurity`를 추가하고, 회원 권한 변경 및 삭제 메서드에 `@PreAuthorize("hasRole('ADMIN')")` 적용.
* **접근 제어 3단계:**
    1. **화면 제어:** `sec:authorize`로 메뉴 표시 여부를 제어.
    2. **URL 제어:** `requestMatchers()`로 컨트롤러 접근을 차단.
    3. **메서드 제어:** `@PreAuthorize`로 핵심 서비스 로직 실행을 차단.
* **접근 결과 검증:**
    * 비로그인 사용자: 관리자 URL 접근 시 로그인 화면으로 리다이렉트(302).
    * `USER`: 관리자 페이지 접근 시 403 Forbidden 응답.
    * `ADMIN`: 관리자 페이지 접근 및 회원 관리 기능 사용 가능.
* **403 접근 거부 페이지:** `templates/error/403.html`을 생성하여 아이디, 권한, 요청 주소 등을 표시하는 접근 거부 화면 구현.
* **예외 상황 검증:** URL 규칙이 누락되더라도 메서드 보안이 회원 권한 변경 및 삭제를 차단하는지 확인.

---

#### ✏️ [과제 실습] 관리자 보호 및 MANAGER 권한 추가

* **관리자 본인 보호 기능 구현**
    * 관리자가 자기 자신의 권한을 `USER`로 변경하거나 계정을 삭제하지 못하도록 제한.
    * `SecurityContextHolder`에서 현재 로그인한 사용자의 아이디를 가져와 대상 회원과 비교.
    * 본인 권한 변경 또는 삭제 시 오류 메시지를 표시하고 작업을 거부.

* **MANAGER 권한 추가**
    * 회원 권한 변경 시 `MANAGER` 역할도 선택할 수 있도록 허용 목록 수정.
    * `/testdb` 경로를 `ADMIN`, `MANAGER`만 접근할 수 있도록 제한하고 `USER`는 접근할 수 없도록 설정.
    * `hasAnyRole("ADMIN", "MANAGER")`를 사용하여 여러 역할에 대한 접근 권한 설정.

* **추가 도전 과제**
    * 회원 목록 메뉴가 `USER`에게 표시되지 않도록 화면 권한 제어 적용.
    * 비로그인 사용자, `USER`, `MANAGER`, `ADMIN` 계정별로 URL 접근 및 기능 실행 결과 검증.

<img width="1919" height="1023" alt="image" src="https://github.com/user-attachments/assets/f94662a1-1c06-40b7-84bc-e17f7f2b39af" />
<img width="516" height="895" alt="image" src="https://github.com/user-attachments/assets/2e34fbf7-ee05-4c01-9b47-80dcac18ae89" />
<img width="1919" height="1027" alt="image" src="https://github.com/user-attachments/assets/a96df1b3-e1b2-4fbb-80e4-e48faa2b1baf" />
<img width="1919" height="1020" alt="image" src="https://github.com/user-attachments/assets/ded5c0ec-a199-4dcb-8a81-0cbfd9174599" />

# 📌 7주차: REST API와 JSON 기반 회원 관리 기능 구현

## 🛠️ 실습 내용

### 1. 웹 개발 트렌드 및 REST API 이해

* **API(Application Programming Interface):** 프로그램끼리 데이터를 주고받기 위한 약속으로, 요청(Request)과 응답(Response)을 통해 데이터를 전달.
* **프론트엔드와 백엔드의 역할 분리:**
    * SSR(Server-Side Rendering): 서버가 Thymeleaf로 HTML을 완성하여 브라우저에 전달.
    * CSR(Client-Side Rendering): 백엔드는 JSON 데이터를 제공하고, 프론트엔드는 React, Vue 등의 기술로 화면을 구성.
    * 관리자 화면은 Thymeleaf를 사용하고, 모바일 앱 및 외부 서비스 연동은 REST API를 사용하는 방식으로 혼용 가능.
* **REST API:** 자원은 URL로 표현하고, 작업은 HTTP 메서드로 구분하는 API 설계 방식.
    * `GET`: 데이터 조회.
    * `POST`: 데이터 생성.
    * `PATCH`: 데이터 일부 수정.
    * `DELETE`: 데이터 삭제.
* **JSON(JavaScript Object Notation):** 서버와 클라이언트 사이에서 데이터를 전달하는 표준 형식.
    * `{}`: 객체.
    * `[]`: 배열.
    * 문자열, 숫자, 불리언(`true`, `false`), `null` 등의 값을 사용.
* **API 테스트 도구:** Postman, 브라우저 개발자 도구(F12), `curl` 등을 사용하여 요청과 응답 확인.

### 2. Spring Boot REST API 구현

* **`MemberApiController.java` 작성:**
    * `@RestController`: HTML 화면 이름 대신 객체나 데이터를 반환하는 컨트롤러.
    * `@RequestMapping("/api")`: 해당 컨트롤러의 모든 URL 앞에 `/api` 경로 적용.
    * `@GetMapping("/hello")`: 첫 번째 API인 `GET /api/hello` 구현.
* **JSON 자동 변환:** `Map<String, Object>` 등의 객체를 반환하면 Spring이 JSON 응답으로 변환.
* **첫 번째 API 테스트:** `/api/hello`에 접속하여 메시지와 현재 시간이 JSON 형식으로 출력되는지 확인.
* **공개 API 설정:** `SecurityConfig.java`에 `/api/hello`를 `permitAll()`로 설정하여 로그인하지 않아도 접근할 수 있도록 구성.

### 3. 응답 DTO를 이용한 개인정보 보호

* **문제점:** `Member` 엔티티를 그대로 반환하면 getter가 제공하는 필드가 JSON으로 노출되어 BCrypt 비밀번호 해시까지 응답에 포함될 수 있음.
* **응답 DTO(Response DTO):** 클라이언트에 전달할 데이터만 별도로 구성하여 불필요한 정보 노출을 방지.
* **`MemberResponse.java` 작성:**
    * `id`, `username`, `name`, `role` 필드만 포함.
    * `password` 필드는 제외.
    * `Member` 엔티티를 응답 DTO로 변환하는 `from()` 메서드 구현.
    * Java `record`를 사용하여 DTO 코드를 간결하게 작성.
* **DTO의 역할 구분:**
    * `Member`: 데이터베이스 저장용 엔티티.
    * `MemberForm`: 회원가입 등 클라이언트에서 서버로 전달하는 요청 DTO.
    * `MemberResponse`: 서버에서 클라이언트로 전달하는 응답 DTO.
* **내 정보 API 구현:** `GET /api/me`에서 `Principal`의 `getName()`으로 로그인한 사용자를 확인하고, `MemberResponse.from(member)`를 반환.
* **보안 핵심:** 데이터베이스 엔티티를 그대로 반환하지 않고 요청과 응답에 적합한 DTO를 각각 사용하여 권한 조작과 개인정보 노출을 방지.

### 4. Postman 테스트 및 API 인증 설정

* **Postman:** 브라우저 외부에서 서버에 직접 API 요청을 보내고, 응답 본문과 HTTP 상태 코드를 확인하는 도구.
* **세션 기반 인증의 한계:** 브라우저는 로그인 후 세션 쿠키를 자동으로 전송하지만, Postman은 별도로 인증 정보를 설정하지 않으면 로그인된 사용자로 인식되지 않음.
* **Basic 인증:** 요청마다 아이디와 비밀번호를 전달하여 사용자를 인증하는 방식.
    * `아이디:비밀번호` 문자열을 Base64로 인코딩하여 전달.
    * Base64는 암호화가 아니므로 실제 서비스에서는 반드시 HTTPS를 사용해야 함.
* **`SecurityConfig.java` 설정:**
    * `httpBasic(Customizer.withDefaults())`: Basic 인증 활성화.
    * `csrf(csrf -> csrf.ignoringRequestMatchers("/api/**"))`: 실습에서 JSON API 경로의 CSRF 검사를 제외.
    * `HttpStatusEntryPoint(HttpStatus.UNAUTHORIZED)`: 인증되지 않은 API 요청에 로그인 화면 리다이렉트 대신 401 응답 반환.
* **인증 테스트:**
    * 인증 정보 없음: `401 Unauthorized`.
    * 올바른 Basic 인증 정보: `200 OK`.
    * 잘못된 비밀번호: `401 Unauthorized`.
* **HTTP 상태 코드 구분:**
    * `302 Found`: 로그인 화면 등으로 리다이렉트.
    * `401 Unauthorized`: 인증 정보가 없거나 올바르지 않음.
    * `403 Forbidden`: 인증은 되었지만 접근 권한이 없음.

### 5. REST API 주소 설계 및 HTTP 상태 코드

* **REST 주소 설계:** URL은 자원을 나타내고, HTTP 메서드는 수행할 작업을 나타냄.

| 기능 | HTTP 메서드 | REST API 주소 |
|---|---|---|
| 회원 목록 조회 | GET | `/api/admin/members` |
| 회원 한 명 조회 | GET | `/api/admin/members/3` |
| 회원 등록 | POST | `/api/admin/members` |
| 회원 권한 변경 | PATCH | `/api/admin/members/3/role` |
| 회원 삭제 | DELETE | `/api/admin/members/3` |

* **주요 HTTP 상태 코드:**
    * `200 OK`: 조회 또는 수정 성공.
    * `201 Created`: 새로운 데이터 생성 성공.
    * `204 No Content`: 작업 성공, 응답 본문 없음.
    * `400 Bad Request`: 잘못된 요청, 중복 아이디 또는 허용되지 않는 권한.
    * `401 Unauthorized`: 인증 실패.
    * `403 Forbidden`: 권한 부족.
    * `404 Not Found`: 요청한 회원이나 자원이 존재하지 않음.
* **`ResponseEntity`:** 응답 본문과 HTTP 상태 코드를 직접 지정할 때 사용.
    * `ResponseEntity.ok(body)`: 200 응답.
    * `ResponseEntity.created(uri).body(body)`: 201 응답 및 `Location` 헤더 설정.
    * `ResponseEntity.noContent().build()`: 204 응답.
    * `ResponseEntity.badRequest().body(error)`: 400 응답.
    * `ResponseEntity.notFound().build()`: 404 응답.

### 6. 관리자 REST API 구현

* **`AdminApiController.java` 작성:**
    * `@RestController`와 `@RequestMapping("/api/admin/members")`를 사용하여 관리자 회원 관리 API 구성.
    * `GET /api/admin/members`: 전체 회원 조회.
    * `GET /api/admin/members/{id}`: 특정 회원 조회.
    * `POST /api/admin/members`: 회원 등록.
    * `PATCH /api/admin/members/{id}/role`: 회원 권한 변경.
    * `DELETE /api/admin/members/{id}`: 회원 삭제.
* **회원 목록 조회:** `MemberService.findAll()`로 조회한 엔티티 목록을 `MemberResponse` 목록으로 변환하여 반환.
* **회원 한 명 조회:** `Optional<Member>`와 `ResponseEntity`를 이용하여 회원이 존재하면 200, 존재하지 않으면 404 응답 반환.
* **회원 등록:**
    * `@RequestBody`를 사용하여 JSON 요청 본문을 `MemberForm` 객체로 변환.
    * 기존 `MemberService.signup()`을 재사용하여 회원가입 처리 및 BCrypt 비밀번호 암호화.
    * 등록 성공 시 201 응답과 `Location` 헤더 반환.
    * 중복 아이디나 필수 입력값 누락 시 400 응답 반환.
* **필수 입력값 검증:** API 요청에는 HTML의 `required` 검사가 자동 적용되지 않으므로 서비스에서 아이디, 비밀번호, 이름 등의 빈 값 검사 수행.
* **요청 DTO를 통한 권한 조작 방지:** `MemberForm`에 `role` 필드가 없으므로 요청 JSON에 `"role": "ADMIN"`을 추가하더라도 해당 값으로 권한을 지정할 수 없음.

### 7. 회원 권한 변경 및 삭제 API

* **`RoleRequest.java` 작성:** 권한 변경 요청 본문인 `{"role": "ADMIN"}`을 전달받는 DTO.
* **`MemberService.changeRole()` 수정:**
    * 반환형을 `void`에서 `Member`로 변경.
    * 권한 변경 후 `memberRepository.save(member)`의 결과를 반환하여 수정된 회원 정보를 응답에 활용.
* **회원 권한 변경:** `PATCH /api/admin/members/{id}/role` 요청으로 권한을 변경하고, 성공 시 변경된 회원 정보를 `MemberResponse`로 반환.
* **회원 삭제:** `DELETE /api/admin/members/{id}` 요청으로 회원을 삭제하고, 성공 시 204 응답 반환.
* **기존 보안 로직 재사용:**
    * `@PreAuthorize("hasRole('ADMIN')")`를 통한 관리자 권한 검사.
    * 허용된 역할만 지정할 수 있도록 화이트리스트 검증.
    * 관리자가 본인의 권한을 변경하거나 계정을 삭제하지 못하도록 본인 보호 로직 적용.
* **오류 응답:** 권한이 허용되지 않거나 회원이 존재하지 않는 경우 등 서비스 검증 과정에서 발생하는 `IllegalArgumentException`을 처리하여 400 응답과 오류 메시지 반환.
* **보안 규칙 추가:** `SecurityConfig.java`에서 `/admin/**`뿐 아니라 `/api/admin/**`에도 `hasRole("ADMIN")`을 적용하여 API 경로를 보호.

### 8. Postman 테스트 및 화면 연동

* **관리자 API 테스트:**
    * 관리자 계정으로 전체 회원 조회: 200.
    * 존재하는 회원 조회: 200.
    * 존재하지 않는 회원 조회: 404.
    * `USER` 계정으로 관리자 API 호출: 403.
    * 정상적인 회원 등록: 201.
    * 중복 아이디 또는 필수값 누락: 400.
    * 정상적인 권한 변경: 200.
    * 허용되지 않은 권한 변경: 400.
    * 관리자 본인의 권한 변경 시도: 400.
    * `USER` 계정의 회원 삭제 시도: 403.
    * 관리자 계정의 회원 삭제 성공: 204.
* **Thymeleaf 화면과 API 연동:**
    * `AdminController.java`에 `/admin/members-api` 경로를 추가하여 API를 사용하는 화면 연결.
    * `templates/admin/members-api.html`에서 `fetch`를 사용하여 서버 API 호출.
    * 회원 등록, 권한 변경, 삭제 등의 결과를 화면에 반영하며 페이지 전체 새로고침 없이 데이터 갱신.
* **인증 방식 비교:**
    * 브라우저의 `fetch`: 로그인 세션 쿠키를 사용.
    * Postman: Basic 인증 정보를 요청에 포함.
    * 서로 다른 인증 방식을 사용해도 동일한 API와 서버의 보안 규칙을 적용받음.

---

#### ✏️ [과제 실습] 회원 검색 API 및 공통 오류 처리 구현

* **회원 검색 API 구현**
    * `GET /api/admin/members?keyword=student` 형태의 검색 API 구현.
    * 아이디 또는 이름에 검색어가 포함된 회원만 조회.
    * `@RequestParam(required = false)`로 선택적 검색어 전달.
    * `findBy...Containing...Or...Containing` 형태의 리포지토리 메서드를 활용하여 검색 기능 구현.
    * 제공된 회원 관리 화면의 검색창과 연동하여 검색 결과 확인.

* **공통 오류 처리 구현**
    * 회원 등록, 수정, 삭제 과정에서 반복되는 `try-catch` 코드를 개선.
    * `@RestControllerAdvice`를 사용하여 API의 오류 처리를 한곳으로 통합.
    * 공통 오류 처리 적용 전후의 응답 상태 코드와 오류 메시지가 동일하게 동작하는지 검증.

* **추가 확인 사항**
    * `/api/hello`부터 `/api/me`, 관리자 API까지 순서대로 테스트.
    * `USER`와 `ADMIN` 계정별 접근 권한 검증.
    * Postman의 요청 메서드, 인증 정보, JSON 본문 및 응답 상태 코드 확인.

<img width="1919" height="1030" alt="image" src="https://github.com/user-attachments/assets/7cb2d160-e8cf-475e-ae25-2ef184813e8e" />
<img width="371" height="378" alt="image" src="https://github.com/user-attachments/assets/f85080be-8a5e-4b8c-9a8d-2f0357fb367b" />

### 📌 9주차: 게시판 CRUD 구현 및 본인 확인

#### 🛠️ 실습 내용

1. **게시판 화면 구성 및 기본 CRUD 기능 구현**
   - **게시판 화면 복사:** 제공된 9주차 게시판 화면 코드를 프로젝트에 복사하여 기본 화면 구성
   - **글쓰기(Create):** 게시글 제목과 내용을 입력하고 데이터베이스에 저장하는 기능 구현
   - **목록 조회(Read):** 등록된 게시글 목록 출력
   - **상세 보기(Read):** 게시글 번호를 이용하여 개별 게시글 상세 내용 조회

2. **게시글 Entity 생성 및 작성자 연결**
   - **Post.java 생성:** `model/domain` 폴더에 게시글 Entity 생성 및 `posts` 테이블 연결 (`@Entity`, `@Table`)
   - **기본 데이터 구성:** 게시글 번호(`id`), 제목(`title`), 내용(`content`), 작성 시간(`createdAt`), 수정 시간(`updatedAt`) 관리
   - **작성자 연결:** `@ManyToOne`, `@JoinColumn`을 활용하여 게시글과 회원 정보 연결
   - **데이터베이스 연관관계:** 회원 1명이 여러 게시글을 작성할 수 있도록 N:1 관계 설정
   - **지연 로딩:** `FetchType.LAZY`를 이용하여 연결된 회원 정보를 필요한 시점에 조회

3. **게시글 수정 및 삭제 기능 구현**
   - **수정(Update):** 기존 게시글의 제목과 내용을 변경하는 기능 구현
   - **삭제(Delete):** 게시글 번호를 이용한 게시글 삭제 처리
   - **작성자 확인 문제:** 다른 사용자의 게시글도 수정·삭제할 수 있는 문제 확인
   - **본인 확인 기능:** 서버에서 로그인 사용자와 게시글 작성자를 비교하여 권한 검증
   - **관리자 권한:** 관리자 계정은 다른 사용자의 게시글도 삭제할 수 있도록 처리

4. **게시판 접근 권한 및 오류 해결**
   - **Spring Security 설정:** 비로그인 사용자도 게시판 목록을 조회할 수 있도록 접근 권한 설정
   - **CSRF 처리:** 게시글 작성 요청 시 `th:action`을 이용한 폼 전송 설정
   - **URL 접근 제어:** `/board/**` 전체 허용 대신 필요한 URL에 한정하여 접근 권한 설정
   - **403 오류 해결:** 작성자가 아닌 사용자의 수정 요청 차단
   - **외래 키(FK):** 게시글 작성 회원 삭제 시 발생하는 데이터베이스 제약 조건 확인

#### ✏️ [과제 실습] 조회수 및 내가 쓴 글 모아 보기

- **조회수 기능:** 게시글 상세 페이지 접근 시 조회수 증가 기능 추가
- **내가 쓴 글 모아 보기:** 로그인한 사용자가 작성한 게시글만 별도로 조회하는 기능 구현
- **전체 테스트:** 비로그인 목록 조회 → 글쓰기 → 수정 → 다른 사용자의 글 수정 시 403 확인 → 관리자 삭제 순서로 테스트

<img width="1914" height="1111" alt="image" src="https://github.com/user-attachments/assets/86ce2687-f7b4-48de-b001-bd2bbce34a5d" />
<img width="1919" height="1030" alt="image" src="https://github.com/user-attachments/assets/0816f742-bccd-4cef-8d8c-f941b93c050d" />
<img width="1919" height="1029" alt="image" src="https://github.com/user-attachments/assets/b2d50e25-6dd6-4979-9264-07dee580a307" />

---

### 📌 10주차: 게시판 페이징, 검색 및 댓글 기능 구현

#### 🛠️ 실습 내용

1. **게시판 페이징(Paging) 기능 구현**
   - **제공 코드 복사:** 10주차 제공 화면 및 테스트 게시글 105개 데이터 적용
   - **게시글 페이징:** 게시글이 많아질 때 한 화면에 모든 글이 출력되는 문제 해결
   - **Page 객체 활용:** Spring Data JPA의 `Page`를 이용한 페이지별 게시글 조회
   - **페이지 이동:** 이전 페이지, 다음 페이지 및 페이지 번호 출력
   - **화면 연동:** `board/list.html`에 페이지 정보(`page`) 전달
   - **게시글 정렬:** 최신 게시글 순으로 목록 출력

2. **키워드 기반 게시글 검색 기능 구현**
   - **검색 기능:** 제목 및 내용 등을 기준으로 원하는 게시글 검색
   - **검색 조건 처리:** 검색어에 따라 데이터베이스 조회 결과 변경
   - **검색 결과 페이징:** 검색된 게시글도 페이지 단위로 나누어 출력
   - **검색어 유지:** 페이지 이동 후에도 기존 검색어 유지
   - **화면 연동:** Controller에서 `keyword` 값을 전달하여 검색창에 검색 조건 표시

3. **댓글 작성 기능 구현**
   - **Comment.java 생성:** `model/domain` 폴더에 댓글 Entity 생성 및 `comments` 테이블 연결
   - **댓글 데이터 구성:** 댓글 번호(`id`), 내용(`content`), 작성자 및 작성 시간 관리
   - **댓글 연관관계:** 게시글과 댓글의 연관관계 설정
   - **댓글 작성:** 게시글 상세 화면에서 댓글 입력 및 저장
   - **댓글 목록:** 특정 게시글에 작성된 댓글 목록 조회
   - **화면 연동:** `board/detail.html`에 `comments` 데이터를 전달하여 댓글 영역 출력

4. **댓글 삭제 및 데이터 정리**
   - **댓글 삭제:** 작성된 댓글을 삭제하는 기능 구현
   - **삭제 권한:** 댓글 작성자 및 권한에 따른 삭제 처리
   - **연관 데이터 삭제:** 댓글이 존재하는 게시글 삭제 시 발생하는 외래 키 문제 해결
   - **Cascade 설정:** 게시글 삭제 시 연결된 댓글도 함께 삭제되도록 연관관계 설정
   - **전체 테스트:** 게시글 페이징 → 검색 → 댓글 작성 → 댓글 삭제 → 게시글 삭제 순서로 확인

#### ✏️ [과제 실습] 내가 쓴 글 페이징 및 작성자로 검색

- **내가 쓴 글 페이징:** 로그인한 사용자가 작성한 게시글을 페이지 단위로 조회
- **작성자 검색:** 작성자 정보를 기준으로 게시글 검색 기능 추가
- **검색 및 페이징 연동:** 검색 결과에 페이징 기능 적용
- **최종 점검:** 게시글 목록, 검색, 댓글 작성 및 삭제 기능 정상 작동 확인

<img width="1919" height="1029" alt="image" src="https://github.com/user-attachments/assets/a678d5fc-2fd5-43d5-a4bf-09fe0a63e4f5" />
<img width="1919" height="1028" alt="image" src="https://github.com/user-attachments/assets/5a92db03-2517-4048-a6d8-91ce6863ce60" />
<img width="1919" height="1027" alt="image" src="https://github.com/user-attachments/assets/e81aed49-8407-46ed-bfee-e53069a4070d" />

---

### 📌 11주차: 파일 업로드, 신청 바구니 및 트랜잭션 구현

#### 🛠️ 실습 내용

1. **기존 게시판을 모집글 시스템으로 확장**
   - **제공 코드 복사:** 기존 게시판을 특강 및 스터디 모집글 형태로 확장
   - **모집 정원 설정:** 모집글별 최대 신청 인원(`capacity`) 관리
   - **남은 자리 계산:** 모집 정원에서 현재 신청 인원을 제외하여 남은 자리 확인
   - **신청 인원 관리:** 현재 신청 인원(`appliedCount`) 관리
   - **모집 상태 확인:** 남은 자리에 따라 모집 가능 여부 표시

2. **포스터 이미지 파일 업로드 구현**
   - **파일 업로드:** `MultipartFile`을 이용한 모집 포스터 이미지 첨부
   - **파일 저장:** 업로드된 이미지를 서버의 `uploads` 폴더에 저장
   - **파일 관리:** 업로드된 파일의 이름 및 저장 경로 관리
   - **이미지 출력:** 저장된 포스터 이미지를 모집글 상세 화면에 표시
   - **업로드 오류 해결:** 사진이 정상적으로 업로드되지 않는 문제 확인 및 수정
   - **Git 관리:** `.gitignore`에 `uploads/`를 추가하여 업로드 이미지 파일은 Git에 포함하지 않도록 설정

3. **세션(Session) 기반 신청 바구니 구현**
   - **신청 바구니:** 사용자가 원하는 모집글을 임시로 담을 수 있는 기능 구현
   - **세션 활용:** `HttpSession`을 이용하여 사용자별 신청 목록 관리
   - **모집글 추가:** 모집글을 신청 바구니에 추가
   - **모집글 제거:** 바구니에 담긴 모집글 삭제
   - **신청 내역 조회:** 로그인한 사용자의 신청 내역 확인
   - **신청 데이터 관리:** `Enrollment.java` Entity를 생성하여 회원과 모집글의 신청 관계 관리

4. **신청 확정 및 트랜잭션 처리**
   - **신청 확정:** 신청 바구니에 담긴 모집글을 한 번에 신청하는 기능 구현
   - **중복 신청 확인:** 이미 신청한 모집글인지 검사
   - **모집 정원 확인:** 신청 확정 시 남은 자리가 있는지 재확인
   - **신청 내역 저장:** `EnrollmentRepository`를 이용하여 신청 데이터 저장
   - **일부 신청 문제:** 여러 모집글 중 일부만 신청되는 문제 확인
   - **트랜잭션 적용:** `@Transactional`을 이용하여 신청 작업 전체를 하나의 작업 단위로 처리
   - **롤백(Rollback):** 하나라도 실패하면 전체 신청 내역을 취소하여 데이터 일관성 유지

#### ✏️ [과제 실습] 신청 취소 및 신청자가 있는 모집글 삭제 정리

- **신청 취소:** 기존 신청 내역을 취소하고 모집글의 남은 자리 복구
- **모집글 삭제 제한:** 신청자가 있는 모집글은 삭제하지 못하도록 처리
- **회원 삭제 제한:** 신청 내역이 존재하는 회원 삭제 방지
- **포스터 파일 삭제:** 신청자가 없는 모집글 삭제 시 연결된 포스터 파일도 함께 삭제
- **삭제 오류 처리:** 외래 키(FK) 제약 조건으로 발생하는 오류를 안내 메시지로 처리
- **최종 테스트:** 신청 취소 → 신청자가 있는 모집글 삭제 제한 → 신청자가 없는 모집글 삭제 및 포스터 파일 정리 확인

<img width="1919" height="1032" alt="image" src="https://github.com/user-attachments/assets/948806a6-bcd4-47ed-a46e-35e2a0c0ca1d" />
<img width="1916" height="1023" alt="image" src="https://github.com/user-attachments/assets/3d498858-323d-4d3e-8de9-d68fb3700957" />
<img width="1919" height="711" alt="image" src="https://github.com/user-attachments/assets/74290b65-b08f-4924-98d1-5214804b5e2a" />

---

### 📌 12주차: WebSocket 및 STOMP 기반 실시간 알림 구현

#### 🛠️ 실습 내용

1. **WebSocket 및 STOMP 개발 환경 설정**
   - **의존성 추가:** `pom.xml`에 `spring-boot-starter-websocket` 추가
   - **Maven 업데이트:** 의존성 추가 후 Maven 프로젝트 다시 불러오기
   - **WebSocket 설정:** 제공된 `WebSocketConfig.java` 파일을 프로젝트 `config` 폴더에 추가
   - **연결 주소 설정:** `registry.addEndpoint("/ws")`를 이용하여 WebSocket 연결 주소 지정
   - **메시지 브로커 설정:** `registry.enableSimpleBroker("/topic", "/queue")`를 이용하여 메시지 전달 경로 설정
   - **애플리케이션 경로:** `registry.setApplicationDestinationPrefixes("/app")` 설정
   - **사용자별 경로:** `registry.setUserDestinationPrefix("/user")` 설정

2. **모집글 남은 자리 실시간 알림 구현**
   - **실시간 통신:** WebSocket을 활용하여 서버와 브라우저 간 양방향 통신 구성
   - **메시지 전송:** `SimpMessagingTemplate`을 이용한 서버 측 메시지 전달
   - **SeatMessage.java 생성:** 모집글의 현재 신청 인원 및 남은 자리 정보를 전달하는 메시지 객체 구성
   - **메시지 구독:** `/topic/seats` 경로를 구독하여 모집 현황 변경 정보 수신
   - **실시간 갱신:** 사용자가 신청하면 모집 인원과 남은 자리 정보가 변경되도록 처리
   - **화면 반영:** 페이지 새로고침 없이 변경된 모집 현황 표시

3. **신청 및 댓글 관련 실시간 알림 구현**
   - **Notification.java 생성:** 사용자에게 전달할 알림 데이터 객체 구성
   - **개인 알림:** `/user/queue/notifications` 경로를 활용하여 특정 사용자에게 알림 전달
   - **신청 알림:** 다른 사용자가 모집글에 신청하면 해당 모집글 작성자에게 알림 전달
   - **알림 내용 구성:** 신청자 이름, 모집글 제목 및 현재 신청 인원 등의 정보 전달
   - **중복 알림 방지:** 자신의 모집글에 직접 신청한 경우 불필요한 알림 생략
   - **브라우저 연동:** JavaScript를 이용하여 WebSocket 연결 및 메시지 수신 처리

4. **이벤트 발행 및 트랜잭션 연동**
   - **이벤트 발행:** `ApplicationEventPublisher`를 이용하여 신청 관련 이벤트 전달
   - **RealtimeNotifier.java:** 이벤트를 수신하고 실시간 메시지를 전송하는 역할 수행
   - **EnrollmentService.java:** 신청 확정 과정에서 신청 현황 및 알림 이벤트 발행
   - **트랜잭션 연동:** 데이터베이스 작업이 정상적으로 커밋된 이후 실시간 메시지가 전달되도록 처리
   - **데이터 일관성:** 신청 작업이 실패하거나 롤백될 경우 잘못된 실시간 알림이 전달되지 않도록 구성

#### ✏️ [과제 실습] 신청 취소 실시간 알림 및 댓글 알림

- **신청 취소 실시간 반영:** 신청 취소 시 모집글의 남은 자리가 다시 증가하도록 처리
- **취소 알림:** 모집글 작성자에게 신청 취소 사실을 실시간으로 전달
- **댓글 알림:** 댓글 작성 시 관련 사용자에게 알림을 전달하는 기능 확장
- **실시간 테스트:** 신청 취소 → 모집 상태 변경 → 작성자 화면 알림 표시 확인
- **Git 연동:** `pom.xml` 및 `static/js` 폴더의 JavaScript 파일을 포함하여 WebSocket 관련 소스코드 업로드

<img width="1917" height="1106" alt="image" src="https://github.com/user-attachments/assets/a4a40aa9-5054-492f-9c11-094e21054c66" />

## 📅 주차별 수업 및 실습 내용

### 📌 13주차: 동시성 제어 및 DB 잠금을 활용한 선착순 신청 구현

#### 🛠️ 실습 내용

1. **동시성 문제 및 선착순 신청 이해**
   * **동시성 문제(Concurrency):** 여러 사용자가 동시에 모집글에 신청할 때 정원 초과, 중복 신청 및 데이터 불일치가 발생하는 문제 이해
   * **경쟁 상태(Race Condition):** 여러 요청이 동시에 데이터를 조회하고 수정하면서 잘못된 결과가 발생하는 현상 확인
   * **갱신 분실(Lost Update):** 여러 트랜잭션이 동일한 데이터를 수정하면서 일부 변경 사항이 반영되지 않는 문제 이해
   * **교착 상태(Deadlock):** 여러 트랜잭션이 서로의 잠금이 해제되기를 기다리면서 작업이 중단되는 현상 이해
   * **낙관적 잠금 vs 비관적 잠금:** 충돌 발생 가능성에 따라 데이터를 저장할 때 검사하는 방식과 조회할 때 잠그는 방식의 차이 이해
   * **테스트 환경:** `/rush.html` 페이지를 활용하여 여러 사용자의 동시 신청 상황 재현

2. **선착순 신청 API 구현 및 테스트**
   * **`EnrollmentApiController.java` 생성:** 선착순 신청을 처리하는 REST API 컨트롤러 구성
   * **API 주소 설정:** `/api/enrollments` 경로를 통해 모집글 신청 요청 처리
   * **POST 요청 처리:** `@PostMapping`을 이용하여 모집글 번호를 전달하고 신청 처리
   * **서비스 연동:** `EnrollmentService`의 `confirm()` 메서드를 호출하여 신청 확정
   * **예외 처리:** `ApiExceptionHandler.java`에서 `IllegalStateException`을 처리하고 HTTP 409 Conflict 응답 반환
   * **Postman 테스트:** Basic Auth를 이용하여 신청 성공, 중복 신청, 정원 마감 및 로그인 실패 상황 확인

3. **비관적 잠금(Pessimistic Lock)을 활용한 동시성 제어**
   * **비관적 잠금 이해:** 데이터를 조회하는 시점부터 잠금을 설정하여 다른 트랜잭션의 동시 수정을 방지하는 방식 이해
   * **`PostRepository.java` 수정:** `@Lock(LockModeType.PESSIMISTIC_WRITE)`를 이용한 비관적 잠금 적용
   * **잠금 조회 메서드 추가:** `findByIdForUpdate()`를 생성하여 모집글을 잠금 상태로 조회
   * **SQL 적용:** `SELECT ... FOR UPDATE`를 통해 먼저 잠금을 획득한 트랜잭션이 작업을 완료할 때까지 다른 요청이 대기하도록 처리
   * **`EnrollmentService.java` 수정:** 기존 `findById()`를 `findByIdForUpdate()`로 변경하여 최신 신청 인원을 기준으로 정원 확인
   * **트랜잭션 관리:** 신청 데이터 저장과 모집 인원 변경이 하나의 트랜잭션 안에서 처리되도록 구성
   * **정원 초과 방지:** 여러 사용자가 동시에 신청하더라도 순차적으로 처리하여 모집 정원 유지

4. **UNIQUE 제약조건을 활용한 중복 신청 방지 및 테스트**
   * **데이터베이스 제약조건:** 동일한 회원이 같은 모집글에 중복 신청하지 못하도록 UNIQUE 제약조건 적용
   * **`Enrollment.java` 수정:** `@Table`과 `@UniqueConstraint`를 이용하여 회원과 모집글의 조합에 고유성 부여
   * **복합 UNIQUE 설정:** `member_id`와 `post_id`를 기준으로 중복 데이터 저장 차단
   * **예외 처리:** `DataIntegrityViolationException`을 처리하여 UNIQUE 제약조건 위반 시 `IllegalStateException`으로 변환
   * **이중 검증:** 기존 `existsBy...` 검사와 데이터베이스 UNIQUE 제약조건을 함께 사용하여 중복 신청 방지
   * **데이터 일관성:** 중복 신청 발생 시 트랜잭션을 롤백하고 HTTP 409 Conflict 응답 반환
   * **동시 신청 결과 확인:** 모집글 D(정원 1명)는 1명 성공, 29명 거절 / 모집글 E(정원 5명)는 5명 성공, 25명 거절 결과 확인
   * **DB 데이터 검증:** 모집 인원과 실제 신청 데이터가 일치하고 HTTP 500 오류가 발생하지 않는 것을 확인

#### ✏️ [과제 실습] 잠금 순서 개선 및 교착 상태 방지
* **다중 모집글 신청:** 모집글 F와 G를 동시에 신청하는 상황 구현
* **잠금 순서 문제:** 사용자마다 F → G 또는 G → F 순서로 잠금을 요청할 때 발생하는 교착 상태 확인
* **TreeSet 활용:** 모집글 번호를 오름차순으로 정렬하여 모든 사용자가 동일한 순서로 잠금을 획득하도록 수정
* **교착 상태 방지:** 여러 모집글을 동시에 신청하더라도 잠금 순서를 통일하여 Deadlock 예방
* **동시 신청 테스트:** 30명의 사용자가 모집글 F와 G에 동시에 신청하는 실험 진행
* **테스트 결과 비교:** 잠금 순서 수정 전후의 신청 성공 횟수와 HTTP 500 오류 발생 여부 확인
* **데이터 검증:** SQL 조회를 통해 모집글의 신청 인원과 실제 신청 데이터가 일치하는지 확인
