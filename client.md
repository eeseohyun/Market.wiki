## client

**1. useMutation 훅**

: data POST를 위한 함수 제작 <br />
: react-Query의 useMutation과 유사

**사용방법**
```
const [auth, { loading, data, error }] = useMutation(url입력);
```
총 2개의 return 값
- function : `data`를 받음
  ```
  const onValid = (data) => {
     auth(data);
  }
  ```

  ```
   function mutation(data: any) {
    setLoading(true);
    fetch(url, {
      method: 'POST',
      body: JSON.stringify(data),
      headers: {
        'Content-Type': 'application/json',
      },
    })
      .then((res) => res.json())
      .then((json) => setData(json))
      .catch((error) => setError(error))
      .finally(() => setLoading(false));
  }
  ```
- object : `loading`, `data`, `error` state


**사용효과**

코드량 감소, 클라이언트 및 서버 분리 가능
```
const onValid = (validForm: EnterProps) => {
    auth(validForm);
    fetch('/api/users/auth', {
      method: 'POST',
      body: JSON.stringify(data),
      headers: {
        'Content-Type': 'application/json',
      },
    });
  };
```

⬇️

```
const onValid = (validForm: EnterProps) => {
    auth(validForm);
  };
```