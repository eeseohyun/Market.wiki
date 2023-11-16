## posts

community에 필요한 api

**1. index.ts**

질문글을 올리는 api로 POST 요청을 이용한다.

```
const post = await client.post.create({
    data: {
      question,
      user: {
        connect: {
          id: user?.id,
        },
      },
    },
  });
  res.json({ ok: true, post });
}
```

**2. [id].ts**

해당 질문의 상세 내용으로 
- 유저 정보 (`id`, `name`, `avatar`)
- 답글들 (`answer`, `id`, 해당 답글의 유저정보)
- 갯수 (답글들 `answers`, 궁금해요 `wonder`)

```
 const post = await client.post.findUnique({
    where: {
      id: +id!,
    },
    include: {
      user: {
        select: {
          id: true,
          name: true,
          avatar: true,
        },
      },
      answers: {
        select: {
          answer: true,
          id: true,
          user: {
            select: {
              id: true,
              name: true,
              avatar: true,
            },
          },
        },
      },
      _count: {
        select: {
          answers: true,
          wonder: true,
        },
      },
    },
  });
  res.json({ ok: true, post });
}
```