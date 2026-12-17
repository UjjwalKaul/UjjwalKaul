<div align="center">

# Hi 👋, I'm Ujjwal Kaul

<p>
  <b>Full-Stack & Android Developer</b> · Building clean, tactile software &amp; web experiences
</p>

<p>
  <a href="https://www.linkedin.com/in/ujjawal-kaul">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/UjjwalKaul">
    <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <img src="https://img.shields.io/github/followers/UjjwalKaul?label=Followers&style=flat-square&logo=github&color=0077b5" alt="Followers" />
  <img src="https://komarev.com/ghpvc/?username=ujjwalkaul&label=Profile%20Views&color=0e75b6&style=flat-square" alt="Profile Views" />
</p>

</div>

---

### 🚀 Featured Projects

<table>
  <tr>
    <td colspan="2" valign="top">
      <h3 align="center"><a href="https://dub.fly.dev">🎬 DubParty</a></h3>
      <p align="center">
        <a href="https://dub.fly.dev">
          <img src="https://img.shields.io/badge/Live_Relay-dub.fly.dev-7B3FE4?style=flat-square&logo=flydotio&logoColor=white" alt="DubParty Live Relay" />
        </a>
        <img src="https://img.shields.io/badge/Platform-Android_%26_Android_TV-A3E635?style=flat-square&logo=android&logoColor=0D091A" alt="Android and Android TV" />
        <img src="https://img.shields.io/badge/Google_Play-Closed_Testing_(Alpha)-34A853?style=flat-square&logo=googleplay&logoColor=white" alt="Google Play Closed Testing" />
      </p>
      <p align="center"><b>Party Movie-Dubbing Game for Android &amp; Android TV with Zero-Install Web Controllers</b></p>
      <ul>
        <li><b>Cross-Device Party Multiplayer:</b> Hosts 2–8 players + overflow Audience on Android phones, tablets, and 10-foot D-pad Android TVs—pairing QR lobbies and zero-install vanilla JS web controllers across live <b>Fly.io</b> WebSocket rooms and an embedded <b>Ktor CIO</b> server for offline LAN play, with synced <b>Media3 ExoPlayer</b> dubbing, 24 kHz PCM TTS + 35 SFX cues, and live replay voting.</li>
        <li><b>Rust Backend Migration (<code>pack-server-rs</code>):</b> Migrated the <b>Fly.io</b> pack &amp; relay server from Kotlin/JVM to <b>Rust</b> (<code>axum</code> + <code>tokio</code> + <code>mongodb</code> + <code>rustls</code>), cutting idle RAM from <code>~135 MB</code> to <code>~5 MiB</code> (<code>~27×</code> reduction; <code>~26.5 MiB</code> under load on a 256 MB VM) and cold boot time by <code>~15×</code> (<code>~5.3s</code> → <code>~357 ms</code>).</li>
        <li><b>Systems &amp; Media Pipeline:</b> Non-blocking bounded <code>mpsc</code> WebSocket relay queues with borrowed <code>RelayEnvelope</code> parsing and <code>Arc&lt;str&gt;</code> fan-out, true streaming GridFS uploads/downloads with HTTP <code>Range</code> (<code>206</code>), Brotli + SHA-256 <code>ETag</code> cached web assets, and an automated Python public-domain clip-pack curation/transcription/build pipeline.</li>
      </ul>
      <p align="center">
        <code>Kotlin</code> · <code>Jetpack Compose</code> · <code>Android TV</code> · <code>Rust</code> · <code>Axum</code> · <code>Tokio</code> · <code>WebSockets</code> · <code>MongoDB</code> · <code>Fly.io</code>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3 align="center"><a href="https://alt-tab-delta.vercel.app">🕹️ AltTab</a></h3>
      <p align="center">
        <a href="https://alt-tab-delta.vercel.app">
          <img src="https://img.shields.io/badge/Live_Demo-alt--tab--delta.vercel.app-00DC82?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" />
        </a>
      </p>
      <p align="center"><b>Daily Focus-Break Mini-Game Hub</b></p>
      <ul>
        <li>Curated daily 3–5 min focus puzzles and brain breaks for your workday.</li>
        <li>Features <b>Chronicle</b>: a daily timeline ordering puzzle with butter-smooth Swapy FLIP drag-and-drop physics and progressive card locking.</li>
        <li>Automated self-healing AI puzzle generation pipeline.</li>
      </ul>
      <p align="center">
        <code>Next.js 16</code> · <code>React 19</code> · <code>TypeScript</code> · <code>Tailwind v4</code> · <code>MongoDB</code> · <code>Gemini AI</code>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3 align="center"><a href="https://github.com/UjjwalKaul/webremote">📱 Web Remote</a></h3>
      <p align="center">
        <a href="https://github.com/Gathin23/cleanyourtv/blob/main/SHOWCASE.md">
          <img src="https://img.shields.io/badge/CleanYourTV-Showcase-8A2BE2?style=flat-square&logo=android&logoColor=white" alt="Showcase" />
        </a>
      </p>
      <p align="center"><b>Zero-Install TV Companion Remote</b></p>
      <ul>
        <li>Tactile web remote and TV keyboard served over local Wi-Fi via on-device MicroQR pairing.</li>
        <li>Merged into the official <b><a href="https://github.com/Gathin23/cleanyourtv/blob/main/SHOWCASE.md">CleanYourTV Showcase</a></b>.</li>
        <li>Completely offline, self-hosted in-memory WebSocket server with zero cloud dependencies.</li>
      </ul>
      <p align="center">
        <code>Android TV</code> · <code>Java</code> · <code>WebSocket</code> · <code>Vanilla JS</code> · <code>Google TV</code>
      </p>
    </td>
  </tr>
</table>

---

### 🛠️ Tech Stack

#### 💻 Languages
<p align="left">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/rust/FFFFFF" />
    <source media="(prefers-color-scheme: light)" srcset="https://cdn.simpleicons.org/rust/000000" />
    <img src="https://cdn.simpleicons.org/rust/000000" alt="Rust" width="42" height="42" />
  </picture>&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/go/go-original.svg" alt="Go" width="42" height="42" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/kotlin/kotlin-original.svg" alt="Kotlin" width="42" height="42" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/java/java-original.svg" alt="Java" width="42" height="42" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" alt="TypeScript" width="42" height="42" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/javascript/javascript-original.svg" alt="JavaScript" width="42" height="42" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" alt="Python" width="42" height="42" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/html5/html5-original.svg" alt="HTML5" width="42" height="42" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/css3/css3-original.svg" alt="CSS3" width="42" height="42" />
</p>

#### 📱 Mobile & Frontend
<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/android/android-original.svg" alt="Android" width="42" height="42" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/jetpackcompose/jetpackcompose-original.svg" alt="Jetpack Compose" width="42" height="42" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/reactnative/reactnative-original.svg" alt="React Native" width="42" height="42" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg" alt="React" width="42" height="42" />&nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/nextdotjs/FFFFFF" />
    <source media="(prefers-color-scheme: light)" srcset="https://cdn.simpleicons.org/nextdotjs/000000" />
    <img src="https://cdn.simpleicons.org/nextdotjs/000000" alt="Next.js" width="42" height="42" />
  </picture>&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/tailwindcss/tailwindcss-original.svg" alt="Tailwind CSS" width="42" height="42" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/redux/redux-original.svg" alt="Redux" width="42" height="42" />
</p>

#### 🗄️ Backend, Databases & DevOps
<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/ktor/ktor-original.svg" alt="Ktor" width="42" height="42" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/nodejs/nodejs-original.svg" alt="Node.js" width="42" height="42" />&nbsp;&nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://cdn.simpleicons.org/express/FFFFFF" />
    <source media="(prefers-color-scheme: light)" srcset="https://cdn.simpleicons.org/express/000000" />
    <img src="https://cdn.simpleicons.org/express/000000" alt="Express" width="42" height="42" />
  </picture>&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/mongodb/mongodb-original.svg" alt="MongoDB" width="42" height="42" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" width="42" height="42" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/mysql/mysql-original.svg" alt="MySQL" width="42" height="42" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg" alt="Docker" width="42" height="42" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/flydotio/7B3FE4" alt="Fly.io" width="42" height="42" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" alt="Git" width="42" height="42" />
</p>

---

### 📊 GitHub Activity & Streak

<div align="center">
  <img src="https://streak-stats.demolab.com?user=ujjwalkaul&theme=tokyonight&hide_border=true" alt="GitHub Streak" width="98%" />
</div>

<br />

<div align="center">
  <img src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=ujjwalkaul&theme=tokyo-night&hide_border=true&area=true" alt="Activity Graph" width="98%" />
</div>
