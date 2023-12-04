## files

이미지 파일 업로드 api

### Cloudflare 사용<br />
<img src='https://allcode.com/wp-content/uploads/2022/08/cloudflare-logo.webp' width=400 height=200/>

**Cloudflare Images**<br />
: 대규모로 이미지를 저장, 크기 조정, 최적화하는 하나의 API<br />
: 이미지 인프라를 구축하고 유지하는 효율적인 솔루션을 제공 <br />
: 하나의 통합 제품을 이용해 이미지를 대규모로 저장, 크기 조정, 최적화

> **1. 이미지 저장**
: 아무리 많은 이미지라도 저장 가능<br />
> **2. 이미지 크기 조정 및 최적화**
: 보관 및 크기 조정의 추가 비용 없이 모든 이미지를 조정 가능<br />
> **3. 전달**
: 전세계 Cloudflare 데이터 센터에서 이미지 전달

- Cloudflare Images의 **Direct Creator Upload** 기능 사용 <br />
  - 유저의 브라우저가 cloudflare에 다이렉트로 업로드할 수 있습니다.
  - 사용자가 일회성 업로드 URL로 사진을 업로드할 수 있으며 API 키 또는 토큰을 클라이언트에 노출하지 않고 업로드를 수락할 수 있습니다. 
  - 또한 중간 스토리지 버킷 및 이와 관련된 스토리지/송신 비용이 필요하지 않습니다.

```
curl --request POST \
--url https://api.cloudflare.com/client/v4/accounts//images/v2/direct_upload \
--header 'Authorization: Bearer :token' \
--form 'requireSignedURLs=true' \
--form 'metadata={"key":"value"}'
```
[공식문서](https://developers.cloudflare.com/images/cloudflare-images/upload-images/direct-creator-upload/)

```
async function handler(
  req: NextApiRequest,
  res: NextApiResponse<ResponseType>
) {
  const response = await (
    await fetch(
      `https://api.cloudflare.com/client/v4/accounts/${process.env.CF_ID}/images/v1/direct_upload`,
      {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          Authorization: `Bearer ${process.env.CF_TOKEN}`,
        },
      }
    )
  ).json();
  console.log(response);
  res.json({ ok: true, ...response.result });
}
```

### Front 부분
- **프로필 사진 업로드 후, 미리보기 기능**<br />
`URL.createObjectURL(object)` 메서드를 이용<br /> 
주어진 객체를 가리키는 URL을 DOMString으로 반환함 <br />
각각의 URL을 더는 쓰지 않을 땐 `URL.revokeObjectURL()`을 사용해 하나씩 해제
```
useEffect(() => {
    if (avatar && avatar.length > 0) {
      const file = avatar[0];
      setAvatarPreview(URL.createObjectURL(file));
    }
  }, [avatar]);
```

- **사진 업로드**
`FormData`<br/>
- Ajax로 form 전송을 가능하게 해주는 FormData 객체를 생성합니다.
- Ajax는 submit시 기본 폼 동작이 `e.preventDefault()`이기 때문에, 페이지 전환 없이 폼 데이터를 전송할 수 있습니다.
> ex) const FormData=new FormData()로 FormData객체 생성

- `FormData.append()`를 통해 key, value형태로 값을 추가
- FormData 객체 안에 이미 키가 존재하면 그 키에 새로운 값을 추가하고, 키가 없으면 추가합니다.
> ex) formData.append('username','pizza');

✅ 보통 form 태그나 input 태그없이 Form을 이용해 데이터를 전송하려고 할 때 FormData를 사용<br />
[공식문서](https://developer.mozilla.org/ko/docs/Web/API/FormData)
```
const form = new FormData();
      form.append('file', avatar[0], user?.id + '');
      await fetch(uploadURL, {
        method: 'POST',
        body: form,
      });
```

업로드가 완료되면 다음과 같음
<img width="759" alt="스크린샷 2023-12-01 오후 8 47 01" src="https://github.com/eeseohyun/Market/assets/87015084/9dee2bb6-7501-4e7e-b49e-9f39c0be6496">
<img width="759" alt="스크린샷 2023-12-01 오후 8 47 40" src="https://github.com/eeseohyun/Market/assets/87015084/0dedb175-cf55-47ec-b4cf-bc109c875381">
<img width="652" alt="스크린샷 2023-12-01 오후 8 48 40" src="https://github.com/eeseohyun/Market/assets/87015084/8d543fab-23e4-436e-a70e-d20e7768c4c2">



- **사진 불러오기**
<img width="656" alt="스크린샷 2023-12-04 오후 4 50 20" src="https://github.com/eeseohyun/Market/assets/87015084/78550786-fec9-4d23-a40f-14f9a4afed20">

- image_id : user.avatar로 id를 불러오기
- variant_name : 기본 public

Cloudflare 이미지는 다양한 사용을 고려하여 이미지 크기를 조정하는 방법을 지정하는 variants을 지원합니다. (최대 `20`개까지 가능)<br />
각 variants에는 크기가 조정된 이미지의 너비와 높이를 포함한 속성이 있습니다.

<img width="662" alt="스크린샷 2023-12-04 오후 4 52 37" src="https://github.com/eeseohyun/Market/assets/87015084/0acfd525-4074-4c85-8947-fe3f506fcf6c">

- `Scale down` : 이미지는 주어진 너비 또는 높이에 완전히 맞도록 크기가 축소되지만 확대되지는 않습니다.
- `Contain` : 이미지는 가로 세로 비율을 유지하면서 주어진 너비 또는 높이 내에서 가능한 한 크게 크기 조정(축소 또는 확대)됩니다.
- `Cover` : 너비와 높이로 지정된 전체 영역을 정확히 채우도록 이미지 크기가 조정되고 필요한 경우 잘립니다.
- `Crop` : 너비와 높이로 지정된 영역에 맞게 이미지가 축소되고 잘립니다.