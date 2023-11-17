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



**3. useCoords 훅**

: 유저의 현재 위치를 요청하는 훅으로<br />
: `navigator.geolocation`을 통해 접근하며 사용자의 브라우저에서 위치 정보 접근 권한을 요청 후, 허가할 경우 현재 위치를 알아냅니다.

Geolocation.getCurrentPosition()
장치의 현재 위치를 조사한 후 GeolocationPosition 객체로 반환합니다.<br />
ex) navigator.geolocation.getCurrentPosition(success, error, [options])

- success
: GeolocationPosition 객체를 유일한 매개변수로 받는 콜백 함수

- error: Optional
: GeolocationPositionError 객체를 유일한 매개변수로 받는 콜백 함수
<img width="458" alt="스크린샷 2023-11-18 오전 3 15 47" src="https://github.com/eeseohyun/Market/assets/87015084/5f676a45-742a-4ae3-bcb2-b3d74d71789a">



**사용방법**
```
const {latitude, longitude} = useCoords();
```



  ```
export default function useCoords() {
  const [coords, setCoords] = useState<useCoordsProps>({
    latitude: null,
    longitude: null,
  });
  const onSuccess = ({
    coords: { latitude, longitude },
  }: GeolocationPosition) => {
    setCoords({ latitude, longitude });
  };
  useEffect(() => {
    navigator.geolocation.getCurrentPosition(onSuccess);
  }, []);
  return coords;
}

  ```

**✅ 수정 또는 추가할 부분**
- 기본값 `± 0.01` 으로 지정 => 유저가 직접 범위를 수정할 수 있도록 지정해주기


**사용효과**

- 동네 근처의 게시물만 볼 수 있음

