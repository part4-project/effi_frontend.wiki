# Google OAuth

## 환경 변수 (.env)
```env
VITE_REDIRECT_URL=https://effi.netlify.app
VITE_SERVER_URL=http://api.effi.club
VITE_GOOGLE_AUTH_CLIENT_ID=...
```
<br>

## 인증 방법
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
2) 로그인을 하면 redirect 경로 뒤에 code를 가져와서 get 요청으로 서버에게 보낸다
3) 서버에서 클라이언트에게 받은 code와 client_id, client_secret을 이용해 유저 정보를 요청한다
4) 성공하면 로비로 페이지 이동을 하고 Cookie에 accessToken을 저장한다
<br>

## Cookie
utils 폴더의 cookie.ts 파일에 getCookie(), setCookie(), deleteCookie() 함수를 사용하여 accessToken을 관리한다
- getCookie() : accessToken 가져올 시 사용
- setCookie() : accessToken 저장 시 사용
- deleteCookie() : accessToken 삭제 시 사용
<br>
