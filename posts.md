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

**2. [id] / index.ts**

해당 질문의 상세 내용을 받아오는 api로 
- 유저 정보 (`id`, `name`, `avatar`)
- 답글들 (`answer`, `id`, 해당 답글의 유저정보)
- 갯수 (답글들 `answers`, 궁금해요 `wonder`)
- 궁금해요 여부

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
  const isWondered = Boolean(
    await client.wonder.findFirst({
      where: {
        postId: +id!,
        userId: user?.id,
      },
      select: {
        id: true,
      },
    })
  );
  res.json({ ok: true, post, isWondered });
}
```

**3. [id] / wonder.ts**

궁금해요 버튼 요청 api로
좋아요와 로직은 같다.
```
  const alreadyExist = await client.wonder.findFirst({
    where: {
      userId: user?.id,
      postId: +id!,
    },
    select: {
      id: true,
    },
  });
  if (alreadyExist) {
    await client.wonder.delete({
      where: {
        id: alreadyExist.id,
      },
    });
  } else {
    await client.wonder.create({
      data: {
        user: {
          connect: {
            id: user?.id,
          },
        },
        post: {
          connect: {
            id: +id!,
          },
        },
      },
    });
  }
  res.json({ ok: true });
```