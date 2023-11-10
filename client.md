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


**2. useUser 훅**

: 유저 데이터 (`profile`)를 불러오는 훅으로 <br />
: 데이터 가져오기를 위한 React Hooks인 SWR 이용

> SWR은 먼저 캐시로부터 데이터를 반환한 후, fetch 요청을 하고, 최종적으로 최신화된 데이터를 가져오는 전략입니다. SWR을 사용하면 컴포넌트는 지속적이며 자동으로 데이터 업데이트 스트림을 받게 됩니다. 그리고 UI는 항상 빠르고 반응적입니다. 참고로 Next.js를 만든 동일한 팀이 만들었습니다.

**사용방법**
```
const user = useUser();
```

**기존코드**

  ```
  export default function useUser() {
    const [user, setUser] = useState();
    const router = useRouter();
    useEffect(() => {
      fetch('/api/users/user')
        .then((res) => res.json())
        .then((data) => {
          if (!data.ok) {
            return router.replace('/enter');
          } else {
            setUser(data.profile);
          }
        });
    }, [router]);
    return user;
  }
  ```

**리팩토링 후**
```
const fetcher = (url: string) => {
  fetch(url).then((res) => res.json());
};
export default function useUser() {
  const { data, error, isLoading } = useSWR('/api/users/user', fetcher);
  return data;
}
```


**사용효과**

- 코드량 감소 및 로직 단순화
- 내장된 캐시 및 요청 중복 제거
- 페이지 및 스크롤 위치 복구


