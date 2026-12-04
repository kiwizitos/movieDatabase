<div align="center">

# Movie Database

**A pocket TV series catalog: over 65,000 titles, with seasons and episodes.**

[🇧🇷 Português](README.md) · 🇺🇸 English

[Portfolio](https://kiwizitos.vercel.app)

![Type](https://img.shields.io/badge/project-study-9B9B9B?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Android-3DDC84?style=flat-square)
![Status](https://img.shields.io/badge/status-finished%20(2022)-6FCF97?style=flat-square)

<img src="images/Home.png" width="220" alt="Home screen with the list of shows">
<img src="images/Showpage.png" width="220" alt="Show page with seasons">
<img src="images/Episodepage.png" width="220" alt="Episode page">

</div>

> [!NOTE]
> **Study project.** Built in 2022 during an internship program to practice Android app architecture. It's not a product in use and is no longer updated.

## What it is

An Android app for exploring TV series. It lists more than 65,000 shows, and you can open any of them to see its seasons, its episode list and each episode's details. The data comes from [TVMaze](https://www.tvmaze.com/api), a free public TV database.

It was built during an internship program in 2022 to practice structuring a professional Android app.

## What you can do

- **Browse** the list of shows on the home screen.
- **Search** for a show by name.
- **Open a show** to see its seasons and episodes.
- **Open an episode** to read its summary.

## Status

Finished. It's a 2022 study project and no longer receives updates.

## How it's built

It's a native **Kotlin** app with XML layouts (the standard before Jetpack Compose). The code is split by feature (`home`, `detail`, `episodeDetail`), and each feature separates data, rules and screens.

| Part | Technology |
| --- | --- |
| Language | Kotlin |
| Code structure | Clean Architecture + MVVM |
| UI | XML with View Binding, Jetpack Navigation (Safe Args) |
| API access | Retrofit + Moshi, Coroutines and Flow |
| Images | Coil |

### TVMaze endpoints used

| Endpoint | Purpose |
| --- | --- |
| `/shows?page=:num` | Home list (249 shows per page) |
| `/search/shows?q=:query` | Search |
| `/shows/:id` | Show data |
| `/shows/:id/seasons` | Seasons |
| `/seasons/:id/episodes` | Episodes of a season |

## Run it locally

Open the project in Android Studio and run it on an emulator or device with Android 6.0 or later. No API key needed.

## License

Code under the [MIT License](LICENSE): it can be studied, copied and reused as long as the copyright notice is kept.

---

<sub>Made by **Matheus Pinheiro** ([@kiwizitos](https://github.com/kiwizitos)) · [Portfolio](https://kiwizitos.vercel.app) · [LinkedIn](https://linkedin.com/in/kiwizitos)</sub>
