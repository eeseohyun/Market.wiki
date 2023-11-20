## streams

라이브 방송에 필요한 api

**1. index.ts**

라이브 방송을 시작하거나 현재 켜져있는 라이브 방송들을 불러오는 `GET`, `POST` 요청

- GET
```
 const streams = await client.stream.findMany({});
```

- POST
```
const stream = await client.stream.create({
      data: {
        name,
        price,
        description,
        user: {
          connect: {
            id: user?.id,
          },
        },
      },
    });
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
![스크린샷 2023-11-17 오전 1 30 52](https://github.com/eeseohyun/Market/assets/87015084/5750e837-5512-4cf9-bab6-80b0257a2af5)

수정 ) <br />
답변들을 모두 불러오지 않을 것임!
- 페이지네이션
- 무한스크롤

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


**4. [id] / answers.ts**

- 답변 post api
- query.id로 해당 질문글(`post`)와 연결한다.
```
 const newAnswer = await client.answer.create({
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
      answer,
    },
  });
  if (!answer) {
  } //404
  res.json({ ok: true, answer: newAnswer });
```