## items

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

