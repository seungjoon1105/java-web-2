# SPRING_BOOT_20220672

자바웹프로그래밍(2) 수업 실습 노트

학번 20220672 · Java 25 · Spring Boot 4.1.1 · MySQL 8

[주차별 코드 위치](#주차별-코드-위치) · [1~2주차](#week1-2) · [3주차](#week3) · [4주차](#week4) · [5주차](#week5) · [6주차](#week6) · [7주차](#week7) · [9주차](#week9) · [10주차](#week10) · [11주차](#week11) · [12주차](#week12) · [13주차](#week13) · [실행 방법](#실행-방법)

## 주차별 코드 위치

| 주차 | 주요 기능 | GitHub에서 볼 파일 |
| --- | --- | --- |
| 1~2주차 | 프로젝트 설정과 첫 화면 | [pom.xml](pom.xml), [DemoApplication.java](src/main/java/com/example/demo/DemoApplication.java), [DemoController.java](src/main/java/com/example/demo/controller/DemoController.java) |
| 3~4주차 | 포트폴리오와 MySQL 연동 | [index.html](src/main/resources/templates/index.html), [TestDB.java](src/main/java/com/example/demo/model/domain/TestDB.java), [testdb.html](src/main/resources/templates/testdb.html) |
| 5~6주차 | 회원가입, 로그인, 권한과 회원 관리 | [SecurityConfig.java](src/main/java/com/example/demo/config/SecurityConfig.java), [MemberService.java](src/main/java/com/example/demo/model/service/MemberService.java), [AdminController.java](src/main/java/com/example/demo/controller/AdminController.java), [관리자 화면](src/main/resources/templates/admin/members.html) |
| 7주차 | REST API와 JSON 오류 처리 | [MemberApiController.java](src/main/java/com/example/demo/controller/MemberApiController.java), [AdminApiController.java](src/main/java/com/example/demo/controller/AdminApiController.java), [ApiExceptionHandler.java](src/main/java/com/example/demo/controller/ApiExceptionHandler.java) |
| 9주차 | 게시글 CRUD, 조회수, 내가 쓴 글 | [BoardController.java](src/main/java/com/example/demo/controller/BoardController.java), [PostService.java](src/main/java/com/example/demo/model/service/PostService.java), [게시판 화면](src/main/resources/templates/board) |
| 10주차 | 페이징, 작성자 검색, 댓글 | [PostRepository.java](src/main/java/com/example/demo/model/repository/PostRepository.java), [CommentService.java](src/main/java/com/example/demo/model/service/CommentService.java), [게시판 목록 화면](src/main/resources/templates/board/list.html) |
| 11주차 | 포스터, 신청 바구니, 신청·취소 | [FileStore.java](src/main/java/com/example/demo/model/service/FileStore.java), [CartController.java](src/main/java/com/example/demo/controller/CartController.java), [EnrollmentService.java](src/main/java/com/example/demo/model/service/EnrollmentService.java), [11주차 신청 테스트 SQL](11주차_신청테스트.sql) |
| 12주차 | WebSocket, 신청 취소·댓글 알림 | [WebSocketConfig.java](src/main/java/com/example/demo/config/WebSocketConfig.java), [RealtimeNotifier.java](src/main/java/com/example/demo/model/service/RealtimeNotifier.java), [realtime.js](src/main/resources/static/js/realtime.js) |
| 13주차 | 선착순 신청 API, 잠금, 중복 방지 | [EnrollmentApiController.java](src/main/java/com/example/demo/controller/EnrollmentApiController.java), [EnrollmentService.java](src/main/java/com/example/demo/model/service/EnrollmentService.java), [Enrollment.java](src/main/java/com/example/demo/model/domain/Enrollment.java), [동시 신청 화면](src/main/resources/static/rush.html), [13주차 동시성 테스트 SQL](13주차_동시성테스트.sql) |

게시판·신청 취소 테스트는 [BoardFlowTests.java](src/test/java/com/example/demo/BoardFlowTests.java), 실시간 알림 테스트는 [RealtimeEnrollmentTests.java](src/test/java/com/example/demo/RealtimeEnrollmentTests.java)에 있다.

<a id="week1-2"></a>

## 1~2주차 - 개발 환경 설정

- JDK 설치하고 Spring Boot 프로젝트 만들기.
- `DemoApplication`을 실행해서 8080 포트로 접속. `/hello`에서 컨트롤러가 `Model`에 넣은 값을 Thymeleaf로 출력했다.

<a id="week3"></a>

## 3주차 - 포트폴리오 화면

- TemplateMo의 First Portfolio 템플릿을 가져와 소개, 기술, 프로젝트, 연락처 메뉴를 만들었다.
- CSS, JS, 이미지, 폰트는 `static`에 넣고 [index.html](src/main/resources/templates/index.html)에서 Thymeleaf로 경로 연결.
- 웹, AI, 보안, 게임 상세 페이지 추가.

<a id="week4"></a>

## 4주차 - MySQL 연동

- Spring Data JPA와 MySQL 드라이버를 추가하고 `localhost:3306/spring`에 연결.
- `TestDB` 엔티티를 만들고 Controller → Service → Repository 순서로 데이터를 가져와 `/testdb`에 표시했다.
- 연습문제에서 나이(`age`)와 성별(`gender`) 컬럼을 추가하고 MySQL 확장에서 값을 입력했다.

```sql
INSERT INTO testdb (id, name) VALUES (1, '홍길동');
```

<a id="week5"></a>

## 5주차 - 회원가입과 로그인

- 회원가입, 로그인, 로그아웃을 만들고 비밀번호는 BCrypt로 암호화해서 저장.
- 가입할 때 아이디 중복을 검사했다. 가입에 실패하면 입력한 아이디와 이름은 화면에 남겨 뒀다.
- 로그인 여부에 따라 메뉴를 다르게 표시. 로그아웃은 CSRF 토큰을 넣어 POST로 요청.
- 연습문제에서 가입할 때 비밀번호 확인값을 검사하고, 로그인 상태 유지에 체크하면 `remember-me` 쿠키로 7일간 로그인을 유지하도록 했다.

<a id="week6"></a>

## 6주차 - 권한과 회원 관리

- `/mypage`에서 로그인한 회원 정보 조회. 관리자 화면에서는 회원 목록 조회, 권한 변경, 삭제 가능.
- 연습문제에서 관리자가 자기 권한을 바꾸거나 자기 계정을 삭제하지 못하게 했다. `MANAGER` 권한을 추가해 `/testdb`에 접속할 수 있게 했다.

| 권한 | `/mypage` | `/testdb` | `/admin/**` |
| --- | --- | --- | --- |
| USER | 가능 | 403 | 403 |
| MANAGER | 가능 | 가능 | 403 |
| ADMIN | 가능 | 가능 | 가능 |

관리자 계정은 먼저 회원가입하고 MySQL에서 권한을 바꾼다.

```sql
UPDATE member SET role = 'ADMIN' WHERE username = 'admin';
```

### 막혔던 부분

- **DB에서 관리자 권한으로 바꿨는데 메뉴가 안 나옴** — DB의 권한은 `ADMIN`으로 바뀌었지만 로그인할 때 받아온 세션 권한은 `ROLE_USER`로 남아 있었다. 로그아웃하고 다시 로그인하니 내 정보의 권한이 `ROLE_ADMIN`으로 바뀌고 관리자 메뉴가 보였다.

<a id="week7"></a>

## 7주차 - REST API와 JSON

- `MemberResponse`로 회원 정보를 JSON으로 보내고 비밀번호는 응답에서 뺐다.
- 관리자 페이지 `/admin/members-api`에서는 `fetch`로 목록, 등록, 권한 변경, 삭제 요청.
- 연습문제에서 `?keyword=student`로 아이디나 이름을 검색할 수 있게 했다. 관리자 API의 잘못된 입력은 `@RestControllerAdvice`에서 모아서 처리하고 400으로 응답했다.

| 요청 | 하는 일 |
| --- | --- |
| `GET /api/hello` | 메시지와 시간 보기 |
| `GET /api/me` | 로그인한 내 정보 보기 |
| `GET /api/admin/members` | 회원 목록과 검색 |
| `GET /api/admin/members/{id}` | 회원 한 명 조회 |
| `POST /api/admin/members` | 회원 등록 |
| `PATCH /api/admin/members/{id}/role` | 권한 변경 |
| `DELETE /api/admin/members/{id}` | 회원 삭제 |

권한을 바꿀 때는 요청 본문에 `{"role":"ADMIN"}`을 넣는다.

### 막혔던 부분

- **Postman에서 `/api/me`를 불렀는데 응답 본문에 로그인 화면이 나옴** — 실습 중간에는 인증 없이 요청하면 서버가 `302`로 로그인 페이지에 보냈다. Postman이 그 주소를 따라가면서 최종 응답이 `200`과 로그인 HTML로 보였다. `SecurityConfig`에서 인증 없는 API 요청에 `401`을 반환하도록 설정한 뒤, No Auth 요청은 `401`, Basic Auth로 로그인한 요청은 `200`과 회원 정보 JSON이 나오는지 확인했다.
- **일반 회원으로 관리자 API를 호출하면 `403`이 뜸** — 계정 인증은 됐지만 관리자 권한이 없었다. 같은 요청을 관리자 계정으로 보내 회원 목록이 나오는 걸 확인했다.

<a id="week9"></a>

## 9주차 - 게시판 CRUD

- `Post`에 제목, 내용, 작성자, 작성·수정 시간, 조회수 필드를 넣고 작성자는 `@ManyToOne`으로 연결.
- 게시판 목록, 상세, 글쓰기, 수정, 삭제를 만들었다. 작성자는 로그인 정보에서 가져온다.
- 제목과 내용이 비어 있거나 제목이 100자를 넘으면 저장을 막고, 없는 글을 열면 404로 처리.
- 연습문제에서 글 상세를 열 때마다 조회수가 1씩 올라 목록에 반영되게 하고, `/board/my`에서 로그인한 사람이 쓴 글만 최신순으로 모아 보이게 했다. 글 수정 화면을 열거나 저장할 때는 조회수가 오르지 않는다.

| 요청 | 권한 |
| --- | --- |
| `GET /board`, `GET /board/{id}` | 누구나 |
| `GET /board/write`, `POST /board/write` | 로그인한 회원 |
| `GET /board/{id}/edit`, `POST /board/{id}/edit` | 작성자 |
| `POST /board/{id}/delete` | 작성자 또는 관리자 |

### 막혔던 부분

- **서버가 안 켜짐** — `PostRepository`가 두 패키지에 있어서 같은 이름의 빈이 중복 등록됐다. `model/repository`에 있는 파일만 남기고 게시판이 열리는지 확인했다.

<a id="week10"></a>

## 10주차 - 페이징, 검색, 댓글

- 최신 글부터 10개씩 가져오도록 `PageRequest`를 적용. 주소의 `page=0`이 화면의 1페이지다.
- 제목이나 내용으로 검색하고, 페이지를 넘겨도 검색어가 남도록 했다.
- 연습문제에서 내가 쓴 글을 한 페이지에 10개씩 보여 주고, 게시판에서 제목+내용이나 작성자 이름의 일부로 검색할 수 있게 했다. 다음 페이지에서도 검색어와 검색 범위가 유지된다.
- 댓글은 로그인한 회원만 등록할 수 있고, 목록의 글 제목 옆에 댓글 수가 나온다. 삭제는 댓글 작성자와 관리자만 가능.
- 글을 삭제하면 연결된 댓글도 삭제. 작성한 글이나 댓글이 있는 회원은 삭제를 막았다.

### 막혔던 부분

- **페이징과 검색을 추가했는데 게시판 화면이 그대로였음** — 제공 파일을 복사할 때 폴더가 한 겹 더 생겨서 서버가 기존 템플릿을 읽고 있었다. HTML은 `templates/board`, CSS는 `static/css`로 옮겼다. 실습 글을 넣은 뒤 전체 목록의 페이지 번호가 나오고, ‘스터디’를 검색한 상태에서 2페이지로 넘어갈 수 있는지 확인했다.

<a id="week11"></a>

## 11주차 - 신청 바구니와 트랜잭션

- 글을 쓸 때 정원을 입력하면 모집글이 된다. 상세에서 신청 인원과 남은 자리를 볼 수 있다.
- 포스터는 `uploads/`에 저장하고 DB에는 파일명만 넣었다. 이미지 주소는 `/uploads/파일명`.
- 모집글을 바구니에 담고 한꺼번에 신청할 수 있게 했다. 중복 신청이거나 정원이 찬 글이 있으면 안내가 뜬다.
- 연습문제에서 본인만 신청을 취소할 수 있게 하고, 신청 내역이 있는 모집글과 회원의 삭제를 막았다. 취소할 때는 신청 내역 삭제와 인원 감소를 한 트랜잭션으로 처리했고, 신청자가 없는 모집글을 지우면 포스터도 함께 삭제했다.

### 막혔던 부분

- **모집글에 포스터가 안 보였음** — 기존 글에 포스터 파일이 첨부되어 있지 않았다. `WebConfig.java`의 패키지 선언을 정리하고, `/uploads/파일명`이 실제 `uploads/` 폴더를 가리키는지 확인했다. 포스터를 첨부한 모집글을 새로 등록해서 상세 화면에 나오는지 확인했다.
- **바구니를 열면 404가 뜸** — `CartController.java`에 `package com.example.demo.controller;`가 빠져 있어 스프링이 `/cart` 요청을 처리할 컨트롤러를 찾지 못했다. 패키지 선언을 맞춘 뒤 바구니 열기, 담기, 중복 담기 방지, 빼기를 확인했다.
- **‘모두 신청 확정’을 누르면 400이 뜸** — 실행 중인 서버에 `POST /cart/confirm`이 반영되지 않아 `confirm`을 모집글 번호로 읽고 있었다. 서버를 재시작한 뒤 같은 버튼으로 신청이 확정되는지 다시 확인했다.
- **두 글 중 하나가 마감됐는데 먼저 처리한 신청이 남음** — [11주차 신청 테스트 SQL](11주차_신청테스트.sql)로 B와 C를 준비하고, 다른 계정에서 C를 먼저 마감시킨 뒤 두 글을 함께 신청했다. 신청 확정 메서드에 `@Transactional`을 붙이니 C에서 실패할 때 B도 함께 롤백돼 `0/5`로 남았다.

<a id="week12"></a>

## 12주차 - WebSocket 실시간 알림

- 게시판과 신청 바구니에서 `/ws`에 연결. 신청이 들어오면 `/topic/seats`로 바뀐 인원을 보내서 새로고침 없이 남은 자리와 마감 표시를 바꿨다.
- B와 C를 같이 신청할 때 C가 이미 마감됐으면 DB에서는 B의 신청도 취소된다. 이때 메시지를 먼저 보내면 화면에만 B의 인원이 늘어난 채로 남는다. 그래서 `@TransactionalEventListener`로 DB 커밋이 끝난 뒤에 메시지를 보냈다.
- 신청이 확정되면 모집글 작성자에게 개인 알림을 보냈다.
- 연습문제에서 신청을 취소하면 남은 자리와 모집 상태를 실시간으로 바꾸고, 신청이 취소되거나 다른 사람이 댓글을 달면 글쓴이에게 알림을 보내도록 했다. 마감된 글에 자리가 생기면 신청 버튼도 다시 나타난다.

### 막혔던 부분

- **게시판에 ‘실시간 연결 안 됨’이 뜸** — VS Code에서 Maven 의존성을 다시 불러온 뒤 서버를 재시작하고 게시판을 새로고침했다. 연결 상태가 ‘실시간 연결됨’으로 바뀌고, 마감 글을 취소했을 때 남은 자리와 모집 상태도 바로 바뀌는지 확인했다.
- **홈페이지 첫 화면과 소개 영역에서 프로필 사진이 안 보였음** — 두 곳 모두 `/images/profile.jpg`를 가리키고 있었는데 `static/images/`에 그 파일이 없었다. `index.html`의 두 이미지 경로를 실제로 있는 `happy-bearded-young-man.jpg`로 바꾸고 두 곳에서 사진이 표시되는지 확인했다.

알림 코드는 [RealtimeNotifier.java](src/main/java/com/example/demo/model/service/RealtimeNotifier.java), 화면 쪽은 [realtime.js](src/main/resources/static/js/realtime.js)에 있다.

<a id="week13"></a>

## 13주차 - 동시성 제어와 선착순 신청

- `POST /api/enrollments`에 모집글 번호를 보내서 신청할 수 있게 했다. 이미 신청했거나 정원이 찬 글에는 `409`로 응답한다.
- 여러 명이 한꺼번에 신청했을 때 정원을 넘지 않도록 모집글을 `FOR UPDATE`로 읽었다. 같은 회원이 같은 글에 두 번 신청하는 건 DB의 `UNIQUE` 제약으로 막았다.
- 연습문제에서 F와 G를 함께 신청할 때 `TreeSet`으로 모집글 번호를 정렬한 뒤 잠갔다. 요청이 F→G와 G→F 순서로 섞여 들어와도 서버에서는 같은 순서로 잠근다.

`/rush.html`에서 30명이 동시에 신청했을 때 정원 1명인 D에 1명, 정원 5명인 E에 5명이 들어갔다. `user01`로 E에 5번 보냈을 때는 1번만 신청됐다. F와 G는 짝수 번째 요청의 순서를 거꾸로 보내도 두 글 모두 30명이 들어갔다. MySQL에서도 화면에 표시된 인원과 실제 신청 건수가 같은지 확인했다.

실험을 확인하려면 서버를 실행하고 위 6주차 안내대로 `admin` 계정을 준비한다. [13주차 동시성 테스트 SQL](13주차_동시성테스트.sql)의 ①·②를 한 번 실행한 뒤, ③에서 모집글 번호를 확인하고 로그인한 상태에서 [동시 신청 실험 화면](http://localhost:8080/rush.html)을 연다.

### 막혔던 부분

- **실험을 다시 하려고 초기화했는데 모집글이 계속 마감으로 보였음** — MySQL에서 신청 내역은 지워졌는데 모집글 테이블의 신청 인원(`applied_count`)이 남아 있었다. 실습 SQL ④의 인원 초기화 쿼리까지 실행하고 ③으로 다시 조회했다. 게시판에서도 D·E·F·G가 각각 `0/1`, `0/5`, `0/30`, `0/30`으로 돌아온 걸 확인했다.

## 실행 방법

MySQL을 켜고 `spring` 데이터베이스를 만든다.

```sql
CREATE DATABASE spring;
```

[설정 예시](src/main/resources/application-secret.properties.example)를 보고 `src/main/resources/application-secret.properties`를 만든다. MySQL 계정과 비밀번호, 로그인 유지에 사용할 키를 넣으면 된다.

```properties
spring.datasource.username=root
spring.datasource.password=본인의_MySQL_비밀번호
app.security.remember-me-key=임의의_긴_비밀키
```

`pom.xml`이 있는 폴더에서 실행.

```sh
./mvnw spring-boot:run
```

Windows에서는 `mvnw.cmd spring-boot:run`, VS Code에서는 `DemoApplication`을 실행한다. DB 연결이 안 되면 Docker에서 MySQL이 켜져 있는지와 3306 포트를 확인한다.

[메인](http://localhost:8080/) · [게시판](http://localhost:8080/board) · [로그인](http://localhost:8080/login) · [회원 관리](http://localhost:8080/admin/members)
