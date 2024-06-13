# Google OAuth

## 1. Google OAuth 준비
### Google Cloud
```
Client ID
Client Secret
승인된 JavaScript 원본: https://effi.netlify.app
승인된 리디렉션 URI: https://effi.netlify.app/auth
```

<br>

### 환경 변수 (.env)
```env
VITE_REDIRECT_URL=https://effi.netlify.app
VITE_SERVER_URL=http://api.effi.club
VITE_GOOGLE_AUTH_CLIENT_ID=...
```
<br>

### 배포 사이트
- https://effi.netlify.app
<br>

## 2. Google OAuth 인증
<img src="https://github.com/part4-project/effi_frontend/assets/55544307/b4890466-4b73-4aa5-a0ed-e88f99513fdc" alt="OAuth 로그인" width="800" height="480" />
<br>

출처 : https://velog.io/@nuri00/Google-OAuth-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EA%B5%AC%ED%98%84
1) Google Cloud에서 client_id를 가져와 해당 경로로 로그인을 한다
```javascript
window.location.href =
      'https://accounts.google.com/o/oauth2/auth?' +
      `&client_id=${import.meta.env.VITE_GOOGLE_AUTH_CLIENT_ID}` +
      `&redirect_uri=${import.meta.env.VITE_REDIRECT_URL}` +
      '&response_type=code' +
      '&scope=email profile';
```
2) 로그인에 성공하면 승인된 리디렉션 URI`https://effi.netlify.app/auth` 뒤에 code를 가져와서 get 요청으로 서버에게 보낸다
```
https://effi.netlify.app/auth?code=4%2F0ATx3LY5UDpiCD7E_KyVn7dh5toJfEHANN...
```
3) 서버에서 클라이언트에게 받은 code와 client_id, client_secret을 이용해 Google에 유저 정보를 요청한다
4) 성공하면 로비 페이지로 이동을 하고 Cookie에 accessToken을 저장한다, 실패하면 로그인 페이지로 이동한다
```javascript
const response = await axios.get(`${import.meta.env.VITE_SERVER_URL}/user/login?code=${code}`);
  //성공시
  if (response.status === 200) {
    const accessToken = response.headers?.authorization.split(' ')[1];
    setCookie('accessToken', accessToken);
    navigate('/');
  //실패시
  } else {
    navigate('/login');
  }
};
```
<br>

## 3. Cookie
getCookie(), setCookie(), deleteCookie() 함수를 사용하여 accessToken을 관리한다
```
getCookie() : accessToken 가져올 시 사용
setCookie() : accessToken 저장 시 사용
deleteCookie() : accessToken 삭제 시 사용
```
<br>

## 4. api
- axios interceptor를 활용하여 header에 accessToken 추가한다
```javascript
instance.interceptors.request.use(
  (config) => {
    const token = getCookie('accessToken');
    //헤더에 accessToken 추가
    config.headers['Authorization'] = `Bearer ${token}`;

    return config;
  },
  (error) => {
    return Promise.reject(error);
  },
);
```
- axios interceptor를 활용하여 response status가 401이면 있을 때 로그인 페이지로 이동한다<br>
`(401 Unauthorized : 만료되었거나 올바르지 않은 토큰 형식)`
```javascript
    if (error.response.status === 401) {
      window.location.href = '/login';
    }
```
<br>

## 5. user 데이터
- react-query를 이용하여 user 데이터를 가져온다
```javascript
FetchUserData: async () => {
  try {
    const { data } = await axios.get(`user/info/me`);
    return data;
  } catch (error) {
    return error;
  }
},
```
```javascript
const useUserQuery = () => {
  const query = useQuery({
    queryKey: [`userInfo`],
    queryFn: async () => await userRequest.FetchUserData(),
  });
  return query;
};
```
- nav-bar에 profile component를 통해 user 정보를 캐싱한다
```javascript
const { data: userData, isLoading, isError, isSuccess } = useUserQuery();
const { mutateAsync } = useUserNicknameUpdateMutation();

useEffect(() => {
  if (isSuccess && userData?.nickname.length === 0) {
    mutateAsync(createRandomNickName());
  }
}, [isSuccess, userData, mutateAsync]);

if (isLoading) return 'Loading...';

if (isError) return 'Error...';
```
