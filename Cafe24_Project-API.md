|                   | API 목록                 | URL              | 예상 일정 | 예상 소요시간 | 개발 일정           | 개발시간 | 비고                 | 작업 결과 |
|-------------------|--------------------------|------------------|-----------|---------------|---------------------|----------|----------------------|-----------|
| 사용자 시나리오   | 회원가입 API             | /join            | 07월 15일 | 2h            | 07월 15일           | 2h       |                      | 완료[1. 회원 가입 API](#1-회원-가입-api)      |
| /api/user         | 아이디 체크 API          | /checkuserid     | 07월 15일 | 30m           | 07월 15일           | 15m      |                      | 완료[2. 회원 ID 체크](#2-회원-id-체크)      |
|                   | 회원 정보 수정 API       | /modify          | 07월 16일 | 1h            | 07월 16일           | 1h       |                      | 완료[3. 회원 정보 수정](#3-회원-정보-수정)      |
|                   | 로그인 API               | /login           | 07월 16일 | 30m           | 07월 16일           | 30m      |                      | 완료[4. 로그인 API](#4-로그인-api)      |
|                   | 회원 탈퇴 API            | /delete          | 07월 16일 | 15m           | 07월 16일           | 30m      |                      | 완료[5. 회원 탈퇴 API](#5-회원-탈퇴-api)      |
|                   | 바로구매 API             | /immediate       | 07월 22일 | 15m           |                     |          |                      | 완료[6. 바로구매 API](#6-바로구매-api)      |
|                   | 물품 검색 API            | /search          |           |               |                     |          |                      |           |
|                   | 결제 API                 |                  |           |               |                     |          |                      |           |
| 관리자 시나리오   | 약관 동의문 등록 API       | /terms/add       | 07월 23일 | 30m           | 07월 26일           | 15m      |                      | 완료[7. 약관 동의문 등록 API](#7-약관-동의문-등록-api)      |
| /api/admin        | 약관 동의 수정 API       | /terms/modify    | 07월 23일 | 30m           | 07월 26일           | 15m      |                      | 완료[8. 약관 동의 수정 API](#8-약관-동의-수정-api)      |
|                   | 약관 동의 조회 API       | /terms/view      | 07월 23일 | 30m           | 07월 26일           | 15m      |                      | 완료[9. 약관 동의 조회 API](#9-약관-동의-조회-api)      |
|                   | 약관 동의 삭제 API       | /terms/delete    | 07월 23일 | 30m           | 07월 26일           | 10m      |                      | [완료](#10-약관-동의-삭제-api)      |
|                   | 카테고리 등록 API        | /category/add    | 07월 17일 | 1h            | 07월 17일           | 1h       |                      | [완료](#11-카테고리-등록-api)      |
|                   | 카테고리 삭제 API        | /category/delete | 07월 17일 | 1h            |                     |          |                      |           |
|                   | 카테고리 수정 API        | /category/modify | 07월 18일 | 1h            | 07월 18일           | 1h       |                      | [완료](#12-카테고리-수정-api)      |
|                   | 카테고리 조회 API        | /category/view   | 07월 17일 | 30m           | 07월 17일           | 40m      |                      | 완료(#13-카테고리-수정-api)      |
|                   | 물품 등록 API            | /item/add        | 07월 18일 | 2h            | 07월 18일           | 2h       |                      | 완료(#14-물품-등록-api)      |
|                   | 물품 수정 API            | /item/modify     | 07월 19일 | 1h30m         | 7월 19일~7월 22일   | 5h       | 사진 Table 구조 수정 | 완료(#15-물품-수정-api)      |
|                   | 물품 상태 API            | /item/status     | 07월 19일 | 45m           | 07월 23일           | 50m      |                      | 완료(#16-물품-상태-api)      |
|                   | 물품 삭제 API            | /item/delete     | 07월 22일 | 30m           | 07월 23일           | 30m      |                      | 완료(#17-물품-삭제-api)      |
|                   | 회원 리스트 API          | /memberlist      | 07월 22일 | 30m           | 07월 15일           | 15m      |                      | 완료(#18-회원-리스트-api)      |
|                   | 재고 관리 API            |                  |           |               |                     |          |                      |           |
|                   | 주문 관리 API            |                  |           |               |                     |          |                      |           |
| 장바구니 시나리오 | 장바구니 물품 추가 API   | /add             | 07월 22일 | 1h30m         | 07월 23일~07월 26일 | 6h       | DB수정으로 인한 지연 | 완료(#19-장바구니-물품-추가-api)      |
| /api/basket       | 장바구니 물품 삭제 API   | /delete          | 07월 22일 | 15m           | 07월 26일           | 1h       |                      | [완료](#20-장바구니-물품-삭제-api)      |
|                   | 장바구니 리스트 출력 API | /list            | 07월 22일 | 30m           | 07월 29일~07월 30일 | 4h       |                      | 완료(#21-장바구니-리스트-출력-api)      |
| 주문 시나리오     | 주문 등록 API            | /add             | 07월 23일 | 2h            | 07월 31일           | 2h       |                      | 완료(#22-주문-등록-api)      |
| /api/order        |                          |                  |           |               |                     |          |                      |           |

# 목차
#### 1. 회원 가입 API

````java
@RequestMapping(value = "/join", method = RequestMethod.POST)
public ResponseEntity<JSONResult> joinUser(@RequestBody @Valid UserVo userVo, BindingResult result) {
// 가입 오류시 에러 출력
  if (result.hasErrors()) {
	List<ObjectError> list = result.getAllErrors();
	for (ObjectError error : list) {
	   return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(error.getDefaultMessage()));
	}
  }
  UserVo userNo = userService.joinUser(userVo);
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(userNo));
}
````
````xml
<!-- 회원가입 -->
<insert id="insert" parameterType="uservo">
<![CDATA[
	insert into member
	values(null, #{id}, #{email}, #{pw}, #{name}, #{nickname}, #{addr} ,#{tell_ph}, #{cell_ph}, now(), 100, 0, #{birthday}, 0, 1, #{email_recv}, #{sms_recv}, 0, false)
]]>
  <!-- 넘어오는 uservo에 no를 셋팅해준다. -->
  <selectKey keyProperty="no" resultType="long" order="AFTER">
  <![CDATA[
  	select last_insert_id()		
  ]]>
  </selectKey>
</insert>
````
- 실행 결과
```
1. 성공
  MockHttpServletRequest:
        HTTP Method = POST
        Request URI = /api/user/join
  MockHttpServletResponse:
           Status = 200
    Error message = null
             Body = {
  "result" : "success",
  "message" : null,
  "data" : {
    "no" : 1,
    "id" : "tmdwlgk0109",
    "email" : "tmdwlgk0109@naver.com",
    "pw" : "1q2w3e4r@",
    "name" : "하지승",
    "nickname" : "Nomacs",
    "tell_ph" : null,
    "cell_ph" : "010-3333-7777",
    "join_date" : null,
    "addr" : "동탄",
    "point" : 0,
    "saving" : 0,
    "birthday" : "901006",
    "massive_mount" : 0,
    "grade" : null,
    "email_recv" : false,
    "sms_recv" : false,
    "purchase_cnt" : 0,
    "islogin" : false
  }
}
2. 실패
MockHttpServletResponse:
           Status = 400
    Error message = null
             Body = {
               "result" : "fail",
               "message" : "대,소문자 영어, 숫자만 입력해주세요",
               "data" : null
             }

             Body = {
               "result" : "fail",
               "message" : "비밀번호는 6자 이상 20자 이하의 알파벳, 숫자, 특수문자를 조합하여 작성해야 합니다.",
               "data" : null
             }

             Body = {
               "result" : "fail",
               "message" : "잘못된 Email형식 입니다.",
               "data" : null
             }
             Body = {
               "result" : "fail",
               "message" : "잘못된 전화번호 형식입니다.",
               "data" : null
             }
```
---
#### 2. 회원 ID 체크
````java
//Controller
@RequestMapping(value = "/checkuserid", method = RequestMethod.POST)
public ResponseEntity<JSONResult> checkuserId(@RequestBody UserVo userVo) {
  Validator validator = Validation.buildDefaultValidatorFactory().getValidator();
  Set<ConstraintViolation<UserVo>> validatorResults = validator.validateProperty(userVo, "id");

  if (validatorResults.isEmpty() == false) {
  	for (ConstraintViolation<UserVo> validatorResult : validatorResults) {
  		String message = messageSource.getMessage("NotEmpty.userVo.id", null, LocaleContextHolder.getLocale());
  		return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(message));
  	}
  }
  boolean resultB = userService.checkUserId(userVo);
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(resultB));
}
//Service
// 회원 아이디 중복 체크 및 유효성 검사
public boolean checkUserId(UserVo userVo) {
  UserVo result = userDao.checkId(userVo);
  if (result != null && userVo.getId().equals(result.getId())) {
    return false;
  }
  return true;
}
````

````xml
<!-- ID 유무 검사 -->
<select id="userIdCheck" parameterType="uservo" resultType="uservo">
  <![CDATA[
    select id from member where id = #{id}		
  ]]>
</select>
````
 - 실행 결과
```
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/user/checkuserid
MockHttpServletResponse:
           Status = 200
    Error message = null
          Headers = {Content-Type=[application/json;charset=UTF-8]}
     Content type = application/json;charset=UTF-8
             Body = {
  "result" : "success",
  "message" : null,
  "data" : true   <-DB에 ID 없을 때
}
             Body = {
  "result" : "success",
  "message" : null,
  "data" : false  <-DB에 ID 있을 때
}
MockHttpServletResponse:
           Status = 400
    Error message = null
          Headers = {Content-Type=[application/json;charset=UTF-8]}
     Content type = application/json;charset=UTF-8
             Body = {
  "result" : "fail",
  "message" : "올바른 형식의 ID를 입력해 주세요.",
  "data" : null
}
```
---
#### 3. 회원 정보 수정
````java
//controller
@RequestMapping(value = "/modify", method = RequestMethod.POST)
public ResponseEntity<JSONResult> modifyUser(@RequestBody @Valid UserVo userVo, BindingResult result) {
  // 오류시 에러 출력
  if (result.hasErrors()) {
  	List<ObjectError> list = result.getAllErrors();
  	for (ObjectError error : list) {
  		return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(error.getDefaultMessage()));
  	}
  }
  int sqlresult = userService.modifyUser(userVo);
  System.out.println(sqlresult);
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(userVo));
}
````
````xml
<!-- 회원 정보 수정 -->
<update id="modifyUser" parameterType="uservo">
  <![CDATA[
    update member set
    email=#{email},
  ]]>
  <if test="pw!=''">
  <![CDATA[
    pw=#{pw},
  ]]>
  </if>
  <![CDATA[
    nickname=#{nickname},
    tell_ph=#{tell_ph},
    cell_ph=#{cell_ph},
    addr=#{addr},
    email_recv=#{email_recv},
    sms_recv=#{sms_recv}
  ]]>
</update>
````
- 실행 결과
````
1. 성공
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/user/modify
MockHttpServletResponse:
           Status = 200
    Error message = null
             Body = {
  "result" : "success",
  "message" : null,
  "data" : {
    "no" : 0,
    "id" : "tmdwlgk0109",
    "email" : "tmdwlgk0109@daum.com",
    "pw" : "1q2w3e4r@",
    "name" : "하지승",
    "nickname" : "Nellas",
    "tell_ph" : null,
    "cell_ph" : "010-3337-7686",
    "join_date" : null,
    "addr" : "DongTan",
    "point" : 0,
    "saving" : 0,
    "birthday" : "901006",
    "massive_mount" : 0,
    "grade" : null,
    "email_recv" : true,
    "sms_recv" : true,
    "purchase_cnt" : 0,
    "islogin" : false
  }
}
2. 실패
MockHttpServletResponse:
           Status = 400
    Error message = null
             Body = {
  "result" : "fail",
  "message" : "잘못된 Email형식 입니다.",
  "data" : null
}
MockHttpServletResponse:
           Status = 400
    Error message = null
             Body = {
  "result" : "fail",
  "message" : "잘못된 전화번호 형식입니다.",
  "data" : null
}
MockHttpServletResponse:
           Status = 400
    Error message = null
             Body = {
  "result" : "fail",
  "message" : "비밀번호는 6자 이상 20자 이하의 알파벳, 숫자, 특수문자를 조합하여 작성해야 합니다.",
  "data" : null
}

````
- 코멘트
  - 처음 SQL문을 작성할 땐 동적쿼리만 생각이나서 동적쿼리로 작성.
  - DBA님 강의 듣고 `WHERE no = #{no} AND pw <> #{pw}` 이러한 식의 sql 문을 넣어주어 동적쿼리를 줄여야겠다고 생각하였습니다.
---
#### 4. 로그인 API
````java
//Controller
@RequestMapping(value = "/login", method = RequestMethod.POST)
public ResponseEntity<JSONResult> loginUser(@RequestBody UserVo userVo) {
  UserVo result = userService.loginUser(userVo);
  if (result == null) {
    return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail("로그인에 실패 하였습니다."));
  }
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(result));
}
````
````xml
<!-- UserLogin -->
<select id="loginUser" parameterType="uservo" resultType="uservo">
<![CDATA[
  select no from member where id=#{id} and pw=#{pw}
]]>
</select>
````
- 실행 결과
````
1. 성공
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/user/login
MockHttpServletResponse:
           Status = 200
    Error message = null
          Headers = {Content-Type=[application/json;charset=UTF-8]}
     Content type = application/json;charset=UTF-8
             Body = {
  "result" : "success",
  "message" : null,
  "data" : {
    "no" : 1,
    "id" : null,
    "email" : null,
    "pw" : null,
    "name" : null,
    "nickname" : null,
    "tell_ph" : null,
    "cell_ph" : null,
    "join_date" : null,
    "addr" : null,
    "point" : 0,
    "saving" : 0,
    "birthday" : null,
    "massive_mount" : 0,
    "grade" : null,
    "email_recv" : false,
    "sms_recv" : false,
    "purchase_cnt" : 0,
    "islogin" : false
  }
}
2. 실패
// PW 입력 오류
MockHttpServletResponse:
           Status = 400
    Error message = null
             Body = {
  "result" : "fail",
  "message" : "로그인에 실패 하였습니다.",
  "data" : null
}
// ID 입력 오류
MockHttpServletResponse:
           Status = 400
    Error message = null
             Body = {
  "result" : "fail",
  "message" : "로그인에 실패 하였습니다.",
  "data" : null
}
// ID,PW 입력 오류
MockHttpServletResponse:
           Status = 400
    Error message = null
             Body = {
  "result" : "fail",
  "message" : "로그인에 실패 하였습니다.",
  "data" : null
}
````
---
#### 5. 회원 탈퇴 API
````java
//Controller
@RequestMapping(value = "/delete", method = RequestMethod.POST)
public ResponseEntity<JSONResult> secessionUser(@RequestBody UserVo userVo) {
  int result = userService.secessionUser(userVo);
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(result));
}
//Service
````
````xml
<delete id="delete" parameterType="uservo">
<![CDATA[
	delete from member where no = #{no}
]]>
</delete>
````
- 실행 결과
````
1.성공
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/user/delete
MockHttpServletResponse:
           Status = 200
    Error message = null
          Headers = {Content-Type=[application/json;charset=UTF-8]}
     Content type = application/json;charset=UTF-8
             Body = {
  "result" : "success",
  "message" : null,
  "data" : 1
}
````
---
#### 6. 바로구매 API
````java
//비회원 or 회원 체크 메서드
public BasketVo isUser(BasketVo basketVo) {
  NonUserVo isRegNonUser = new NonUserVo();
  if (basketVo.getMember_no() != 0) {
    basketVo.setMember_no(basketVo.getMember_no());
    basketVo.setNonmember_no(0);
  } else {
    NonUserVo tmp = basketService.getNonMemberNo(basketVo.getNonUserVo().getMac_addr());
    isRegNonUser.setNo(tmp == null ? 0 : tmp.getNo());

    // 비회원 테이블에 이미 등록되어있는 비회원일때
    if (isRegNonUser.getNo() != 0) {
    	basketVo.setNonmember_no(isRegNonUser.getNo());
    } else {
    	// 비회원 테이블 추가
    	isRegNonUser.setNo((basketService.addNonMember(basketVo.getNonUserVo().getMac_addr())).getNo());
    	// 비회원 구분번호 설정
    	basketVo.setNonmember_no(isRegNonUser.getNo());
    	basketVo.setMember_no(0);
    }
  }
  return basketVo;
}
//Controller
// 바로구매 (장바구니와 같지만 return만 페이지가 다르다)
@RequestMapping(value = "/immediate", method = RequestMethod.POST)
public ResponseEntity<JSONResult> immediatelyPurchase(@RequestBody BasketVo basketVo) {
  basketVo = isUser(basketVo);
  basketVo = basketService.addItemToBasket(basketVo);
  //return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success("immeditatePage"));
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(basketVo));
}
````
````xml
<!-- 장바구니 추가 -->
<insert id="addItemToBasket" parameterType="basketvo">
<![CDATA[
	insert into basket
	values(null,
]]>
    <choose>
      	<when test="member_no == 0">
      	<![CDATA[
      		null, #{nonmember_no},
      	]]>
      	</when>
      	<otherwise>
      	<![CDATA[
      		#{member_no}, null,
      	]]>
      	</otherwise>
    </choose>
<![CDATA[
 #{item_no},#{option_no},#{item_count}, (select (price*0.1) from item_detail where item_no=#{item_no}),
	(select (price*#{item_count}) from item_detail where item_no=#{item_no}))
]]>
	<selectKey keyProperty="no" resultType="long" order="AFTER">
	<![CDATA[
		select last_insert_id()
	]]>
	</selectKey>
</insert>
````
- 실행 결과
````
1.성공
(회원- 바로구매)
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/basket/immediate
MockHttpServletResponse:
           Status = 200
    Error message = null
             Body = {
  "result" : "success",
  "message" : null,
  "data" : {
    "no" : 23,
    "item_no" : 1,
    "member_no" : 5,
    "nonmember_no" : 0,
    "option_no" : 1,
    "item_count" : 2,
    "accmulate" : 100,
    "total_item_price" : 0,
    "nonUserVo" : {
      "no" : 0,
      "mac_addr" : null
    }
  }
}
(비회원- 바로구매)
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/basket/immediate
MockHttpServletResponse:
           Status = 200
    Error message = null
             Body = {
  "result" : "success",
  "message" : null,
  "data" : {
    "no" : 24,
    "item_no" : 1,
    "member_no" : 0,
    "nonmember_no" : 1,
    "option_no" : 1,
    "item_count" : 2,
    "accmulate" : 100,
    "total_item_price" : 0,
    "nonUserVo" : {
      "no" : 0,
      "mac_addr" : "nonmem"
    }
  }
}
````
- 코멘트
  - 장바구니 물품 추가와 동일(return 표시되는 페이지 다름)
---
#### 7. 약관 동의문 등록 API
````java
//Controller
@RequestMapping(value = "/terms/add", method = RequestMethod.POST)
public ResponseEntity<JSONResult> addTerms(@RequestBody @Valid TermVo termVo, BindingResult result) {
  // 등록 에러 출력
  if (result.hasErrors()) {
      List<ObjectError> list = result.getAllErrors();
      for (ObjectError error : list) {
      	   return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(error.getDefaultMessage()));
      }
  }
  TermVo resultSql = adminService.addTerms(termVo);
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(resultSql));
}
//Service
````
````xml
<insert id="addTerms">
<![CDATA[
  INSERT INTO terms values(null,#{title},#{contents}, now(), #{registrant}, null, null, #{isnecessary})
]]>
  <selectKey keyProperty="no" resultType="long" order="AFTER">
  <![CDATA[
    select last_insert_id() as no
  ]]>
  </selectKey>
</insert>
````
- 실행 결과
````
1.성공
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/admin/terms/add
MockHttpServletResponse:
           Status = 200
    Error message = null
          Headers = {Content-Type=[application/json;charset=UTF-8]}
     Content type = application/json;charset=UTF-8
             Body = {
  "result" : "success",
  "message" : null,
  "data" : {
    "no" : 2,
    "title" : "제목1",
    "contents" : "동의서1",
    "reg_date" : null,
    "registrant" : "하지승",
    "update_date" : null,
    "modifier" : null,
    "isnecessary" : true
  }
}
2.실패
//동의서 제목 없을 때
//동의서 내용 없을 때
//동의서 작성자 없을 때
MockHttpServletResponse:
           Status = 400
    Error message = null
          Headers = {Content-Type=[application/json;charset=UTF-8]}
     Content type = application/json;charset=UTF-8
             Body = {
  "result" : "fail",
  "message" : "may not be empty",
  "data" : null
}
````
- 코멘트
---
#### 8. 약관 동의 수정 API
````java
//Controller
@RequestMapping(value = "/terms/modify", method = RequestMethod.POST)
public ResponseEntity<JSONResult> modifyTerms(@RequestBody TermVo termVo, BindingResult result) {
  // 수정 에러 출력
  if (result.hasErrors()) {
    List<ObjectError> list = result.getAllErrors();
    for (ObjectError error : list) {
      return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(error.getDefaultMessage()));
    }
  }
  int resultSql = adminService.modifyTerms(termVo);
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(resultSql));
}
//Service
````
````xml
<update id="modifyTerms">
<![CDATA[
  UPDATE terms
  SET title=#{title}, contents=#{contents}, update_date=now(), modifier=#{modifier}
  WHERE no=#{no}
]]>
</update>
````
- 실행 결과
````
1.성공
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/admin/terms/modify
MockHttpServletResponse:
           Status = 200
    Error message = null
          Headers = {Content-Type=[application/json;charset=UTF-8]}
     Content type = application/json;charset=UTF-8
             Body = {
  "result" : "success",
  "message" : null,
  "data" : 0
}
````
- 코멘트
  - 수정 시 SQL쪽에 기존에 있는 데이터와 비교하는 코드를 넣어 동적쿼리를 사용하지 않으려 합니다.
---
#### 9. 약관 동의 조회 API
````java
//Controller
@RequestMapping(value = "/terms/view", method = RequestMethod.POST)
public ResponseEntity<JSONResult> viewTerms(@RequestBody TermVo termVo, BindingResult result) {
  // 조회 에러 출력
  if (result.hasErrors()) {
  	List<ObjectError> list = result.getAllErrors();
  	for (ObjectError error : list) {
  		return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(error.getDefaultMessage()));
  	}
  }
  List<TermVo> resultSql = adminService.viewTerms(termVo);
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(resultSql));
}
````
````xml
<!-- 약관 보기 -->
<select id="viewTerms" resultType="termvo">
<![CDATA[
	SELECT no,title,contents FROM terms;
]]>
</select>
````
- 실행 결과
````
1.성공
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/admin/terms/view
MockHttpServletResponse:
           Status = 200
    Error message = null
          Headers = {Content-Type=[application/json;charset=UTF-8]}
     Content type = application/json;charset=UTF-8
             Body = {
  "result" : "success",
  "message" : null,
  "data" : [ {
    "no" : 1,
    "title" : "제목4",
    "contents" : "동의서4",
    "reg_date" : null,
    "registrant" : null,
    "update_date" : null,
    "modifier" : null,
    "isnecessary" : false
  }, {
    "no" : 2,
    "title" : "제목1",
    "contents" : "동의서1",
    "reg_date" : null,
    "registrant" : null,
    "update_date" : null,
    "modifier" : null,
    "isnecessary" : false
  } ]
}
````
- 코멘트
---
#### 10. 약관 동의 삭제 API
````java
//Controller
@RequestMapping(value = "/terms/delete", method = RequestMethod.POST)
public ResponseEntity<JSONResult> deleteTerms(@RequestBody TermVo termVo, BindingResult result) {
  // 삭제 에러 출력
  if (result.hasErrors()) {
    List<ObjectError> list = result.getAllErrors();
    for (ObjectError error : list) {
      return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(error.getDefaultMessage()));
    }
  }
  int resultSql = adminService.deleteTerms(termVo);
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(resultSql));
}

````
````xml
<delete id="deleteTerms" parameterType="termvo">
<![CDATA[
  DELETE FROM terms where no=#{no}
]]>
</delete>
````
- 실행 결과
````
1.성공
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/admin/terms/delete

MockHttpServletResponse:
           Status = 200
    Error message = null
             Body = {
  "result" : "success",
  "message" : null,
  "data" : 1
}
````
- 코멘트
---
#### 11. 카테고리 등록 API
````java
//Controller
@RequestMapping(value = "/category/add", method = RequestMethod.POST)
public ResponseEntity<JSONResult> addCategory(@RequestBody @Valid CategoryVo categoryVo, BindingResult result) {
  // 등록 오류시 에러 출력
  if (result.hasErrors()) {
    List<ObjectError> list = result.getAllErrors();
    for (ObjectError error : list) {
      return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(error.getDefaultMessage()));
    }
  }
  adminService.addCategory(categoryVo);
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(categoryVo));
}
````
````xml
<insert id="addCategory" parameterType="categoryvo">
  <![CDATA[
  insert into item_category values(null, #{top_category},#{low_category})
  ]]>
  <selectKey keyProperty="no" resultType="long" order="AFTER">
  <![CDATA[
    select last_insert_id() as no
  ]]>
  </selectKey>
</insert>
````
- 실행 결과
````
1.성공

MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/admin/category/add
MockHttpServletResponse:
           Status = 200
    Error message = null
             Body = {
  "result" : "success",
  "message" : null,
  "data" : {
    "no" : 2,
    "top_category" : "상의",
    "low_category" : "티셔츠"
  }
}

2.실패
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/admin/category/add
MockHttpServletResponse:
           Status = 400
             Body = {
  "result" : "fail",
  "message" : "may not be empty",
  "data" : null
}
````
- 코멘트
---
#### 12. 카테고리 조회 API
````java
//Controller
@RequestMapping(value = { "/category/view**", "/category/view/**",
    "/category/view**/**" }, method = RequestMethod.POST)
public ResponseEntity<JSONResult> viewCategory(@RequestBody @Valid CategoryVo categoryVo, BindingResult result) {
  List<CategoryVo> resultSql = adminService.viewCategory(categoryVo);
  System.out.println(resultSql);
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(resultSql));
}
````
````xml
<select id="viewCategory" resultType="categoryvo">
<![CDATA[
  select * from item_category
]]>
</select>
````
- 실행 결과
````
1.성공
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/admin/category/view
MockHttpServletResponse:
           Status = 200
    Error message = null
             Body = {
  "result" : "success",
  "message" : null,
  "data" : [ {
    "no" : 1,
    "top_category" : "하의",
    "low_category" : "반바지"
  }, {
    "no" : 2,
    "top_category" : "상의",
    "low_category" : "티셔츠"
  } ]
}

MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/admin/category/view1
MockHttpServletResponse:
           Status = 200
    Error message = null
             Body = {
  "result" : "success",
  "message" : null,
  "data" : [ {
    "no" : 1,
    "top_category" : "하의",
    "low_category" : "반바지"
  }, {
    "no" : 2,
    "top_category" : "상의",
    "low_category" : "티셔츠"
  } ]
}

MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/admin/category/view1/11
MockHttpServletResponse:
           Status = 200
    Error message = null
             Body = {
  "result" : "success",
  "message" : null,
  "data" : [ {
    "no" : 1,
    "top_category" : "하의",
    "low_category" : "반바지"
  }, {
    "no" : 2,
    "top_category" : "상의",
    "low_category" : "티셔츠"
  } ]
}

MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/admin/category/view/1/1
MockHttpServletResponse:
           Status = 200
    Error message = null
             Body = {
  "result" : "success",
  "message" : null,
  "data" : [ {
    "no" : 1,
    "top_category" : "하의",
    "low_category" : "반바지"
  }, {
    "no" : 2,
    "top_category" : "상의",
    "low_category" : "티셔츠"
  } ]
}
````
- 코멘트
---
#### 13. 카테고리 수정 API

````java
//Controller
@RequestMapping(value = "/category/modify", method = RequestMethod.POST)
public ResponseEntity<JSONResult> modifyCategory(@RequestBody @Valid CategoryVo categoryVo, BindingResult result) {
  // 등록 오류시 에러 출력
  if (result.hasErrors()) {
    List<ObjectError> list = result.getAllErrors();
    for (ObjectError error : list) {
      return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(error.getDefaultMessage()));
    }
  }
  int resultSql = adminService.modifyCategory(categoryVo);
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(resultSql));
}
````
````xml
<update id="modifyCategory">
<![CDATA[
  UPDATE item_category SET top_category=#{top_category}, low_category=#{low_category} where no=#{no}
]]>
</update>
````
- 실행 결과
````
1.성공
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/admin/category/modify
MockHttpServletResponse:
           Status = 200
    Error message = null
          Headers = {Content-Type=[application/json;charset=UTF-8]}
     Content type = application/json;charset=UTF-8
             Body = {
  "result" : "success",
  "message" : null,
  "data" : 1
}

2. 상위 or 하위 카테고리 미 입력
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/admin/category/modify
MockHttpServletResponse:
           Status = 400
    Error message = null
          Headers = {Content-Type=[application/json;charset=UTF-8]}
     Content type = application/json;charset=UTF-8
             Body = {
  "result" : "fail",
  "message" : "may not be empty",
  "data" : null
}
````
- 코멘트
  - 수정 시 SQL쪽에 기존에 있는 데이터와 비교하는 코드를 넣어 동적쿼리를 사용하지 않으려 합니다.
---

#### 14. 카테고리 수정 API
````java
//Controller
//Service
````
````xml
````
- 실행 결과
````
1.성공
2.실패
````
- 코멘트
  - 물품쪽에 FK로 연결되어있어서 삭제를 할 때 어떤식으로 할지 아직 못 정함.
---
#### 15. 물품 등록 API
````java
//Controller
@RequestMapping(value = "/item/add", method = RequestMethod.POST)
public ResponseEntity<JSONResult> addItem(@RequestBody @Valid ItemVo itemVo, BindingResult result) {
  // 등록 오류시 에러 출력
  if (result.hasErrors()) {
    List<ObjectError> list = result.getAllErrors();
    for (ObjectError error : list) {
      return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(error.getDefaultMessage()));
    }
  }
  ItemVo vo = adminService.addItem(itemVo);
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(vo));
}
//DAO
@Transactional
public ItemVo addItem(ItemVo itemVo) {
  Map<String, Object> map = new HashMap<>();
  // 카테고리 추출
  CategoryVo vo = sqlSession.selectOne("admin.getCategoryNo", itemVo.getCategoryVo());
  itemVo.setCategory_no(vo.getNo());
  // Item 등록
  sqlSession.insert("admin.addItem", itemVo);
  // Item_detail 등록
  sqlSession.insert("admin.addItemDetail", itemVo);

  // Item_option
  for (int i = 0; i < itemVo.getName().size(); i++) {
    map.put("no", itemVo.getNo());
    map.put("option", itemVo.getName().get(i));
    sqlSession.insert("admin.addItemOption", map);
    map.clear();
  }

  // Item_photo
  for (int i = 0; i < itemVo.getPhoto().size(); i++) {
    map.put("no", itemVo.getNo());
    map.put("photo", itemVo.getPhoto().get(i));
    map.put("is_main", itemVo.getIs_main().get(i));
    sqlSession.insert("admin.addItemPhoto", map);
    map.clear();
  }
  return itemVo;
}
````
````xml
<insert id="addItem" parameterType="itemvo">
<![CDATA[
  insert into item
  values(null,#{category_no},#{title},#{desc_html})
  ]]>
  <selectKey keyProperty="no" resultType="long" order="AFTER">
  <![CDATA[
    select last_insert_id()
  ]]>
  </selectKey>
</insert>

<!-- 물품 세부 등록 -->
<insert id="addItemDetail" parameterType="itemvo">
<![CDATA[
  insert into item_detail
  values(null,#{no},#{amount},#{available_amount},#{price},#{non_amount},#{displaystatus},#{salestatus},#{reg_date})
  ]]>
</insert>

<!-- 물품 옵션 등록 -->
<insert id="addItemOption" parameterType="map">
<![CDATA[
  insert into item_option
  values(null,#{no},#{option})
]]>
</insert>

<!-- 물품 사진 등록 -->
<insert id="addItemPhoto" parameterType="itemvo">
<![CDATA[
  insert into item_photo values(null,#{no},#{photo},#{is_main})
]]>
</insert>
````
- 실행 결과
````
1.성공
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/admin/item/add
MockHttpServletResponse:
           Status = 200
    Error message = null
             Body = {
  "result" : "success",
  "message" : null,
  "data" : {
    "no" : 2,
    "category_no" : 1,
    "title" : "티셔츠",
    "desc_html" : "설명",
    "item_detail_no" : 0,
    "amount" : 100,
    "available_amount" : 100,
    "price" : 10000,
    "non_amount" : false,
    "displaystatus" : false,
    "salestatus" : true,
    "reg_date" : "2019-07-10 00:00:00",
    "multiPartPhoto" : null,
    "photo" : [ "사진1", "사진2" ],
    "is_main" : [ true, false ],
    "name" : [ "빨강", "노랑" ],
    "categoryVo" : {
      "no" : 0,
      "top_category" : "하의",
      "low_category" : "반바지"
    },
    "basketVo" : null
  }
}

2.실패
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/admin/item/add
MockHttpServletResponse:
           Status = 400
    Error message = null
             Body = {
  "result" : "fail",
  "message" : "may not be null",
  "data" : null
}
````
- 코멘트
  - xml에서 DB에 여러번 접근 하는 방법 이외에 하나의 insert로 처리하고 싶었지만 적절한 방법을 찾질 못하여서 @Transactional어노테이션을 사용하여서 sql문을 처리
---
#### 16. 물품 수정 API
````java
//Controller
@RequestMapping(value = "/item/modify", method = RequestMethod.POST)
public ResponseEntity<JSONResult> modifyItem(@RequestBody @Valid ItemVo itemVo, BindingResult result) {
  // 수정 에러 출력
  if (result.hasErrors()) {
    List<ObjectError> list = result.getAllErrors();
    for (ObjectError error : list) {
      return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(error.getDefaultMessage()));
    }
  }
  int resultSql = adminService.modifyItem(itemVo);
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(resultSql));
}
//Dao
public int modifyItem(ItemVo itemVo) {
  // title update
  int result = 0;
  result += sqlSession.update("admin.updateItem", itemVo);
  result += sqlSession.update("admin.updateItemDetail", itemVo);
  return result;
}
````
````xml
<update id="updateItem" parameterType="itemvo">
<![CDATA[
  Update item set title = #{title}, desc_html = #{desc_html} where (no=#{no} and desc_html <> #{desc_html}) or title <> #{title}
]]>
</update>
<!-- 물품 Detail 정보 수정 -->
<update id="updateItemDetail" parameterType="itemvo">
<![CDATA[
  Update item_detail set amount=#{amount}, available_amount=#{available_amount},
  price=#{price}, non_amount=#{non_amount}, displaystatus=#{displaystatus},salestatus=#{salestatus}
  where (no=#{item_detail_no} and item_no=#{no} and amount<>#{amount}) or available_amount <> #{available_amount}
  or price <> #{price} or non_amount <> #{non_amount} or displaystatus <> #{displaystatus} or salestatus <> #{salestatus}
]]>
</update>
````
- 실행 결과
````
1.성공
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/admin/item/modify
MockHttpServletResponse:
           Status = 200
    Error message = null
          Headers = {Content-Type=[application/json;charset=UTF-8]}
     Content type = application/json;charset=UTF-8
             Body = {
  "result" : "success",
  "message" : null,
  "data" : 4
}
2. 실패(Valid)
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/admin/item/modify
MockHttpServletResponse:
           Status = 400
    Error message = null
          Headers = {Content-Type=[application/json;charset=UTF-8]}
     Content type = application/json;charset=UTF-8
             Body = {
  "result" : "fail",
  "message" : "may not be null",
  "data" : null
}
````
- 코멘트
  - Update시 기존에 값과 변경여부에 따른 SQL 작성
  - 처음에 본문 내용도 사진으로 넣는걸로 하려고 하였으나 테이블에서 해당 사진이 어떤값인지 정확히 구분히 어려울것 같아서 테이블 수정함
---
#### 17. 물품 상태 API
````java
//Controller
@RequestMapping(value = "/item/status", method = RequestMethod.POST)
public ResponseEntity<JSONResult> statusItem(@RequestBody ItemVo itemVo, BindingResult result) {
  // 에러 출력
  if (result.hasErrors()) {
    List<ObjectError> list = result.getAllErrors();
    for (ObjectError error : list) {
      return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(error.getDefaultMessage()));
    }
  }
  int resultSql = adminService.statusItem(itemVo);
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(resultSql));
}
//Service
````
````xml
<update id="statusItem">
<![CDATA[
    update item_detail set salestatus=#{salestatus} where item_no=#{no}
]]>
</update>
````
- 실행 결과
````
1.성공

MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/admin/item/status
MockHttpServletResponse:
           Status = 200
    Error message = null
             Body = {
  "result" : "success",
  "message" : null,
  "data" : 1
}
````
- 코멘트
---
#### 18. 물품 삭제 API
````java
//Controller
@RequestMapping(value = "/item/delete", method = RequestMethod.POST)
public ResponseEntity<JSONResult> deleteItem(@RequestBody ItemVo itemVo, BindingResult result) {
  // 삭제 에러 출력
  if (result.hasErrors()) {
    List<ObjectError> list = result.getAllErrors();
    for (ObjectError error : list) {
      return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(JSONResult.fail(error.getDefaultMessage()));
    }
  }
  int resultSql = adminService.deleteItem(itemVo);
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(resultSql));
}
//Dao
public int deleteItem(ItemVo itemVo) {
  int result;
  result = sqlSession.delete("admin.deleteItem_option", itemVo);
  result += sqlSession.delete("admin.deleteItem_photo", itemVo);
  result += sqlSession.delete("admin.deleteItem_detail", itemVo);
  result += sqlSession.delete("admin.deleteItem", itemVo);
  return result;
}
````
````xml
<!--물품 삭제 -->
<delete id="deleteItem" parameterType="itemvo">
<![CDATA[
  DELETE FROM item WHERE no=#{no}
]]>
</delete>

<delete id="deleteItem_detail" parameterType="itemvo">
<![CDATA[
  DELETE FROM item_detail WHERE item_no=#{no}
]]>
</delete>

<delete id="deleteItem_photo" parameterType="itemvo">
<![CDATA[
  DELETE FROM item_photo WHERE item_no=#{no}
]]>
</delete>

<delete id="deleteItem_option" parameterType="itemvo">
<![CDATA[
  DELETE FROM item_option WHERE item_no=#{no}
]]>
</delete>
````
- 실행 결과
````
1.성공
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/admin/item/delete
MockHttpServletResponse:
           Status = 200
    Error message = null
             Body = {
  "result" : "success",
  "message" : null,
  "data" : 6
}
````
- 코멘트
  - SQL문 하나로 합치려고 해보았다가 삭제 순서때문에 에러가 나서 우선은 나눠 놓았습니다.
---
#### 19. 회원 리스트 API
````java
//Controller
@RequestMapping(value = "/memberlist", method = RequestMethod.GET)
public ResponseEntity<JSONResult> memberList() {
  List<UserVo> list = adminService.memberList();
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(list));
}
````
````xml
<select id="getUserList" resultType="uservo">
<![CDATA[
  select no, id, email, name, nickname, addr, tell_ph, cell_ph, join_date, point, saving, bitrhday, massive_mount, upper(grade), email_recv, sms_recv, purchase_cnt from member limit 0,10
]]>
</select>
````
- 실행 결과
````
1.성공
MockHttpServletRequest:
      HTTP Method = GET
      Request URI = /api/admin/memberlist
MockHttpServletResponse:
           Status = 200
    Error message = null
             Body = {
  "result" : "success",
  "message" : null,
  "data" : [ {
    "no" : 5,
    "id" : "tmdwlgk0109",
    "email" : "tmdwlgk0109@daum.com",
    "pw" : null,
    "name" : "하지승",
    "nickname" : "Nellas",
    "tell_ph" : null,
    "cell_ph" : "010-3337-7686",
    "join_date" : "2019-08-02 14:00:28.0",
    "addr" : "DongTan",
    "point" : 100,
    "saving" : 0,
    "birthday" : null,
    "massive_mount" : 0,
    "grade" : null,
    "email_recv" : true,
    "sms_recv" : true,
    "purchase_cnt" : 0,
    "islogin" : false
  } ]
}
````
- 코멘트
---
#### 20. 장바구니 물품 추가 API
````java
//Controller
@RequestMapping(value = "/add", method = RequestMethod.POST)
public ResponseEntity<JSONResult> addItemToBasket(@RequestBody BasketVo basketVo) {
  basketVo = isUser(basketVo);
  basketVo = basketService.addItemToBasket(basketVo);
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(basketVo));
}
````
````xml
<!-- 장바구니 추가 -->
<insert id="addItemToBasket" parameterType="basketvo">
<![CDATA[
  insert into basket
  values(null,
]]>
  <choose>
    <when test="member_no == 0">
    <![CDATA[
      null, #{nonmember_no},
    ]]>
    </when>
    <otherwise>
    <![CDATA[
      #{member_no}, null,
    ]]>
    </otherwise>
  </choose>
<![CDATA[
 #{item_no},#{option_no},#{item_count}, (select (price*0.1) from item_detail where item_no=#{item_no}),
  (select (price*#{item_count}) from item_detail where item_no=#{item_no}))
]]>
  <selectKey keyProperty="no" resultType="long" order="AFTER">
  <![CDATA[
    select last_insert_id()
  ]]>
  </selectKey>
</insert>
````
- 실행 결과
````
1.성공(회원일때)
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/basket/add
MockHttpServletResponse:
           Status = 200
    Error message = null
             Body = {
  "result" : "success",
  "message" : null,
  "data" : {
    "no" : 26,
    "item_no" : 1,
    "member_no" : 5,
    "nonmember_no" : 0,
    "option_no" : 1,
    "item_count" : 2,
    "accmulate" : 100,
    "total_item_price" : 0,
    "nonUserVo" : {
      "no" : 0,
      "mac_addr" : null
    }
  }
}
1.성공(비회원일때)
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/basket/add
MockHttpServletResponse:
           Status = 200
    Error message = null
             Body = {
  "result" : "success",
  "message" : null,
  "data" : {
    "no" : 27,
    "item_no" : 1,
    "member_no" : 0,
    "nonmember_no" : 3,
    "option_no" : 1,
    "item_count" : 2,
    "accmulate" : 100,
    "total_item_price" : 0,
    "nonUserVo" : {
      "no" : 0,
      "mac_addr" : "nomem1"
    }
  }
}
````
- 코멘트
  - 바로구매와 장바구니가 같은것은 어떤식으로든 구매 페이지까지 접근하려면 장바구니를 거치고 난 후에 띄우려고 생각했기 때문입니다.
---
#### 21. 장바구니 물품 삭제 API
````java
//Controller
//Service
````
````xml
````
- 실행 결과
````
1.성공
2.실패
````
- 코멘트
---
#### 22. 장바구니 리스트 출력 API
````java
//Controller
@RequestMapping(value = "/list", method = RequestMethod.POST)
public ResponseEntity<JSONResult> getBasketList(@RequestBody BasketVo basketVo) {
  List<ListVo> list = basketService.getBasketList(basketVo);
  return ResponseEntity.status(HttpStatus.OK).body(JSONResult.success(list));
}
````
````xml
<!-- 장바구니 리스트 -->
<select id="getBasketList" parameterType="basketvo" resultType="listvo">
<![CDATA[
  SELECT a.item_no, e.photo, b.title, a.item_count, (a.item_count * c.price * 0.01) accmulate,(a.item_count * c.price) total_item_price
  FROM
  basket a, item b, item_detail c, item_option d, item_photo e
  WHERE
]]>
<choose>
<when test="member_no!=0">
<![CDATA[
  a.member_no=#{member_no}
]]>
</when>
<otherwise>
<![CDATA[
  a.nonmember_no=#{nonmember_no}
]]>
</otherwise>
</choose>		
<![CDATA[
  and a.item_no=b.no
  and b.no=c.item_no
  and c.item_no=d.item_no
  and d.item_no=e.item_no
  and a.option_no = d.no
  and e.is_main=1
]]>
</select>
````
- 실행 결과
````
1.성공
MockHttpServletRequest:
      HTTP Method = POST
      Request URI = /api/basket/list
MockHttpServletResponse:
           Status = 200
    Error message = null
             Body = {
  "result" : "success",
  "message" : null,
  "data" : [ {
    "item_no" : 1,
    "photo" : "사진1",
    "title" : "타이틀 정보 수정",
    "item_count" : 2,
    "accmulate" : 40,
    "total_item_price" : 4000
  }, {
    "item_no" : 1,
    "photo" : "사진1",
    "title" : "타이틀 정보 수정",
    "item_count" : 2,
    "accmulate" : 40,
    "total_item_price" : 4000
  }, {
    "item_no" : 1,
    "photo" : "사진1",
    "title" : "타이틀 정보 수정",
    "item_count" : 2,
    "accmulate" : 40,
    "total_item_price" : 4000
  }, {
    "item_no" : 1,
    "photo" : "사진1",
    "title" : "타이틀 정보 수정",
    "item_count" : 2,
    "accmulate" : 40,
    "total_item_price" : 4000
  }, {
    "item_no" : 1,
    "photo" : "사진1",
    "title" : "타이틀 정보 수정",
    "item_count" : 2,
    "accmulate" : 40,
    "total_item_price" : 4000
  }, {
    "item_no" : 1,
    "photo" : "사진1",
    "title" : "타이틀 정보 수정",
    "item_count" : 2,
    "accmulate" : 40,
    "total_item_price" : 4000
  }, {
    "item_no" : 1,
    "photo" : "사진1",
    "title" : "타이틀 정보 수정",
    "item_count" : 2,
    "accmulate" : 40,
    "total_item_price" : 4000
  }, {
    "item_no" : 1,
    "photo" : "사진1",
    "title" : "타이틀 정보 수정",
    "item_count" : 2,
    "accmulate" : 40,
    "total_item_price" : 4000
  }, {
    "item_no" : 1,
    "photo" : "사진1",
    "title" : "타이틀 정보 수정",
    "item_count" : 2,
    "accmulate" : 40,
    "total_item_price" : 4000
  }, {
    "item_no" : 1,
    "photo" : "사진1",
    "title" : "타이틀 정보 수정",
    "item_count" : 2,
    "accmulate" : 40,
    "total_item_price" : 4000
  }, {
    "item_no" : 1,
    "photo" : "사진1",
    "title" : "타이틀 정보 수정",
    "item_count" : 2,
    "accmulate" : 40,
    "total_item_price" : 4000
  }, {
    "item_no" : 1,
    "photo" : "사진1",
    "title" : "타이틀 정보 수정",
    "item_count" : 2,
    "accmulate" : 40,
    "total_item_price" : 4000
  } ]
}
````
- 코멘트
---
