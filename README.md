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
