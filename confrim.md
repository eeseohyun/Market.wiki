## confirm

토큰을 확인하는 api로 Iron-Session을 이용하였습니다.<br />
암호화된 쿠키를 이용하는 Node.js stateless session 유틸리티 입니다. 
JWT와 비슷하지만, 전송되는 토큰 정보(payload)를 **암호화** 한다는 점에서 차이가 있습니다.
즉, session에 들어가는 데이터를 암호화해 저장하는게 특징으로 암호화하기 때문에 민감한 데이터도 저장할 수 있는 장점이 있다.

iron-session을 이용하여 해당 api url를 감싸준 뒤,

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

세션을 저장하고 응답이 전송되면 쿠키 헤더가 전송되도록 설정합니다.
```
await req.session.save();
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
  res.status(200).end();
}

export default withApiSession(withHandler('POST', handler));

```