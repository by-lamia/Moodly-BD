<p align="center"><img src="moodly-banner.jpg" alt="Moodly" width="100%"></p>

<p align="center">
  <a href="https://moodly-bd.netlify.app"><b>Try it live → moodly-bd.netlify.app</b></a>
</p>

---

## Overview

**Moodly** is a web app that picks music, movies and anime for how you feel right now. You choose a mood, and every page re-tunes itself around it: the songs, the films, the anime and even what's trending.

Everything plays **inside Moodly**, so you never get bounced out to another site. A light game layer (XP, streaks, gems and themes to unlock) gives people a reason to come back every day.

I designed and built it end to end, from the first sketches and UI/UX to the front-end, the APIs and the live deployment. It was **recognised by BRAC University**.

---

## Features

| Area | What it does |
|---|---|
| **Mood engine** | Pick from 6 moods (happy, calm, sad, energetic, restless, romantic). Every page re-tunes itself. A **Mood shuffle** button gives you a random song and movie. |
| **Music** | Search any artist, song, remix or mashup and play it in a custom player. Charts from Bangladesh, Pakistan, India, US and UK. |
| **Movies** | Mood-matched picks with trailers, plus a **Free movies** section of full, legal films from YouTube and the Internet Archive, filterable by language and genre. |
| **Anime** | Free official episodes on a handheld-console style player called **Moodly Pocket**. |
| **Trending** | What people in each mood are into this week, with rank movement. |
| **Watch parties** | Real-time rooms with chat and reactions. |
| **Game layer** | XP, levels, gems, daily quests, streaks and a shop. |
| **Themes** | 3 free themes and 5 unlockable premium themes, each with its own scenes, sounds and buttons. |
| **Safety** | Adult content is filtered out everywhere, and review or recap videos are never passed off as movies. |

---

## Screenshots

<p align="center">
  <img src="screenshots/starry-night.png" width="100%" alt="Moodly home page in the Starry Night theme">
  <br><sub><b>01 / Starry Night</b> · a calm, melancholic night theme</sub>
</p>

<table>
  <tr>
    <td width="50%" align="center">
      <img src="screenshots/cat-cafe.png" width="100%" alt="Moodly home page in the Cat Café theme">
      <br><sub><b>02 / Cat Café</b> · soft pastels and cat mood faces</sub>
    </td>
    <td width="50%" align="center">
      <img src="screenshots/neon-arcade.png" width="100%" alt="Moodly home page in the Neon Arcade theme">
      <br><sub><b>03 / Neon Arcade</b> · dark, sharp and game-like</sub>
    </td>
  </tr>
</table>

---

## My role

| Part | What I did |
|---|---|
| **Product** | Shaped the idea, planned the features and decided what goes into each release |
| **UI/UX design** | Designed every screen, the three themes, the mood faces and the game-like buttons |
| **Front-end** | Built the whole interface, animations and responsive layouts |
| **APIs & data** | Connected music, movie and anime sources and made them work together around one mood |
| **Launch** | Deployed and maintain the live site on Netlify |

---

## Design decisions

- **Nobody leaves the site.** Songs, trailers, free films and anime all play inside Moodly, so the mood is never broken by a redirect.
- **One mood changes everything.** Instead of separate apps for music and movies, a single mood choice drives every section.
- **Readable in every theme.** Light text is never placed on light backgrounds, even in the soft Cat Café theme.
- **A calm phone version.** On mobile the layout stays simple and text never sits on top of photos.
- **Safe by default.** Adult content is filtered out, and only legal, official sources are used for free films and anime.

---

## Built with

| Layer | Tools |
|---|---|
| **App** | Next.js · TypeScript |
| **Data** | PostgreSQL with Prisma |
| **Accounts** | Auth.js |
| **Real-time** | Cloudflare (watch party chat) |
| **Hosting** | Netlify |
| **Content sources** | YouTube · TMDB · JustWatch · Apple Music · Jikan · Internet Archive |

---

## What I learned

- Turning a fuzzy idea ("what should I watch when I feel like this?") into a clear feature plan
- Designing a theme system where colours, scenes, sounds and buttons all switch together
- Combining many third-party APIs into one smooth experience
- Building real-time features like watch party chat
- Thinking about safety and readability from the start, not as an afterthought

---

## Limitations

- Music, movie and anime availability depends on the third-party sources and can vary by region.
- Free movies are limited to films that are legally available on YouTube and the Internet Archive.

---

## Source code

The source code and design files are **private** so the design stays original.
If you're a recruiter or collaborator and would like a walkthrough, reach me at **by.lamiarouf@gmail.com**.

---

<p align="center">Designed and built by <b>Lamia Rouf</b> · <a href="https://lamia-rouf.netlify.app/">Portfolio</a></p>
