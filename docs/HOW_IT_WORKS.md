# How Antigravity Tools Works

Welcome! If you are using Antigravity Tools and want to understand what's happening under the hood—especially if you're interested in learning how to develop software—this guide is for you.

We will break down the core concepts in simple terms, explain the technologies we use, and trace exactly what happens when you send a message to an AI.

---

## 1. The Big Picture: What is Antigravity Tools?

At its core, Antigravity Tools is an **API Proxy** and **Account Manager**.

But what does that mean?

Imagine you speak English, but the person you need to talk to only speaks French. You would need a translator. In the software world, different AI applications (like Claude Code, Cursor, or NextChat) and AI providers (like Google Gemini or Anthropic) often "speak" different formats (protocols).

Antigravity Tools sits in the middle as the ultimate translator and manager:
- **Proxy/Translator:** It takes requests from your favorite AI apps, translates them into the exact format the AI provider requires, sends them, and then translates the AI's response back so your app can understand it.
- **Account Manager:** AI providers have usage limits (quotas). If you have multiple accounts, Antigravity Tools automatically switches between them behind the scenes so you don't hit a wall when one account runs out of quota.

---

## 2. The Technologies Used (Our "Tech Stack")

When we say "Tech Stack," we mean the combination of programming languages and tools used to build the application. Antigravity Tools is a modern desktop application built with a popular stack:

### **Frontend: React & TypeScript**
- **What it is:** The "Frontend" is what you see and interact with—the buttons, the text, the dashboard. React is a tool created by Facebook to build user interfaces. TypeScript is just JavaScript (the language of the web) with strict rules to prevent bugs.
- **Why we use it:** It allows us to build a beautiful, responsive, and interactive dashboard that feels like a modern website.
- **Where it lives:** Look in the `src/` folder of the codebase.

### **Backend: Rust**
- **What it is:** The "Backend" is the engine under the hood. It does the heavy lifting: talking to the internet, managing files, translating protocols, and routing requests. Rust is a blazing-fast and incredibly safe programming language.
- **Why we use it:** Because translating thousands of AI messages requires high performance and low memory usage. Rust guarantees that our app runs smoothly without crashing.
- **Where it lives:** Look in the `src-tauri/src/` folder.

### **The Bridge: Tauri**
- **What it is:** Tauri is the magic glue that turns our React web pages and Rust engine into a native desktop app that you can install on Windows, macOS, or Linux.
- **Why we use it:** It allows us to use web technologies for the design, but system-level power for the logic, keeping the app size incredibly small compared to alternatives like Electron.

---

## 3. Step-by-Step: Journey of an AI Request

To really understand how it works, let's trace a single request. Imagine you type "Hello, AI!" in an app like Claude Code or NextChat, and you have Antigravity Tools running in the background.

### **Step 1: The Client Sends a Request**
Your AI app thinks it is talking directly to OpenAI or Anthropic, but you configured it to send the request to your local computer (e.g., `http://127.0.0.1:8045`). This is Antigravity Tools waiting for incoming messages.

### **Step 2: The Gateway Receives the Request**
The Rust backend (specifically, our Axum web server) receives the request. It looks at the message and says, "Ah, this is in the OpenAI format!"

### **Step 3: Account Scheduling & Quota Check**
Before translating, Antigravity Tools checks its database of your accounts.
- "Which account has enough quota right now?"
- "Is one rate-limited?"
It uses a smart algorithm (like P2C - Power of Two Choices) to pick the healthiest, fastest account available.

### **Step 4: Protocol Translation (The Middleware/Mapper)**
Let's say the chosen account is a Google Gemini account, but your request came in the OpenAI format.
Antigravity Tools maps the fields. It takes the OpenAI `messages` array and converts it into Gemini's `contents` format. If there are special features like "Thinking" or "Web Search," it handles those conversions too.

### **Step 5: Talking to the AI Provider**
The translated request is finally sent over the internet to Google's or Anthropic's actual servers.

### **Step 6: Translating the Response Back**
Google replies with a Gemini-formatted response. Antigravity Tools catches it, translates it back into the OpenAI format that your app expects, and sends it to your app.

### **Step 7: Real-time Streaming (SSE)**
If you are watching the AI type out its response word-by-word, this is called Streaming. Antigravity Tools handles this in real-time, instantly translating and passing along each chunk of text as it arrives, so there is zero delay.

---

## 4. How to Start Exploring the Code

If you want to learn how to develop by looking at this codebase, here is a suggested path:

1. **Start with the Interface:** Open `src/App.tsx`. This is the entry point of the React frontend. You can trace how pages like the Dashboard or Settings are loaded.
2. **Look at the Bridge:** Find a button in the frontend that saves settings. Look for a function call like `invoke('save_settings')`. This is Tauri sending a message from React to Rust.
3. **Follow it to the Engine:** Open `src-tauri/src/main.rs` or the `commands/` directory. Look for `save_settings`. This is where the Rust backend catches the message and actually saves the data to your hard drive.
4. **Explore the Translators:** If you want to see the hardcore logic, look inside `src-tauri/src/proxy/handlers/`. This is where the translation between OpenAI, Claude, and Gemini protocols happens.

Welcome to software development! Don't be afraid to break things locally, experiment, and learn.