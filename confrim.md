## confirm

토큰을 확인하는 api로 Iron-Session을 이용하였습니다.<br />
암호화된 쿠키를 이용하는 Node.js stateless session 유틸리티 입니다. 
JWT와 비슷하지만, 전송되는 토큰 정보(payload)를 **암호화** 한다는 점에서 차이가 있습니다.<br />
즉, session에 들어가는 데이터를 암호화해 저장하는게 특징으로 암호화하기 때문에 민감한 데이터도 저장할 수 있는 장점이 있다.

iron-session을 이용하여 해당 api url를 감싸줍니다.

```
import { withIronSessionApiRoute } from "iron-session/next";

const cookieOptions = {
  password: process.env.COOKIE_PASSWORD!,
  cookieName: 'market_session',
  // cookieOptions: {
  //   secure: process.env.NODE_ENV === 'production',
  // },
};

export function withApiSession(fn: any) {
  return withIronSessionApiRoute(fn, cookieOptions);
}
```




요청 body에서 token을 받아와 해당 토큰을 가진 유저가 존재하는 지 확인합니다.
```
client.token.findUnique(); 이용
```
존재할 경우, 세션에 저장하고 응답이 전송되면 쿠키 헤더가 전송됩니다.
```
await req.session.save(); 이용
```
추가로, 토큰 db에 존재하는 토큰들을 모두 삭제해줍니다.
```
await client.token.deleteMany(); 이용
```

```
async function handler(
  req: NextApiRequest,
  res: NextApiResponse<ResponseType>
) {
  const { token } = req.body;
  const exist = await client.token.findUnique({
    where: {
      token: token,
    },
  });
  if (!exist) {
    return res.status(404).end();
  }
  req.session.user = {
    id: exist.userId,
  };
  await req.session.save();
  await client.token.deleteMany({
    where: {
       userId: exist.userId,
    },
  });
  res.json({ok:true});
}

export default withApiSession(withHandler('POST', handler));

```