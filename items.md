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

**2. [id].ts**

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