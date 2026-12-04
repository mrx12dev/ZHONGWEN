# 🏮 Zhongwen (中文) — Complete HSK 1–9 Mandarin Chinese Learning Platform

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Web Speech API](https://img.shields.io/badge/Web_Speech_API-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=github&logoColor=white)

A comprehensive, zero-dependency Mandarin Chinese learning web application built with **HTML5**, **CSS3**, and **Vanilla JavaScript**. Covering the full **HSK 1 through HSK 7–9** syllabus, Zhongwen combines interactive Hanzi stroke-order animations, native Mandarin audio pronunciation, spaced-repetition flashcards, and a multi-mode quiz engine in a lightweight, mobile-friendly interface.

🔗 **Live Demo:** [the12x.github.io/zhongwen](https://THE12X.github.io/zhongwen/)

---

## ✨ Features

- **Full HSK 1–9 Vocabulary Curriculum:**
  - Complete word lists spanning **HSK 1**, **HSK 2**, **HSK 3**, **HSK 4**, **HSK 5**, **HSK 6**, and **HSK 7–9** with Simplified Chinese characters, tonal Pinyin, and English definitions.
  - Real-time search, HSK-level filtering, and automatic `localStorage` mastery progress tracking.
- **Interactive Stroke-Order Animation & Tracing:**
  - Powered by **Hanzi Writer** for stroke-by-stroke character animations and guided interactive stroke-order writing practice.
- **Spaced-Repetition Flashcard Deck:**
  - Flip cards between Hanzi, Pinyin, and English translations with deck **Shuffle**, level filtering, and persistent progress tracking.
- **5-Mode Interactive Quiz Engine:**
  - **Character → Pinyin:** Match displayed Hanzi characters to their exact tonal Pinyin.
  - **Character → English:** Identify the English meaning of a Chinese character or word.
  - **Pinyin → Character:** Select the correct Hanzi from Pinyin prompts.
  - **English → Character:** Recall the matching Chinese character from its English definition.
  - **Listen → Character:** Audio-first comprehension mode testing spoken Mandarin recognition.
- **Native Mandarin Audio Pronunciation:**
  - Powered by the browser **Web Speech API (`zh-CN`)** with cross-device voice initialization and mobile playback support.
- **Responsive Modern UI:**
  - Animated **ZHONGWEN** hero landing section, **Poppins** typography, and a responsive layout built for desktop and mobile browsers.

---

## 📊 Languages Used

![Top Language](https://img.shields.io/github/languages/top/THE12X/zhongwen?style=for-the-badge&color=F7DF1E)
![Language Count](https://img.shields.io/github/languages/count/THE12X/zhongwen?style=for-the-badge&color=E34F26)

| Language | Icon | Share | Usage |
| :--- | :--- | :---: | :--- |
| **JavaScript** | ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) | `98.2%` | HSK 1–9 vocabulary dataset, 5-mode quiz engine, flashcards, Hanzi Writer & Web Speech audio |
| **CSS** | ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) | `1.2%` | Theme styling, 3D card flip animations, hero character effects & responsive grid |
| **HTML** | ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) | `0.6%` | App structure (Home, Vocabulary, Flashcards, Quizzes, About) & Poppins font setup |

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend Core** | HTML5, CSS3, Vanilla JavaScript (ES6+) |
| **Character Rendering** | Hanzi Writer CDN (Stroke-order animation & interactive tracing) |
| **Audio & Persistence** | Web Speech API (`SpeechSynthesis` `zh-CN`), Browser `localStorage` |
| **Typography & Icons** | Google Fonts (`Poppins`), Font Awesome |
| **Deployment** | GitHub Pages |

---

## 📂 Project Structure

```text
zhongwen/
├── index.html             # App layout (Home, Vocabulary, Flashcards, Quizzes & About sections)
├── style.css              # Visual theme, card flip transitions & responsive mobile/desktop styles
└── script.js              # HSK 1–9 vocabulary bank, quiz modes, flashcards, Hanzi Writer & audio
```

---

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/THE12X/zhongwen.git](https://github.com/THE12X/zhongwen.git)
   cd zhongwen
   ```
2. **Run locally:**
   Because Zhongwen uses a zero-build, static architecture, open `index.html` directly in any modern browser or serve it locally:
   ```bash
   npx serve .
   ```

---

## 👤 Author

**Mohamed Kammou (MRX)**
- GitHub: [@THE12X](https://github.com/THE12X)
- LinkedIn: [mohamedkammou](https://www.linkedin.com/in/mohamedkammou)
- Email: mrxmk700@gmail.com
