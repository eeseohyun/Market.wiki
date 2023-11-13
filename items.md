## items


**1. index.ts**

상품 업로드 및 데이터를 불러오는 api입니다.<br />


```
async function handler(
  req: NextApiRequest,
  res: NextApiResponse<ResponseType>
) {
  if(req.method === 'GET'){
    const items = await client.items.findMany({});
    res.json({ok: true, items});
  }
  if(req.method === 'POST'){
    const {
      body: {name, price, description},
      session: {user},
    } = req;
    const item = await client.items.create({
      data: {
        name,
        price: +price,
        description,
        image: '',
        user: {
          connect:{
            id: user?.id,
          },
        },
      },
    });
  res.json({ ok: true, item });
}

export default withApiSession(withHandler({ methods: ['GET','POST'], fn: handler }));
```

추가. 좋아요 수 반환
- `_count` 매개변수 사용

```
const items = await client.items.findMany({
      include: {
        _count: {
          select: {
            favorite: true,
          },
        },
      },
    });
```

**2. [id] / index.ts**

해당 데이터 및 유저 데이터를 불러오고 관련 데이터를 불러오는 api

```
const relatedItems = await client.items.findMany({
    where: {
      OR: terms,
      AND: {
        id: {
          not: item?.id,
        },
      },
    },
    orderBy: {
      createdAt: 'desc',
    },
    take: 6, //6개까지
  });
```

해당 게시물의 이름을 공백 별로 나눠 해당 단어가 포함되는 것으로 관련 게시물을 불러옴.

추가적으로 해당 게시물은 제외하며 최신순으로 정렬 및 6개까지 반환하도록 설정해주었다.

```
const terms = item?.name.split(' ').map((word) => ({
    name: {
      contains: word,
    },
  }));
```
좋아요 확인 여부 (`true` / `false` 반환)

- 해당 게시물 id
- 유저 id

```
const isLiked = Boolean(
    await client.favorite.findFirst({
      where: {
        itemId: item?.id,
        userId: user?.id,
      },
      select: {
        id: true,
      },
    })
  );
```


**3. [id] / favorite.ts**

게시물 좋아요 및 좋아요 취소 api

게시물의 존재 여부로 좋아요 삭제 및 추가 등록

- 존재한다면, 삭제 => ✅ id 또는 유니크한 속성으로만 삭제 가능
```
 if (exist) {
    await client.favorite.delete({
      where: {
        id: exist.id,
      },
    });
```

- 존재하지 않을 경우, 생성
```
else {
    await client.favorite.create({
      data: {
        user: {
          connect: {
            id: user?.id,
          },
        },
        item: {
          connect: {
            id: +id!,
          },
        },
      },
    });
  }
```