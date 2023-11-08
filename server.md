## server

**1. withHandler**

: 고차원 함수로 함수를 반환한다.<br />
: 


**사용방법**
```
withHandler('POST', 함수명)
```

**설명**

총 2개의 인자
- method : 데이터 api의 method를 받음 (`GET`, `POST`, `DELETE` 등)
- fn : request와 response를 받는 함수

```
export default function withHandler(
  method: 'GET' | 'POST' | 'DELETE',
  fn: (req: NextApiRequest, res: NextApiResponse) => void
) {
  return async function (req: NextApiRequest, res: NextApiResponse) {
    if (req.method !== method) {
      return res.status(405).end();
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