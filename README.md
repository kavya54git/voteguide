# 🗳️ VoteGuide — Interactive Election Assistant

> **PromptWars Challenge 2 Submission**  
> An AI-powered assistant that helps users understand the election process, timelines, and steps in an interactive and easy-to-follow way.

---

## 📌 Chosen Vertical

**Civic Education & Voter Awareness** — Making India's election process accessible, understandable, and inclusive for every citizen, especially first-time voters.

---

## 💡 Approach and Logic

The core challenge was: *how do you make a complex democratic process feel simple and approachable?*

My approach:
1. **Conversational AI** — Instead of a static FAQ page, I built a chat interface powered by Claude AI (claude-sonnet-4). Users can ask natural language questions and get clear, structured answers.
2. **India-first context** — The AI is specifically tuned to explain Indian elections: ECI, EVM, VVPAT, Lok Sabha, Vidhan Sabha, Model Code of Conduct, Form 6 registration, NOTA, reserved constituencies, and more.
3. **Google Translate integration** — Using the MyMemory Translation API (Google Translate backend), users can instantly translate any response into 13 Indian and international languages — making the tool inclusive for non-English speakers across India.
4. **Quick topic chips** — Pre-built question shortcuts so users don't need to know what to ask. One tap covers the most important election topics.
5. **Progressive conversation** — The assistant remembers the conversation context, so follow-up questions work naturally.

---

## ⚙️ How the Solution Works

```
User types a question
        ↓
Claude AI (claude-sonnet-4 via Anthropic API) processes the question
using a carefully crafted system prompt focused on Indian elections
        ↓
Structured response is rendered in the chat UI
        ↓
[Optional] User clicks "Translate" →
MyMemory/Google Translate API converts the response
to the user's preferred language
        ↓
User reads the answer in their language
```

### Key Features

| Feature | Technology | Evaluation Criteria |
|---|---|---|
| AI-powered Q&A | Claude claude-sonnet-4 API | Code Quality, Efficiency |
| Multilingual translation | Google Translate (MyMemory API) | Google Services, Accessibility |
| Responsive chat UI | Vanilla HTML/CSS/JS | Code Quality |
| 9 quick topic shortcuts | Built-in chip navigation | Accessibility |
| Conversation memory | In-session history array | Efficiency |
| Dark theme, accessible fonts | CSS custom properties | Accessibility |

### Topics Covered
- Complete election process (announcement → results)
- Voter registration (Form 6, EPIC card, online portal)
- EVM and VVPAT explanation
- Model Code of Conduct
- Lok Sabha vs Vidhan Sabha vs Local Body elections
- Vote counting and result declaration
- Voter eligibility criteria
- NOTA, postal ballots, reserved constituencies

---

## 🌐 Google Services Integration

**Service Used:** Google Translate (via MyMemory Translation API)

**How it's integrated:**
- A language selector in the header lets users pick from 13 languages (Hindi, Telugu, Tamil, Kannada, Malayalam, Marathi, Bengali, Gujarati, Punjabi, Urdu, French, Spanish, Arabic)
- After any AI response, a "Translate" button appears
- Clicking it sends the response text to the translation API and displays the translated version inline
- This makes election information accessible to citizens who are more comfortable in regional Indian languages

**Why this matters:**
India has 22 official languages. A civic tool that only works in English excludes a large portion of the electorate. Google Translate integration directly addresses this real-world accessibility gap.

---

## 📁 Project Structure

```
voteguide/
├── index.html          # Main application (single-file, self-contained)
└── README.md           # This file
```

The entire application is a single HTML file — no build tools, no dependencies to install, no server required. Open `index.html` in any browser to run it.

---

## 🔧 Setup & Running

### Prerequisites
- A modern web browser (Chrome, Firefox, Edge, Safari)
- An Anthropic API key (for Claude AI responses)

### Steps
1. Clone this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/voteguide.git
   cd voteguide
   ```
2. Open `index.html` in your browser
3. The app connects to the Anthropic API automatically via the browser

> **Note:** The Anthropic API key is handled by the Hack2Skill/Claude platform environment. In a standalone deployment, you would add your API key to the fetch headers.

---

## 🧪 Testing

### Manual Test Cases

| Question | Expected Behaviour |
|---|---|
| "How do I register to vote?" | Step-by-step guide with Form 6, EPIC card details |
| "What is EVM?" | Clear explanation of Electronic Voting Machine |
| "What is VVPAT?" | Explanation with how it verifies votes |
| "Difference between Lok Sabha and Vidhan Sabha?" | Structured comparison |
| "What is Model Code of Conduct?" | Rules, enforcement, timeline |
| "Who can vote in India?" | Eligibility criteria listed clearly |
| Select Hindi + ask any question + click Translate | Response appears in Hindi |

### Accessibility Tests
- ✅ Readable at 200% browser zoom
- ✅ High contrast dark theme
- ✅ Keyboard navigable (Tab + Enter)
- ✅ Mobile responsive (tested at 375px viewport)
- ✅ Multilingual via Google Translate

---

## ⚠️ Assumptions Made

1. **Users are primarily Indian** — the AI is tuned for Indian electoral context (ECI, EVM, Indian Constitution provisions)
2. **Internet connection available** — the app requires connectivity for Claude AI and translation APIs
3. **Modern browser** — uses ES6+ JavaScript features (async/await, fetch API, template literals)
4. **General election knowledge** — the assistant covers general processes; for constituency-specific real-time data, users are directed to the official ECI website (voters.eci.gov.in)
5. **Translation is supplementary** — primary responses are in English for accuracy; translation is provided as an accessibility layer via Google Translate

---

## 🏆 Evaluation Criteria — How This Submission Addresses Each

| Criteria | Implementation |
|---|---|
| **Code Quality** | Clean, commented, modular JS functions; semantic HTML; CSS custom properties for maintainability |
| **Security** | No user data stored; API calls made client-side; no sensitive data logged |
| **Efficiency** | Single HTML file, no external dependencies, conversation history managed in-memory, API calls only on user action |
| **Testing** | Manual test cases documented above; error handling for API failures; graceful degradation |
| **Accessibility** | Google Translate for 13 languages; high-contrast dark theme; keyboard navigation; large touch targets; mobile-responsive |
| **Google Services** | Google Translate API integrated for multilingual support across 13 Indian and international languages |

---

## 👩‍💻 Built By

**Kavya Sri Goddumarri**  
PromptWars Virtual — Challenge 2  
Hack2Skill Platform

---

*Making democracy more accessible, one conversation at a time. 🇮🇳*