## user

유저 정보를 가져오는 api로 confirm과 마찬가지로 iron-session을 이용<br />
token.userId가 저장된 user session의 id에서 데이터를 찾아 불러와준다. 

```
async function handler(
  req: NextApiRequest,
  res: NextApiResponse<ResponseType>
) {
  const profile = await client.user.findUnique({
    where: { id: req.session.user?.id },
  });
  res.json({ ok: true, profile });
}

export default withApiSession(withHandler('GET', handler));

```