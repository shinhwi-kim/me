# N+1 Problem

연관된 데이터를 조회할 때, 1번의 쿼리로 부모 목록을 가져온 뒤, 각 row마다 자식 데이터를 조회하는 쿼리를 N번 추가로 날리는 문제. ORM 사용 시 특히 흔하게 발생.

#### typescript + ORM
```typescript
const posts = await postRepository.find();

for (const post of posts) {
  post.comments = await commentRepository.find({
    where: {
      postId: post.id,
    },
  });
}
```

db 입장에서는
```
SELECT * FROM posts;              -- 1번
-- posts가 100개면
SELECT * FROM comments WHERE post_id = 1;   -- N번
SELECT * FROM comments WHERE post_id = 2;
...
```
총 101번의 쿼리 (1 + N) → 네트워크 round-trip 비용이 쌓여서 느려짐


#### Lazy loading의 상황 (연관 엔티티를 "실제로 접근하는 시점"에 쿼리를 날리도록 설계)
```typescript
const posts = await postRepository.find();

for (const post of posts) {
  console.log(post.comments);
}
```
db입장에서는
```
post.comments 접근
      ↓
comments 아직 안 가져왔네?
      ↓
SELECT * FROM comments WHERE post_id = ?
      ↓
DB 요청


SELECT posts
     ↓
post 1의 comments 접근 → SELECT comments WHERE post_id=1
post 2의 comments 접근 → SELECT comments WHERE post_id=2
post 3의 comments 접근 → SELECT comments WHERE post_id=3
...
```

# Eager loading
> 데이터를 조회할 때 연관된 객체나 데이터까지 **처음부터 함께 불러오는** 쿼리 최적화 및 데이터 적재 전략

#### Join fetch: 
처음부터 JOIN으로 한 번에 가져옴 (`JOIN FETCH`, `include`, `preload` 등 ORM마다 이름 다름)
   - 단점: 1:N에서 N이 크면 결과 row가 뻥튀기(중복)됨
#### Batch loading (IN 절)
부모 목록의 id들을 모아서 `WHERE post_id IN (1,2,3,...,100)`처럼 한 번에 조회 (DataLoader 패턴, JPA `@BatchSize`)
#### 비정규화/역정규화
자주 같이 조회되는 데이터를 미리 합쳐서 저장 (읽기 최적화, NoSQL에서 흔한 접근)

