RDB의 초당 트랜잭션 처리량은 수천건, nosql(redis)은 약 10만이다.

그래서 클라이언트의 인증을 처리하는 작업은 nosql로 넘기는 것이 좋고,

nosql로 넘긴다는 것은 nosql의 장점인 read를 활용한다는 것이다.

그러면 인증을 단순한 id/pw로 read/write 작업을 수행하는 것이 아니라,

JWT같은 토큰 발급 형태로 구성하고, 토큰의 유효성을 검사하는 방식으로 한다. 토큰의 ID를 redis에 저장하고

read 작업만으로 인증을 수행한다.

여기에 수백만의 접속을 받으려면 redis를 scale out해야 하고, scale out한 redis들을 적절히 골라줄 로드밸런서를 앞에 놓게 된다.

그러면 redis의 확장에 따른 수백만의 인증을 처리할 수 있는 인증 서버 구성을 할 수 있다.

핵심은 read/write 작업과 read 작업을 분리해서 read 작업을 nosql로 넘기는 것이에요