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

**2. [id].ts**

해당 라이브의 상세 내용을 받아오는 api로 
req.query.id를 이용하여 해당 id의 데이터를 받아온다.

```
const {
    query: { id },
  } = req;
  const stream = await client.stream.findUnique({
    where: {
      id: +id!,
    },
  });
```
