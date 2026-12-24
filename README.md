<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d0d,40:1a0000,80:3d0000,100:FF0000&height=220&section=header&text=YouTube%20Clone&fontSize=60&fontColor=FF0000&animation=fadeIn&fontAlignY=38&desc=▶️%20Full%20YouTube%20UI%20Clone%20Built%20with%20Next.js%2015%20%2B%20TypeScript&descAlignY=60&descColor=aaaaaa&descSize=15" width="100%"/>

</div>

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&pause=1000&color=FF0000&center=true&vCenter=true&width=750&lines=▶️+Full+YouTube+UI+Clone;⚡+Built+with+Next.js+15+%2B+TypeScript;🎨+Pixel-Perfect+YouTube+Design;📱+Fully+Responsive+%E2%80%94+Mobile+%26+Desktop;🔥+149%2B+Commits+%E2%80%94+Actively+Built;🚀+Vibe+Coded+with+Orchids+AI)](https://git.io/typing-svg)

</div>

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js_15-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Orchids AI](https://img.shields.io/badge/Built%20with-Orchids%20AI-FF0000?style=for-the-badge)

</div>

<div align="center">

[![Star](https://img.shields.io/github/stars/Tcode-Motion/youtube-clone?style=for-the-badge&color=yellow)](https://github.com/Tcode-Motion/youtube-clone/stargazers)
[![Forks](https://img.shields.io/github/forks/Tcode-Motion/youtube-clone?style=for-the-badge&color=blue)](https://github.com/Tcode-Motion/youtube-clone/forks)
[![Commits](https://img.shields.io/github/commit-activity/t/Tcode-Motion/youtube-clone?style=for-the-badge&color=FF0000&label=Commits)](https://github.com/Tcode-Motion/youtube-clone/commits)

</div>

---

<div align="center">

```
╔══════════════════════════════════════════════════════════════════╗
║  YouTube — but built from scratch.                               ║
║  Every component. Every layout. Every interaction.               ║
║                                       — Tcode-Motion ⚡           ║
╚══════════════════════════════════════════════════════════════════╝
```

</div>

---

## ▶️ About

A **YouTube UI clone** built with **Next.js 15** and **TypeScript**: homepage layout, video cards, sidebar, navbar, search, channel, library, history and account pages, with a responsive dark design. Live data comes from the YouTube Data API v3 and Supabase, so you need your own API keys to run it (see Getting Started).

> 🎯 *The goal: clone one of the world's most complex UI systems — and make it indistinguishable from the real thing.*

---

## ✨ Features

| 🌟 Feature | 📖 Description |
|:---|:---|
| 🏠 **Homepage Layout** | Full YouTube homepage with video grid, sidebar & navbar |
| 🎬 **Video Cards** | Thumbnail, title, channel name, views & time — just like real YouTube |
| 🔍 **Search Bar** | Functional search UI with YouTube-style design |
| 📱 **Fully Responsive** | Perfect on mobile, tablet, and desktop |
| 🌙 **Dark UI** | YouTube's signature dark theme — pixel perfect |
| ⚡ **Next.js App Router** | Built on latest Next.js 15 architecture |
| 🤖 **Vibe Coded** | Built with **Orchids AI** — AI-assisted full-stack development |
| 🔥 **149+ Commits** | Actively developed with continuous improvements |

---

## 🛠️ Tech Stack

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js_15-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Geist Font](https://img.shields.io/badge/Geist_Font-000000?style=for-the-badge&logo=vercel&logoColor=white)

</div>

| Layer | Technology |
|:---|:---:|
| **Framework** | Next.js 15.3 (App Router) + React 19 |
| **Language** | TypeScript |
| **Styling** | Tailwind CSS 4 |
| **Data** | YouTube Data API v3 + Supabase |
| **Font** | Geist by Vercel (auto-optimized) |
| **AI Builder** | Orchids AI |
| **Package Manager** | Bun (npm also works) |

---

## 🚀 Getting Started

### Prerequisites
- Node.js 20+ or Bun
- A YouTube Data API v3 key from Google Cloud Console
- A Supabase project (URL and anon key)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Tcode-Motion/youtube-clone.git

# 2. Navigate into the project
cd youtube-clone

# 3. Install dependencies
bun install
# or
npm install

# 4. Set up environment variables
cp .env.example .env.local
# then fill in your own keys in .env.local
```

Never commit .env.local or paste real keys into .env.example.
.env.example holds placeholders only.

### Run Development Server

```bash
bun dev
# or
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build for Production

```bash
npm run build
npm run start
```
---

## 📁 Project Structure

```text
youtube-clone/
|-- src/
|   |-- app/              # Next.js App Router pages (account, auth,
|   |                     # channel, feed, history, library, studio)
|   |-- components/       # UI components
|   |-- hooks/            # React hooks
|   |-- lib/              # Helpers and clients
|   |-- visual-edits/     # Orchids visual edit support
|   `-- middleware.ts     # Request middleware
|-- public/               # Static assets
|-- .orchids/             # Orchids AI integration config
|-- .env.example          # Placeholder env vars, copy to .env.local
|-- components.json       # Component registry
|-- eslint.config.mjs     # ESLint config
|-- next.config.ts        # Next.js configuration
|-- postcss.config.mjs    # Tailwind CSS 4 via PostCSS
|-- package.json
|-- tsconfig.json         # TypeScript config
`-- README.md
```
---

## 🤖 Built with Orchids AI

> This project was created using **[Orchids AI](https://orchids.ai)** — an AI-powered full-stack development platform that generates complete Next.js applications from natural language prompts.

```
Describe UI → Orchids AI generates full Next.js code → Ship it
```

This is **vibe coding** — build complete production apps by describing what you want. No manual boilerplate. No setup from scratch.

---

## 🤝 Contributing

Contributions are welcome!

- ⭐ **Star** the repo if you like it
- 🐛 **Open an issue** for bugs
- 🔧 **Submit a PR** for improvements

---

## 👨‍💻 Author

<div align="center">

**Tanmoy — Tcode-Motion**

[![GitHub](https://img.shields.io/badge/GitHub-Tcode--Motion-181717?style=for-the-badge&logo=github)](https://github.com/Tcode-Motion)
[![YouTube](https://img.shields.io/badge/YouTube-Sach%20Ka%20Switch-FF0000?style=for-the-badge&logo=youtube)](https://youtube.com/@sachkaswitch)

*"Predict the future by coding it." ⚡*

</div>

---

## 📄 License

This project is licensed under the **MIT License**.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF0000,50:3d0000,100:0d0d0d&height=120&section=footer&text=▶️%20Built%20from%20Scratch&fontSize=22&fontColor=FF0000&animation=fadeIn&fontAlignY=65" width="100%"/>

</div>
