## auth

Enter Page에 필요한 api가 존재하며 해당 로그인 과정은 다음과 같다.

1. `phoneNumber` 또는 `email` 입력 시, 서버에서 User 데이터를 확인한다.

```
client.user.findUnique() 사용
```

2. 만일 존재한다면 로그인을 진행하고 아닐 경우, 유저를 새로 추가해준다.

```
client.user.create() 사용
```

![auth user 데이터 확인](https://github.com/eeseohyun/Market/assets/87015084/14eb45c0-03ca-47e2-a683-b1a637c68380)

```
async function handler(req: NextApiRequest, res: NextApiResponse) {
  const { phone, email } = req.body;
  let user;
  if (email) {
    user = await client.user.findUnique({
      where: {
        email: email,
      },
    });
    if (!user) {
      console.log('유저를 찾지 못함. 추가해줌');
      user = await client.user.create({
        data: {
          name: '유저',
          email,
        },
      });
    }
    console.log(user);
  }
  if (phone) {
    user = await client.user.findUnique({
      where: {
        phone: +phone,
      },
    });
    if (!phone) {
      user = await client.user.create({
        data: {
          name: '유저',
          phone: +phone,
        },
      });
    }
  }
  console.log(req.body);
  return res.status(200).end();
}
```
⬇️
Refactoring 이후,

```
client.user.upsert() 이용 //create, update, where 기능
```


```
async function handler(req: NextApiRequest, res: NextApiResponse) {
  const { phone, email } = req.body;
  const user = phone ? { phone: +phone } : { email };

  const userInfo = await client.user.upsert({
    where: {
      ...user,
    },
    create: {
      name: '유저',
      ...user,
    },
    update: {},
  }); //create, update, where
  return res.status(200).end();
}
```
![스크린샷 2023-11-09 오전 2 04 40](https://github.com/eeseohyun/Market/assets/87015084/7a6ee846-ae18-485a-994c-22f6500fc789)

3. User에게 Random number 6자리를 부여한다.

이때, Token 모델의 userId는 User 모델의 id를 참조한다.

```
create > data > connectOrCreate 이용 //연결과 동시에 생성도 가능하다.
```

```
const user = phone ? { phone: +phone } : email ? { email } : null;
const randomNum = String(Math.random()).substring(2, 8);
const token = await client.token.create({
    data: {
      token: randomNum,
      user: {
        connectOrCreate: {
          where: {
            ...user,
          },
          create: {
            name: '유저',
            ...user,
          },
        },
      },
    },
  });
  return res.json({
    ok: true,
  });
```
4. 해당 토큰을 sms / email 을 통해 전달한다.

> Twilio / SendGrid 서비스 이용

5. 해당 토큰을 입력하여 서버에서 토큰을 확인 후, 존재하면 로그인을 진행한다.