- **Security 로그인 유저, Oauth2 로그인 유저로 만들어지는 SecurityContextHolder. authentication.getName()의 차이**
    1. 문제 상황 파악
        - Security 로그인 유저의 정보를 가져오는 방식으로 Oauth2 로그인 유저의 정보를 가져 올 때 illegalargumentexception 오류 발생
    2. 문제 발생 조건 파악
        - Security 로그인 유저로 로그인 후 마이페이지 접근 시 정보 열람 정상
        - Oauth 로그인 유저로 로그인 후 마이페이지 접근 시 정보 열람 불가
    3. 결과 검증, 해결
    - 회원의 인증 정보를 가지고있는 SecurityContextHolder.getContext().getAuthentication()로 객체를 가져온 후
    - authentication.getName()로 가져온 데이터가 멤버 id가 아닐 것이라 판단
        - 디버깅 결과
            - Security 로그인 유저
                - `authentication.Principal = org.springframework.security.core.userdetails.User [Username=1, Password=[PROTECTED], Enabled=true, ...`
            - Oauth 로그인 유저
                - `authentication.Principal = org.springframework.security.core.userdetails.User [Username=둘루, Password=[PROTECTED], Enabled=true, ...`
        - Username이 로그인 방식에 따라 달라짐을 확인
        - 기존에 `Long.parseLong(authentication.getName());`로 회원의 아이디를 사용했지만 Oauth 회원은 파싱에서 에러가 발생
        - 파싱 중 오류가 발생하면 Oauth 유저로 판단, 유저 네임을 찾아 반환하는 방식을 추가하여 해결
        
        ```java
        try { 
        		// 인증된 이름을 ID로 변환하여 반환 
        		return Long.parseLong(authentication.getName());
        } catch (NumberFormatException e) { 
        		// 파싱 실패 시 memberRepository를 사용하여 이름으로 멤버 ID 조회 
        		Member member = memberRepository.findByUserName(authentication.getName())
        		.orElseThrow(() -> new CustomException(ErrorCode.USER_NOT_FOUND));
        		 // 조회된 멤버의 ID 반환 
        		return member.getId();
        }
        ```