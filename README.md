# News App 📰

A news app built on [NewsAPI](https://newsapi.org). Read the latest headlines, search for news, and save articles to read later.

## ✨ Features

- Top headlines with pagination
- Search news
- Open the full article inside the app (WebView)
- Save articles to Favorites (Room) and swipe to delete
- Handles no-internet and error states

## 📚 What I Practiced

- **MVVM** with Repository and `ViewModelProvider.Factory`
- Networking with **Retrofit**, Gson and a logging interceptor
- Local storage with **Room**
- Coroutines
- A `Resource` sealed class for Success / Error / Loading
- Navigation Component with Safe Args
- Glide for images

## 🛠️ Tech Stack

| | |
|---|---|
| Language | Kotlin |
| UI | XML Views + ViewBinding |
| Architecture | MVVM |
| Network | Retrofit, OkHttp, Gson |
| Database | Room |
| Async | Coroutines |
| Min SDK | 28 |

## 🔑 API Key

This app uses the **NewsAPI** API. Get your own free key from [newsapi.org](https://newsapi.org) and put it in `util/Constant.kt` before running the app.

## ▶️ Getting Started

1. Clone the repo:
   ```bash
   git clone https://github.com/mahmoudragap77/NewsApp.git
   ```
2. Open it in **Android Studio**.
3. Wait for Gradle sync, then run it on an emulator or a device.
