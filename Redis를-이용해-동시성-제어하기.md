### 레디스와 동시성 제어

- 레디스를 이용해서 동시성제어를 할 수 있다 !
- 그런데 왜 할 수 있을까?
    - **레디스는 들어오는 명령어들을 하나의 스레드로 처리**한다.
    - **이를 이용해서 동시성 제어**를 할 수 있다.

그런데, 레디스를 쓴다고 꼭 동시성 제어를 성공적으로 하는 것은 아니다.

아래는 레디스로 동시성 제어를 하는 잘못된 예시이다.

```java
public OrderDetailsResponse orderTickets(Long userId, Long showId, List<SeatDto> seats) {

	//1. 주문요청이 온 Ticket들을 레디스에서 조회해 온다.
	List<CachedTicket> cachedTickets = ticketCacheService.findCachedTickets(showId, seats);

	//2. 주문 요청한 Ticket들이 모두 Available한지 검사한다.
	//   하나라도 Available 하지 않은 것이 있다면 예외를 발생시킨다.
        if (isNotAvailable(cachedTickets)) {
                throw new TicketAlreadyReservedException();
	}
		
	//3. 티켓이 모두 Available 하므로 이후 티켓의 상태를 Selected로 변경하고 저장한다.
        cachedTickets.forEach(ticket -> ticket.isSelected());
	ticketCacheService.save(cachedTickets);
		
	//4. 이후 주문 생성 및 캐시와 DB간의 동기화 로직...
}

private boolean isNotAvailable(List<CachedTicket> cachedTickets) {
    return cachedTickets.stream()
            .anyMatch(ticket -> !ticket.isAvailable());
}
```

레디스는 싱글쓰레드로  동작할지언정, WAS서버는 멀티쓰레드 환경이다.

WAS서버에서 쓰레드 두개가 조회를 동시에 하고, 두 티켓이 모두 Availabilty 라면? 두 쓰레드 모두 티켓 예매 작업을 시작하게 된다.

마찬가지로 똑같이 동시성 문제가 발생하는 것이다.

이 문제는 **동시성을 제어하는 명령어들이 원자 연산으로 묶여져 있지 않기 때문에 똑같이 동시성 문제가 발생**한 것이다.

**레디스가 싱글스레드인 이점을 잘 살려서 동시성을 제어하기 위해서는 원자 연산**을 사용해야 한다. 

레디스에서 제공해주는 명령어 INCR, DECR, SETNX (Set If None Exist)등이 있는데 요런 명령어를 이용해서 동시성을 제어할 수 있다.

가령 재고 관리라고 한다면

```java
public boolean purchaseProduct(String productId) {
        // Redis 키 정의
        String stockKey = "product_stock:" + productId;

        // 재고 감소 (원자적 연산)
        Long stock = redisTemplate.opsForValue().decrement(stockKey); //DECR 명령어

        // 재고가 부족한 경우
        if (stock < 0) {
            // 재고가 없으면 다시 증가시키고, 구매 실패를 리턴
            redisTemplate.opsForValue().increment(stockKey);
            return false;
        }

        // 구매 성공
        return true;
    }
```

**DECR 명령어는 숫자를 -1 하면서, 그 값을 조회해온다.**

아까의 코드와 차이가 나는 부분은 위의 코드는 일단 **재고를 먼저 DECR 한다. 그리고 DECR의 반환값으로 유효성을 검증한다.**

Write - Read - Validation 순으로 진행되는데

**DECR 명령어 단 하나에 Write와 Read 가 모두 들어있다.** 

**따라서 Write와 Read 작업이 원자적으로 묶이게 되고, 이로 인해 동시성 제어가 가능해진다.**

### 레디스에서 트랜잭션을 사용하는 방법

INCR, DECR, SETNX 와 같은 명령어들 사용으로 동시성 제어가 깔끔하게 해결이 안될 때,

각각의 명령어들을 원자적 연산으로 묶고 싶을 수가 있다.

이 때, 레디스의 트랜잭션을 이용하면 된다.

**레디스의 트랜잭션은 사실 별개아니고, 각각의 명령들을 원자적 연산으로 묶는 것이다.** 

**롤백? 그런거 없다. 그냥 단순히 명령어들을 묶는 것 그 이상 그 이하도 아니다.**

레디스에서 이를 구현한 방식은 간단하다.

- 트랜잭션이 시작되면 각각의 명령어를 실행하지 말고, 큐에 담는다.
- 이후에 트랜잭션을 `Exec`하면, 큐에 쌓아 놓은 명령어를 한번에 보낸다.

레디스에서 이렇게 원자 연산을 묶어내는 방법은 두 가지가 있는데

**Multi/Exec 를 사용하거나 LuaScript를 사용하는 방법이 있다.**

추가로 레디스 트랜잭션을 사용할 때 주의사항은 

**항상 실행 시간을 고려 해야 한다**. 레디스가 싱글스레드로 모든 연산을 처리하기 때문에

**하나의 트랜잭션의 소요시간이 너무 길다면, 다른 모든 명령이 Block 당하는 상황**이 일어난다.

### Multi/Exec

**[ 명령어 ]**

- **MULTI**: 트랜잭션의 시작을 선언합니다. 이 명령어 이후의 모든 명령어는 실행되지 않고 큐에 쌓입니다.
- **EXEC**: 트랜잭션을 커밋하여, 큐에 쌓인 모든 명령어를 원자적으로 실행합니다.
- **DISCARD**: 트랜잭션을 취소하고, 큐에 쌓인 명령어들을 모두 제거합니다.
- **WATCH**: 특정 키를 감시합니다. 감시된 키가 트랜잭션 실행 전에 변경되면 트랜잭션은 실패합니다. 이를 통해 낙관적 잠금을 구현할 수 있습니다.

Multi/Exec은 로 단순히 여러 Redis 명령어를 원자적으로 실행하고자 할 때 사용된다.

복잡한 조건부 로직 같은것은 Multi/Exec 로 구현할 수가 없다.

### LuaScript

Lua script는 레디스 서버 즉, 레디스 실행 엔진 내부에 Lua 인터프리터릍 통해서 script를 실행된다.

### 장점

- Round-Trip 비용이 없음
    - Multi/Exec 을 사용할 때, INCR같은 명령어는 레디스서버가 값을 1올림과 동시에 클라이언트에게 해당 값을 반환해주어야 한다.
    - 따라서 Round-Trip-Time (RTT)이 발생하고, 이에 따른 네트워크 오버헤드 비용이 생기게된다.
    - 반면 루아스크립트는 레디스 엔진 안의 인터프리터 에서 처리되기 때문에 네트워크 통신이 딱 한번만 이루어진다.
- 복잡한 조건로직, 반복문, 계산 사용 가능.

### 단점

- 루아스크립트를 사용할 때 별도의 라이브러리가 없어 문자열로 작성할 수 밖에 없다.
- 코드 디버깅이 힘들어지고, 가독성이 떨어진다.
- 따라서 간단한 것 들은 Multi/Exec을 사용하고, 명령어가 너무 많거나,
    
    Multi/Exec로 해결이 안되는 복잡한 로직이 있다면 루아스크립트를 사용하자.