# Real SMS OTP setup with Firebase Phone Auth

Firebase Phone Auth se real OTP SMS bheja ja sakta hai. Static GitHub Pages par Firebase credentials safe handling ke liye public Firebase web config use hota hai; SMS delivery aur quotas Firebase Console se manage hoti hain.

## 1. Firebase project

1. https://console.firebase.google.com par project create karein.
2. **Authentication > Sign-in method** open karein.
3. **Phone** provider enable karein.
4. **Authentication > Settings > Authorized domains** mein ye domain add karein:
   - `kraj800.github.io`

## 2. Web app

1. Project settings open karein.
2. **Your apps** section mein Web app add karein.
3. Ye public values copy karein:
   - `apiKey`
   - `authDomain`
   - `projectId`
   - `appId`
   - `messagingSenderId`

## 3. Billing and SMS

Phone Auth ke liye Firebase project billing/quota review karein. SMS provider charges aur regional support account/region ke hisaab se lag sakte hain. Firebase console ke quota and usage alerts enable karein.

## 4. reCAPTCHA

Firebase Phone Auth web flow use karti hai:

- Production domain par visible/invisible reCAPTCHA
- Test devices ke liye Firebase test phone numbers
- GitHub Pages authorization domain

## 5. Next integration

Config milne ke baad website par:

- `firebase-app.js` and `firebase-auth.js` load honge
- `RecaptchaVerifier` initialize hoga
- Mobile number `+91XXXXXXXXXX` format mein hoga
- `signInWithPhoneNumber` se real OTP SMS bheja jayega
- `ConfirmationResult.confirm(otp)` se OTP verify hoga
- Sirf verified session ke baad game home open hoga

**Never use** a private service-account JSON or Firebase admin key in `index.html`. Public web config leak nahi hoti, lekin SMS abuse protection ke liye Firebase App Check aur restricted billing/quota strongly recommended hain.
