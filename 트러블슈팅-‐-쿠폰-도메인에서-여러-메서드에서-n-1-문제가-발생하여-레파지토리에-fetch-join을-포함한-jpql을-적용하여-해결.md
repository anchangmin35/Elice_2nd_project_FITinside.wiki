# 1. 문제 상황 파악

- 쿠폰 보유 회원 목록 조회 시 CouponMember 테이블에서 특정 쿠폰 id에 해당하는 CouponMember 객체를 가져오는 메서드 호출함

```java
// CouponAdminService.java 의 findCouponMembers() 메서드 내부
Page<CouponMember> couponMembers = couponMemberRepository.findByCoupon_Id(pageRequest, couponId);

// CouponMemberRepository.java
Page<CouponMember> findByCoupon_Id(Pageable pageable, Long couponId);
```

- 의도한 바는 쿠폰id를 비교해서 가져오는 쿼리 한 번 발생하는 것
    
    ⇒ 그러나 의도한 쿼리 이외에 쿼리가 3개 더 생성되었음!
    

![1.png](https://img.notionusercontent.com/s3/prod-files-secure%2Fd85fd78d-de88-4966-9b27-62e3e2e8c2a0%2F3bac7579-5099-4e58-bc12-6b7ac66a3ada%2F1.png/size/w=2000?exp=1730267257&sig=TkU1-Cr6pZqZnGBZJrYBfsi6mPHr8hD2oM1T08mJaKI)

![2.png](https://img.notionusercontent.com/s3/prod-files-secure%2Fd85fd78d-de88-4966-9b27-62e3e2e8c2a0%2F8970e107-3d76-4e12-abf7-00c99de8832f%2F2.png/size/w=2000?exp=1730267276&sig=dKhMbSTmN3EWw8hvfL1q1v_dIZCkfu7dYQnLmMF9SBE)

- 추가적으로 발생한 3개의 쿼리는 쿠폰을 보유한 회원을 조회하는 쿼리임을 확인

![쿠폰 보유한 회원 수 : 3명](https://img.notionusercontent.com/s3/prod-files-secure%2Fd85fd78d-de88-4966-9b27-62e3e2e8c2a0%2F9ae809c6-2333-42d0-959c-1df8b77004f3%2Fimage.png/size/w=2000?exp=1730267310&sig=ktJrphPFrctHBMpUQuUTksJDGs5pfW4JfSDqyk9aUcQ)

쿠폰 보유한 회원 수 : 3명

# 2. 문제 발생 조건 파악

- 위의 코드까지는 쿼리가 의도한대로 (1번) 실행됨을 확인함

```java
// CouponMember.java

@ManyToOne(fetch = FetchType.LAZY)  // 단방향 다대일 연관관계
@JoinColumn(name = "member_id")
private Member member;
```

⇒ CouponMember 엔티티에서 Member 객체에 대해서는 지연로딩이 설정되어 있기 때문에 프록시 객체를 조회함 (DB로 쿼리는 전송하지 않지만 객체가 조회됨)

---

📌 `em.getReference()` : 데이터베이스 (실제) 조회를 미루는 가짜 엔티티 객체를 조회함

⇒ 껍데기만 갖고 있음

- 프록시 객체 : 실제 객체의 참조 (target) 보관함
    - 프록시 객체를 호출하게 되면 프록시 객체가 실제 객체의 메소드를 호출하는 것

---

- 그렇다면 왜 DB로 쿼리를 추가적으로 날리는 것인가?
    - 위의 코드가 문제가 아닌 추가적인 코드에서 문제가 발생한 것
    - 지연로딩 설정으로 프록시 객체로 조회했지만 실제 사용 시점에는 DB에 조회하는 쿼리를 날리기 때문!
    - 실제 사용 시점
    
    ```java
    // 위에서 작성한 코드
    Page<CouponMember> couponMembers = couponMemberRepository.findByCoupon_Id(pageRequest, couponId);
    
    // 위의 코드 실행 후 아래 코드가 실행됨 => 실제 사용 시점!
    // CouponMember를 CouponMemberResponseDto로 변환
    List<CouponMemberResponseDto> dtos = couponMembers.stream()
            .map(couponMember -> CouponMapper.INSTANCE.toCouponMemberResponseDto(couponMember.getMember()))
            .collect(Collectors.toList());
    ```
    
    ⇒ Member를 프록시 객체로 조회하고 `couponMember.getMember()` 를 통해서 실제 객체에 접근해야 할 때 DB에 조회하는 쿼리가 날라간 것임
    

---

⭐ N+1 문제로 인한 발생 가능 문제점

지금은 쿠폰을 보유한 회원이 3명뿐이여서 쿼리가 3개(n개) 추가적으로 날라갔지만 
만약 쿠폰 보유 회원이 백만명이라면?

⇒ DB에 날리는 쿼리 수가 많아지면 많아질 수록 성능 저하가 심해질 것! 

---

# 3. 해결 방법 및 결과 검증

[https://velog.io/@jinyoungchoi95/JPA-모든-N1-발생-케이스과-해결책](https://velog.io/@jinyoungchoi95/JPA-%EB%AA%A8%EB%93%A0-N1-%EB%B0%9C%EC%83%9D-%EC%BC%80%EC%9D%B4%EC%8A%A4%EA%B3%BC-%ED%95%B4%EA%B2%B0%EC%B1%85)

## ~~3-1. 즉시 로딩 사용~~

- “한 번에 가져오면 되지 않을까?” 라는 생각으로 즉시 로딩을 적용함

```java
// CouponMember.java

@ManyToOne(fetch = FetchType.EAGER)  // 즉시 로딩 적용
@JoinColumn(name = "member_id")
private Member member;
```

- 전송된 쿼리 결과 확인 ⇒ 해결 x

![11.png](https://img.notionusercontent.com/s3/prod-files-secure%2Fd85fd78d-de88-4966-9b27-62e3e2e8c2a0%2F03cf2702-12b4-4f75-b0eb-a57e3a8d415c%2F11.png/size/w=2000?exp=1730267414&sig=kgWTutBtnQtEB2G61Wt0CZQaTYv41jeRxNtJblvceXU)

![22.png](https://img.notionusercontent.com/s3/prod-files-secure%2Fd85fd78d-de88-4966-9b27-62e3e2e8c2a0%2F8ea5dcbc-109d-4f2b-8afe-d127117d857c%2F22.png/size/w=2000?exp=1730267424&sig=VBfrLaywVqRaPBmfEZB7DbUNfBMzu8V1NaD32MNCm88)

---

📌 여전히 N+1 문제가 발생하는 이유는?

1. 조건에 맞는 CouponMember 객체를 조회함
2. Member 객체에 대해 `fetch = FetchType.*EAGER`* 임을 확인하고 JPA가 조회한 모든 CouponMember에 대해 Member를 조회함
    
    ⇒ 이 때 의도하지 않은 3개 (n개) 의 쿼리가 발생하는 것!
    
---

## 3-2. fetch join 사용

---

📌 fetch join 이란?

![image.png](https://img.notionusercontent.com/s3/prod-files-secure%2Fd85fd78d-de88-4966-9b27-62e3e2e8c2a0%2F60b46d87-4ce1-420a-b9e8-4f6915effc07%2Fimage.png/size/w=2000?exp=1730267460&sig=Jdkxkb2hV_UR9A-wpTuBvJTnk4iUNIlBEDVaevU8ZVo)

![image.png](https://img.notionusercontent.com/s3/prod-files-secure%2Fd85fd78d-de88-4966-9b27-62e3e2e8c2a0%2F818d8915-f9d2-4876-9938-75957765c10d%2Fimage.png/size/w=2000?exp=1730267470&sig=aZcr7nJ4hliYm3Kze2GXy2DHATakERsEAeprPEIuyF8)

---

- 서비스 단의 메서드(위의 코드)에서 Member 객체를 바로 사용하기 때문에 (fetch) join 을 통해 한 번의 쿼리로 모두 가져오도록 해결해야 함

```java
// CouponMemberRepository.java

Page<CouponMember> findByCoupon_Id(Pageable pageable, Long couponId);
```

- 기존 메서드가 생성하는 쿼리 ( `?` : 넘어오는 파라미터)

```sql
SELECT * FROM coupon_member cm 
WHERE cm.coupon_id = ? 
LIMIT ? OFFSET ?
```

- fetch join 사용한 jpql 쿼리 적용

```java
@Query("SELECT cm " +
        "FROM CouponMember cm " +
        "JOIN FETCH cm.member " +
        "WHERE cm.coupon.id = :couponId")
Page<CouponMember> findByCoupon_Id(@Param("couponId") Long couponId, Pageable pageable);
```

- fetch join 결과 쿼리 로그 확인
⇒ CouponMember와 Member를 join 한 쿼리가 단 한번만 나감을 확인함!

![image.png](https://img.notionusercontent.com/s3/prod-files-secure%2Fd85fd78d-de88-4966-9b27-62e3e2e8c2a0%2Faccee897-0e0b-465b-87c4-5fb398e357ae%2Fimage.png/size/w=2000?exp=1730267495&sig=i6kK0l6CRQTUB0ES1qImOYUA9A_teb6YM_PAIRzyYhI)

- 실제 사용 하는 코드 (`couponMember.getMember()` ) 는 변함이 없는데 왜 쿼리는 한 번만 나갈까?
1. 조인 쿼리를 통해서 CouponMember와 관련된 Member 정보도 같이 db에서 조회함
2. db에서 쿼리 결과를 받으면 JPA가 결과를 엔티티 객체에 매핑함
    1. 각 행은 CouponMember 엔티티와 관련된 Member 엔티티로 매핑됨
    2. JPA는 각 필드를 적절한 엔티티 필드에 바인딩함
3. 매핑된 엔티티는 영속성 컨텍스트에 저장됨
    1. 여기서는 CouponMember 객체, Member객체가 모두 영속성 컨텍스트에 저장됨
    2. 이후에 실제사용 (참조) 할 때는 쿼리가 발생하지 않는 것!
    
    ---
    📌 영속성 컨텍스트에 CouponMember 객체, Member 객체가 모두 저장되었는지 확인
    
    ```java
    // 기존 코드
    Page<CouponMember> couponMembers = couponMemberRepository.findByCoupon_Id(couponId, pageRequest);
    
    // 영속성 컨텍스트에서 객체를 가져와 확인하는 코드
    for (CouponMember couponMember : couponMembers.getContent()) {
        // CouponMember가 영속성 컨텍스트에 있는지 확인
        if (entityManager.contains(couponMember)) {
            System.out.println("CouponMember ID " + couponMember.getId() + " is managed.");
        } else {
            System.out.println("CouponMember ID " + couponMember.getId() + " is NOT managed.");
        }
    
        // Member 객체가 영속성 컨텍스트에 있는지 확인
        Member member = couponMember.getMember();
        if (entityManager.contains(member)) {
            System.out.println("Member ID " + member.getId() + " is managed.");
        } else {
            System.out.println("Member ID " + member.getId() + " is NOT managed.");
        }
    }
    ```
    
    - 실행 결과 ⇒ 모두 영속성 컨텍스트에 저장되어 있음을 확인!
    
    ![image.png](https://img.notionusercontent.com/s3/prod-files-secure%2Fd85fd78d-de88-4966-9b27-62e3e2e8c2a0%2F8ea02d45-efc7-442c-abae-797ad33f0661%2Fimage.png/size/w=2000?exp=1730267525&sig=9bbxR4x9Ket55IPVeLq0awhOkwT4I4E3KJ0OXeievYw)
    
    ---
    

- 페이징도 여전히 잘 적용됨을 확인

![image.png](https://img.notionusercontent.com/s3/prod-files-secure%2Fd85fd78d-de88-4966-9b27-62e3e2e8c2a0%2F4ea69307-81e1-45f9-ad76-78dcb7d0b052%2Fimage.png/size/w=2000?exp=1730267542&sig=j-sPi0Q-hFmi4_HHP2Izzi8sG_HnnfRDVYIasdPulEo)

![image.png](https://img.notionusercontent.com/s3/prod-files-secure%2Fd85fd78d-de88-4966-9b27-62e3e2e8c2a0%2F651de3e5-9c46-4b81-b3c1-1b45e10764ff%2Fimage.png/size/w=2000?exp=1730267551&sig=xKnsPf1fB6qrhrCjE2VzgUQ21IIdhF98sng52dhmKms)

---

# 4. 해당 도메인에서 발생한 동일한 문제 해결

## 4-1. CouponAdminService의 `findMembersWithOutCoupons()` 메서드 (쿠폰 미보유 회원 목록 조회 메서드)

- 문제점
    - 전체 회원 목록 조회 (`memberRepository.findAll()` ⇒ 쿼리 1회)
    - 각 회원에 대해 CouponMember 객체 조회 (`couponMemberRepository.existsByMember_IdAndCoupon_Id(member.getId(), couponId)` ⇒ 쿼리 n회)

- 기존 코드

```java
// CouponAdminService의 findMembersWithOutCoupons() 중

// 전체 회원 목록
List<Member> members = memberRepository.findAll();

List<CouponMemberResponseDto> dtos = new ArrayList<>();
for (Member member : members) {

    // 쿠폰 보유 현황에 존재하지 않는 경우에만 리스트에 추가
    if(!couponMemberRepository.existsByMember_IdAndCoupon_Id(member.getId(), couponId)) {

        dtos.add(CouponMemberResponseDto.builder()
                .userName(member.getUserName())
                .email(member.getEmail())
                .build());
    }
}

// CouponMemberRepository 중
boolean existsByMember_IdAndCoupon_Id(Long memberId, Long couponId);
```

- 변경 코드

```java
// CouponAdminService의 findMembersWithOutCoupons() 중

// 쿠폰을 보유하지 않은 CouponMember 목록 조회 (n+1 문제 해결)
List<CouponMember> couponMembersWithoutCoupons = couponMemberRepository.findCouponMembersWithoutCoupons(couponId);

List<CouponMemberResponseDto> dtos = couponMembersWithoutCoupons.stream()
        .map(couponMember -> CouponMemberResponseDto.builder()
                .userName(couponMember.getMember().getUserName())
                .email(couponMember.getMember().getEmail())
                .build())
        .collect(Collectors.toList());

// CouponMemberRepository 중
@Query("SELECT cm " +
        "FROM CouponMember cm " +
        "JOIN FETCH cm.member " +
        "WHERE cm.member.id NOT IN " +
            "(SELECT cm2.member.id " +
            "FROM CouponMember cm2 " +
            "WHERE cm2.coupon.id = :couponId)")
List<CouponMember> findCouponMembersWithoutCoupons(@Param("couponId") Long couponId);
```

## 4-2. CouponService의 `findAllCoupons()` 메서드 (보유 쿠폰 모두 조회하는 메서드)

- 문제점
    - 조건에 따라 CouponMember를 조회함 (쿼리 1회)
    - 조회한 CouponMember 를 DTO로 변환하는 과정에서 Mapper 클래스로 쿠폰을 넘김 ⇒ 실제 사용! (`couponMember.getCoupon()` ⇒ 쿼리 n회)
    - Mapper 클래스 (Impl) 에서 카테고리 조회 ⇒ 실제 사용! (`getCategory()` ⇒ 쿼리 n회)

⇒ 총 1+n+n 회의 쿼리가 발생!!

- 기존 코드

```java
// CouponService의 findAllCoupons() 메서드 중 

Page<CouponMember> couponMembers;
if(includeInActiveCoupons) {     // 비활성화 쿠폰 포함
		couponMembers = couponMemberRepository.findByMember_Id(pageRequest, loginMemberId);
} else {                        // 활성화 쿠폰만 조회
    couponMembers = couponMemberRepository.findByMember_IdAndCoupon_ActiveIsAndUsed(pageRequest, loginMemberId, true, false);
}

List<CouponResponseDto> dtos = new ArrayList<>();

// coupon -> List<CouponResponseDto>
for (CouponMember couponMember : couponMembers) {

    CouponResponseDto couponResponseDto = CouponMapper.INSTANCE.toCouponResponseDto(couponMember.getCoupon());
    couponResponseDto.setUsed(couponMember.isUsed());   // 사용 여부 설정
    if(couponMember.isUsed()) couponResponseDto.setActive(false);
    dtos.add(couponResponseDto);
}

// CouponMemberRepository 중
Page<CouponMember> findByMember_Id(Pageable pageable, Long memberId);
Page<CouponMember> findByMember_IdAndCoupon_ActiveIsAndUsed(Pageable pageable, Long memberId, boolean active, boolean used);
```

- 변경 코드

```java
// CouponService의 findAllCoupons() 메서드 중 

Page<CouponMember> couponMembers;
if(includeInActiveCoupons) {     // 비활성화 쿠폰 포함
    couponMembers = couponMemberRepository.findByMemberIdWithCouponsAndCategories(loginMemberId, pageRequest);
} else {                        // 활성화 쿠폰만 조회
    couponMembers = couponMemberRepository.findByMemberIdAndCouponActiveAndUsed(loginMemberId, true, false, pageRequest);
}

List<CouponResponseDto> dtos = new ArrayList<>();

// coupon -> List<CouponResponseDto>
for (CouponMember couponMember : couponMembers) {

    CouponResponseDto couponResponseDto = CouponMapper.INSTANCE.toCouponResponseDto(couponMember.getCoupon());
    couponResponseDto.setUsed(couponMember.isUsed());   // 사용 여부 설정
    if(couponMember.isUsed()) couponResponseDto.setActive(false);
    dtos.add(couponResponseDto);
}

// CouponMemberRepository 중

@Query("SELECT cm FROM CouponMember cm " +
        "JOIN FETCH cm.coupon c " +
        "LEFT JOIN FETCH c.category " +
        "WHERE cm.member.id = :memberId " +
        "ORDER BY c.expiredAt ASC")
Page<CouponMember> findByMemberIdWithCouponsAndCategories(@Param("memberId") Long memberId, Pageable pageable);

@Query("SELECT cm FROM CouponMember cm " +
        "JOIN FETCH cm.coupon c " +
        "LEFT JOIN FETCH c.category " +
        "WHERE cm.member.id = :memberId AND c.active = :active AND cm.used = :used " +
        "ORDER BY c.expiredAt ASC")
Page<CouponMember> findByMemberIdAndCouponActiveAndUsed(@Param("memberId") Long memberId, @Param("active") boolean active, @Param("used") boolean used, Pageable pageable);
```

- 변경 결과 확인

![활성화 쿠폰만 조회 시 ⇒ n+1 문제 해결](https://img.notionusercontent.com/s3/prod-files-secure%2Fd85fd78d-de88-4966-9b27-62e3e2e8c2a0%2F5cba75c7-8068-4387-8319-c8afdfbf4708%2Fimage.png/size/w=2000?exp=1730267583&sig=GNhTJfqpbprPd9IK1MhQ2Z8lGQfcMEHPID8yoZuwSWI)

활성화 쿠폰만 조회 시 ⇒ n+1 문제 해결

![비활성화 쿠폰도 모두 조회 시 ⇒ n+1 문제 해결](https://img.notionusercontent.com/s3/prod-files-secure%2Fd85fd78d-de88-4966-9b27-62e3e2e8c2a0%2F293a4d61-6665-4bf0-8279-c45447baffbd%2Fimage.png/size/w=2000?exp=1730267603&sig=30fszzp8IB2GzzICb1DipDaOy0duGD817eD-0jC3tkE)

비활성화 쿠폰도 모두 조회 시 ⇒ n+1 문제 해결

## 4-3. CouponService의 `findAllAvailableCoupons()` 메서드 (특정 상품에 적용 가능한 쿠폰 조회 메서드)

- 문제점
    - memberId와 categoryId 조건에 따라 CouponMember 조회함 (`couponMemberRepository.findByMember_IdAndCoupon_Category_Id`() ⇒ 쿼리 1번)
    - couponMember 객체의 Coupon을 실제 사용 (`couponMember.getCoupon()` ⇒ 쿼리 n번)

- 기존 코드

```java
// CouponService의 findAllAvailableCoupons() 메서드 중

List<CouponMember> couponMembers = couponMemberRepository.findByMember_IdAndCoupon_Category_Id(loginMemberId, product.getCategory().getId());

List<AvailableCouponResponseDto> dtos = new ArrayList<>();
for (CouponMember couponMember : couponMembers) {

    // 쿠폰이 유효하지 않은 경우
    if(!couponMember.getCoupon().isActive()) continue;

    // 상품 가격이 최소 주문 금액보다 적은 경우
    if(couponMember.getCoupon().getMinValue() > product.getPrice()) continue;

    // 상품을 이미 사용한 경우
    if(couponMember.isUsed()) continue;

    AvailableCouponResponseDto availableCouponResponseDto = CouponMapper.INSTANCE.toAvailableCouponResponseDto(couponMember.getCoupon());
    availableCouponResponseDto.setCouponMemberId(couponMember.getId());
    dtos.add(availableCouponResponseDto);
}

// CouponMemberRepository 중

// 적용 가능한 CouponMember 리스트 반환 (카테고리 없는 엔티티도 반환)
@Query("SELECT cm FROM CouponMember cm " +
        "WHERE cm.member.id = :memberId AND " +
        "(cm.coupon.category.id = :categoryId OR cm.coupon.category IS NULL)")
List<CouponMember> findByMember_IdAndCoupon_Category_Id(@Param("memberId") Long memberId, @Param("categoryId") Long categoryId);

```

- 변경 코드

```java
// CouponService의 findAllAvailableCoupons() 메서드는 동일

// CouponMemberRepository 중
@Query("SELECT cm FROM CouponMember cm " +
        "JOIN FETCH cm.coupon c " +
        "LEFT JOIN FETCH c.category " + // 카테고리가 없는 경우도 고려
        "WHERE cm.member.id = :memberId AND " +
        "(c.category.id = :categoryId OR c.category IS NULL)")
List<CouponMember> findByMember_IdAndCoupon_Category_Id(@Param("memberId") Long memberId, @Param("categoryId") Long categoryId);
```

- 변경 결과 확인

![n+1 문제 해결](https://img.notionusercontent.com/s3/prod-files-secure%2Fd85fd78d-de88-4966-9b27-62e3e2e8c2a0%2F7ccc44e0-3248-4c43-a694-3f1e191d44af%2Fimage.png/size/w=2000?exp=1730267627&sig=Ga5unwEzYd0GVZgFTPiT97fDj8ejuGt2ECJ3j2rWJNo)

n+1 문제 해결

## 4-4. CouponService의 `findMyWelcomeCoupons()` 메서드 (보유한 웰컴 쿠폰 목록 조회 메서드)

- 문제점
    - 이름에 “웰컴” 이 들어가는 쿠폰 목록 조회 (`couponMemberRepository.findByMember_IdAndCoupon_Name_Contains()` ⇒ 쿼리 1번)
    - 조회한 CouponMember 에서 쿠폰 조회 (`couponMember.getCoupon()` ⇒ 쿼리 n번)

- 기존 코드

```java
// CouponService 의 findMyWelcomeCoupons() 메서드 중

List<CouponMember> couponMembers = couponMemberRepository.findByMember_IdAndCoupon_Name_Contains(loginMemberId, "웰컴");

List<Long> couponIds = new ArrayList<>();
for (CouponMember couponMember : couponMembers) {

    couponIds.add(couponMember.getCoupon().getId());
}

// CouponMemberRepository 중
List<CouponMember> findByMember_IdAndCoupon_Name_Contains(Long memberId, String couponName);
```

- 변경 코드

```java
// Couponservice 변경 x

// CouponMemberRepository 중
@Query("SELECT cm FROM CouponMember cm " +
        "JOIN FETCH cm.coupon c " +
        "WHERE cm.member.id = :memberId AND c.name LIKE %:couponName%")
List<CouponMember> findByMember_IdAndCoupon_Name_Contains(@Param("memberId") Long memberId, @Param("couponName") String couponName);
```

- 변경 결과 확인

![n+1 문제 해결](https://img.notionusercontent.com/s3/prod-files-secure%2Fd85fd78d-de88-4966-9b27-62e3e2e8c2a0%2F0256f390-0c63-42fb-8569-00954f1908f2%2Fimage.png/size/w=2000?exp=1730267640&sig=pdUk6VdGuZ0-bbQzR7bdVVvRYgBXC4bT_gML4t-NzeU)

n+1 문제 해결

## 4-5. CouponService의 findWelcomeCoupons() 메서드 (웰컴 쿠폰 목록 전체 조회)

- 문제점
    - 이름에 “웰컴”이 들어간 Coupon 목록 조회 (`couponRepository.findByNameContains()` ⇒ 쿼리 1번)
    - Mapper 클래스의 dto로 변환하는 메서드에서 카테고리 조회 (`coupon.getCategory()` ⇒ 쿼리 n번)

- 기존 코드

```java
// CouponService의 findWelcomeCoupons() 메서드 중

List<Coupon> coupons = couponRepository.findByNameContains("웰컴");

List<CouponResponseDto> dtos = new ArrayList<>();

// coupon -> List<CouponResponseDto>
for (Coupon coupon : coupons) {

    CouponResponseDto couponResponseDto = CouponMapper.INSTANCE.toCouponResponseDto(coupon);
    dtos.add(couponResponseDto);
}

// CouponRepository 중
List<Coupon> findByNameContains(String name);
```

- 변경 코드

```java
// CouponService의 findWelcomeCoupons() 변경 x

// CouponRepository 중
@Query("SELECT c FROM Coupon c " +
        "LEFT JOIN FETCH c.category " + // 카테고리가 null인 경우도 포함
        "WHERE c.name LIKE %:name%")
List<Coupon> findByNameContains(@Param("name") String name);
```

- 변경 결과 확인

![n+1 문제 해결](https://img.notionusercontent.com/s3/prod-files-secure%2Fd85fd78d-de88-4966-9b27-62e3e2e8c2a0%2F0bc6dc8f-6886-4f94-a9e4-480535be63e1%2Fimage.png/size/w=2000?exp=1730267654&sig=0lxkYPRmLFl6NSObu08JHL7IJGmza-DBDt2I2LturvA)

n+1 문제 해결