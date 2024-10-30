1. 문제 상황 파악
- JWT 토큰 인증 관련 예외가 아닌 경우 (ex. url 오타, 요청 본문에 들어갈 값의 타입 오류 등등) 에도 401 에러가 반환되는 문제를 파악함

1. 문제 발생 조건 파악
    - 토큰이 유효한데도 401에러가 나는 이유
        1. jwt 필터가 유효성 검사 ok
        2. 요청 본문이나 경로 변수 등의 유효성 검사에서 문제 발생하면 jwt 필터가 아닌 spring mvc에 의해 처리됨 (스프링 mvc가 오류 발생시키는 것)
        3. 오류가 발생한 지점에서 제대로 처리되지 않으면 스프링 시큐리티의 기본 동작에 따라 401 에러 반환 가능 => 인증이 실패되었다고 간주!

1. 결과 검증, 해결
    - 해결 : CustomExceptionHandler 등에 유효성 검사 예외 처리를 추가함
    
    ```java
    @ControllerAdvice
    public class CustomExceptionHandler {
    		@ExceptionHandler(CustomException.class)
    		protected ResponseEntity<ErrorResponseEntity> handleCustomException(CustomException e) {
    		    return ErrorResponseEntity.toResponseEntity(e.getErrorCode());
    		}
    
    		// 유효성 검사 예외 처리
    		@ExceptionHandler(MethodArgumentNotValidException.class)
    		protected ResponseEntity<ErrorResponseEntity> handleValidationExceptions(MethodArgumentNotValidException ex) {
    		    String errorMessage = ex.getBindingResult().getFieldErrors().stream()
    		        .map(error -> error.getField() + ": " + error.getDefaultMessage())
    		        .collect(Collectors.joining(", "));
    
    		    return ResponseEntity.status(HttpStatus.BAD_REQUEST)
    		            .body(ErrorResponseEntity.builder()
    		                    .status(HttpStatus.BAD_REQUEST.value())
    		                    .code("VALIDATION_ERROR") // 적절한 에러 코드 설정
    		                    .message("Validation failed: " + errorMessage)
    		                    .build());
    		}
    }
    
    ```