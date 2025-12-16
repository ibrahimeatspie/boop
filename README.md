# boop 👋

boop is a lightweight iOS app inspired by Instagram Notes. It lets friends post short, ephemeral updates that automatically expire, encouraging low-pressure, frequent check-ins instead of permanent posts.

The goal is to make sharing quick thoughts feel effortless and fun — no feeds, no likes, no pressure.

---

## ✨ Features

- 📝 Short text-based notes
- ⏱️ Automatic expiration (ephemeral by default)
- 👥 Friend-based sharing (private, invite-only)
- 📱 Native iOS experience with SwiftUI
- 🔐 Passwordless authentication via SMS OTP

---

## 🛠️ Tech Stack

- **iOS**: SwiftUI  
- **Backend**: Supabase (Auth + Database)  
- **Authentication**: SMS One-Time Password (OTP)  
- **Messaging Provider**: Twilio  
- **Architecture**: Simple client-driven app, no heavy backend logic

---

## 🔐 Authentication Flow

boop uses phone-number-based authentication with SMS OTP:
1. User enters their phone number
2. A one-time code is sent via SMS
3. User verifies the code to sign in

No passwords, no accounts to remember.

---

## 🚧 Status

This project is currently:
- Early-stage
- Under active development
- Built as a personal side project

APIs, data models, and UI are subject to change.

---

## 🧪 Local Development

1. Clone the repo
2. Open `boop.xcodeproj` in Xcode
3. Add your Supabase project URL and anon key
4. Run on a simulator or physical iPhone (Developer Mode enabled)

> Note: SMS OTP requires a configured messaging provider.

---

## 📄 License

MIT License

---

## 🙋‍♂️ Author

Built by Ibrahim Shah as a side project.

