## items

상품을 업로드하는 api입니다.<br />


```
async function handler(
  req: NextApiRequest,
  res: NextApiResponse<ResponseType>
) {
  const {
    body: { name, price, description },
    session: { user },
  } = req;
  const item = await client.items.create({
    data: {
      name,
      price: +price,
      description,
      image: '',
      user: {
        connect: {
          id: user?.id,
        },
      },
    },
  });
  res.json({ ok: true, item });
}

export default withApiSession(withHandler({ method: 'POST', fn: handler }));
```

