## server

**1. withHandler**

: 고차원 함수로 함수를 반환한다.<br />



**사용방법**
```
withHandler({methods:['POST'...], fn: 함수명, isLogin:true/false});
```

**설명**

총 3개의 인자
- methods : 데이터 api의 method들를 받음 (`GET`, `POST`, `DELETE` 등)
- fn : request와 response를 받는 함수
- isLogin : 로그인 여부 파악 (default: `true`)

```
export default function withHandler({methods, fn, isLogin=true}) {
  return async function (req: NextApiRequest, res: NextApiResponse) {
    if (req.method && !method.includes(req.method as any)) {
      return res.status(405).end();
    }
    if (isLogin && !req.session.user) {
      return res.status(401).json({ ok: false, error: '로그인을 진행해주세요.' });
    }
    try {
      await fn(req, res);
    } catch (error) {
      console.log(error);
      return res.status(500).json({ error });
    }
  };
}
```






**사용효과**

NextJS에서 실행될 함수를 맞춤 설정
<br />

**2. withSession**

iron-session wrapper 부분으로 함수를 받는다.

**사용방법**

원하는 함수에 감싸주면 된다.
```
withApiSession(withHandler('POST', handler))
```

**설명**

함수를 리턴하며, iron-session의 options들을 담는다.
```
export function withApiSession(fn: any) {
  return withIronSessionApiRoute(fn, cookieOptions);
}
```


**사용효과**

모든 API 경로 파일이나 페이지에 비밀번호와 쿠키 이름을 전달하지 않을 수 있다.