# 🔐 Google Authentication with JWT (Node.js + Passport)

<p>यह प्रोजेक्ट Google OAuth 2.0 Authentication और JWT Token Generation को Node.js और Express की मदद से implement करता है।</p>
इसमें यूज़र Google से login करता है और login के बाद server JWT token generate करके client को देता है।

---
# 📌 Features

✅ Google Login Authentication <br>
✅ JWT Token Generation <br>
✅ Passport.js Authentication Middleware <br>
✅ Environment Variables Security <br>
✅ Clean and Simple Backend Structure

---
# 🧰 Tech Stack

<li> Node.js</li>
<li>Express.js </li>
<li> Passport.js</li>
<li>Google OAuth 2.0 </li>
<li>JSON Web Token (JWT) </li>
<li> Dotenv</li>

---
# 📋 Prerequisites
Project run करने से पहले आपके सिस्टम में ये चीजें होनी चाहिए :
<li>Node.js installed</li>
<li>Google Account (OAuth credentials बनाने के लिए)</li>
<li>JavaScript और Node.js की basic knowledge</li>

---
# ⚙️ Step 1 : Google OAuth Credentials Setup
<h2>🔹 1. Google <a href='https://console.cloud.google.com/'>Cloud Console</a> खोलें : </h2>
```
👉 https://console.cloud.google.com/
```
अपने Google account से login करें।

<img src='https://ik.imagekit.io/qvwd13gwe/Screenshot%202026-02-12%20084846.png'>

---

<h2>🔹 2. New Project बनाएं</h2>

<li>Project dropdown पर क्लिक करें</li>
<li>New Project select करें</li>
<li>Project name दें</li>
<li>Create पर क्लिक करें</li>

---

<h2>🔹 3. OAuth Consent Screen Setup</h2>
<li>APIs & Services → OAuth Consent Screen</li>
<li>User Type → External</li>
<li>Create पर क्लिक करें</li>
<b>Required details भरें :</b>
<li>App Name</li>
<li>User Support Email</li>
<li>Developer Contact Email</li>
Save and Continue करें।

---

<h2>🔹 4. OAuth Client ID बनाएँ</h2>
<li>APIs & Services → Credentials</li>
<li>Create Credentials → OAuth Client ID</li>
<li>Application Type → Web Application</li>
Authorized Redirect URI में डालें :

```
http://localhost:3000/auth/google/callback
```
Create पर क्लिक करें।

👉 Client ID और Client Secret को copy करके रख लें।
<li></li>

---
# 🚀 Step 2 : Project Setup

🔹 Node Project Initialize करें
```
npm init -y
```
🔹 Required Packages Install करें
```
npm install express passport passport-google-oauth20 jsonwebtoken dotenv
```
---
# 🔐 Step 3 : Environment Variables Setup
Root folder में .env file बनाएं :
```
GOOGLE_CLIENT_ID=your-client-id
GOOGLE_CLIENT_SECRET=your-client-secret
JWT_SECRET=your-secret-key
```
👉 Important : .env file को GitHub पर upload मत करें।

---

# 📂 Step 4 : Express Server Setup
app.js file बनाएं।

<h2>🧾 app.js Code Explanation</h2>
🔹 Required Modules Import करना

```js
require('dotenv').config();
const express = require('express');
const passport = require('passport');
const jwt = require('jsonwebtoken');
const { Strategy: GoogleStrategy } = require('passport-google-oauth20');
```
👉 यह सभी जरूरी libraries import करता है।


<h2>🔹 Express App Initialize करना</h2>

```js
const app = express();
app.use(passport.initialize());
```
👉 Passport authentication middleware start करता है।


<h2>🔹 Google OAuth Strategy Setup</h2>

```js
passport.use(new GoogleStrategy({
  clientID: process.env.GOOGLE_CLIENT_ID,
  clientSecret: process.env.GOOGLE_CLIENT_SECRET,
  callbackURL: '/auth/google/callback',
},
(accessToken, refreshToken, profile, done) => {
  return done(null, profile);
}));
```
👉 यह Google login process को handle करता है।<br>
👉 Login के बाद Google user profile return करता है।


<h2>🔹 Google Login Route</h2>

```js
app.get('/auth/google',
  passport.authenticate('google', { scope: ['profile', 'email'] })
);
```
👉 यह route Google login page पर redirect करता है।

<h2>🔹 Google Callback Route</h2>

```js
app.get('/auth/google/callback',
  passport.authenticate('google', { session: false }),
  (req, res) => {
    const token = jwt.sign(
      { id: req.user.id, displayName: req.user.displayName },
      process.env.JWT_SECRET,
      { expiresIn: '1h' }
    );

    res.json({ token });
  }
);
```
👉 Login success होने पर JWT token generate करता है।<br>
👉 Token client को JSON format में भेजता है।

<h2>🔹 Server Start करना</h2>

```js
app.listen(3000, () => {
  console.log('Server running on port 3000');
});
```
👉 Server localhost:3000 पर run करेगा।

<h2>aap.js Full Code in One Shot</h2>

```js
require('dotenv').config();
const express = require('express');
const passport = require('passport');
const jwt = require('jsonwebtoken');
const { Strategy: GoogleStrategy } = require('passport-google-oauth20');

const app = express();

app.use(passport.initialize());

// Configure Passport to use Google OAuth 2.0 strategy
passport.use(new GoogleStrategy({
  clientID: process.env.GOOGLE_CLIENT_ID,
  clientSecret: process.env.GOOGLE_CLIENT_SECRET,
  callbackURL: '/auth/google/callback',
}, (accessToken, refreshToken, profile, done) => {
  // Here, you would typically find or create a user in your database
  // For this example, we'll just return the profile
  return done(null, profile);
}));

// Route to initiate Google OAuth flow
app.get('/auth/google',
  passport.authenticate('google', { scope: ['profile', 'email'] })
);

// Callback route that Google will redirect to after authentication
app.get('/auth/google/callback',
  passport.authenticate('google', { session: false }),
  (req, res) => {
    // Generate a JWT for the authenticated user
    const token = jwt.sign({ id: req.user.id, displayName: req.user.displayName }, process.env.JWT_SECRET, { expiresIn: '1h' });
    // Send the token to the client
    res.json({ token });
  }
);
app.listen(3000,()=>{
    console.log('server running on port 3000')
})
```

<h2>▶️ Project Run कैसे करें</h2>

```
node app.js
```
```
npx nodemon app.js 
```

<h2>🧪 Testing</h2>
Browser में open करें :

```
http://localhost:3000/auth/google
```
👉 Google login होगा<br>
👉 Login success होने पर JWT token मिलेगा

<h2>📁 Project Structure</h2>

```
google-auth-jwt
│
├── app.js
├── .env
├── package.json
└── node_modules
```
# 👨‍💻 Author :  <a href='https://www.linkedin.com/in/manojkumarmeenasir/'>Manoj Kumar Meena</a>