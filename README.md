# 🚀 CodeFix AI

### Understand the bug. Fix the code. Ship with confidence.

\<!-- =============== BANNER =============== -->

\<p align="center">
&#x20; \<!-- Add your CodeFix AI banner image here -->
<img width="1983" height="793" alt="CodeFix AI_ Understand, Fix, Ship" src="https://github.com/user-attachments/assets/60c897f2-dc1f-4a3c-ac23-cf4e54b51319" />

\</p>

\<p align="center">
&#x20; \<b>An AI-powered code debugging and analysis platform that helps developers identify bugs, understand root causes, improve code quality, and generate corrected code using Google Gemini.\</b>
\</p>

\<p align="center">
&#x20; \<a href="[https://codefix-ai-dev.vercel.app/](https://codefix-ai-dev.vercel.app/)">🚀 Live Demo\</a>
&#x20; \&nbsp;•\&nbsp;
&#x20; \<a href="#-features">✨ Features\</a>
&#x20; \&nbsp;•\&nbsp;
&#x20; \<a href="#-how-it-works">⚙️ How It Works\</a>
&#x20; \&nbsp;•\&nbsp;
&#x20; \<a href="#-architecture">🏗️ Architecture\</a>
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Next.js-16-black?logo=next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)" />
&#x20; \<img src="[https://img.shields.io/badge/TypeScript-Ready-blue?logo=typescript](https://img.shields.io/badge/TypeScript-Ready-blue?logo=typescript)" />
&#x20; \<img src="[https://img.shields.io/badge/AI-Google_Gemini-4285F4?logo=google](https://img.shields.io/badge/AI-Google_Gemini-4285F4?logo=google)" />
&#x20; \<img src="[https://img.shields.io/badge/Editor-Monaco-purple](https://img.shields.io/badge/Editor-Monaco-purple)" />
&#x20; \<img src="[https://img.shields.io/badge/Deployment-Vercel-success?logo=vercel](https://img.shields.io/badge/Deployment-Vercel-success?logo=vercel)" />
\</p>

---

## 🎬 Meet Your AI Coding Assistant

Debugging is an essential part of software development, but understanding why something breaks can sometimes take more time than fixing it.

Developers regularly deal with logical errors, runtime exceptions, incorrect conditions, unsafe property access, and code quality issues.

**CodeFix AI makes debugging smarter.**

Paste your code, upload a source file, or describe an unexpected behavior. Let AI analyze the implementation, identify potential problems, explain their root causes, and suggest corrected code.

But CodeFix AI goes beyond basic debugging.

It brings multiple AI-powered developer tools into one workspace, helping developers understand, fix, optimize, review, and test their code.

---

## 💡 What Is CodeFix AI?

CodeFix AI is an AI-powered code debugging and analysis platform built with Next.js, TypeScript, and Google Gemini.

It transforms a simple source-code input into a structured analysis experience.

Instead of returning only a corrected code snippet, the platform provides:

- Detailed debugging reports.
- Issue severity classification.
- Root cause explanations.
- Code-level line references.
- Corrected source code.
- Visual code comparisons.
- Performance and security observations.
- Suggested test cases.
- AI-powered follow-up conversations.

The platform is designed around one simple philosophy:

**Don't just fix the code. Understand why it broke.**

---

## ✨ Features

\<table>
\<tr>
\<td width="50%">

### 🐛 AI Bug Detection

Identify logical errors, runtime issues, incorrect conditions, unsafe property access, and potential implementation problems.

\</td>
\<td width="50%">

### 🧠 Explain Code

Get high-level summaries, section-by-section walkthroughs, function explanations, key concepts, and complexity analysis.

\</td>
\</tr>

\<tr>
\<td width="50%">

### ⚡ Code Optimization

Improve readability, maintainability, and performance with AI-generated optimized implementations and explanations.

\</td>
\<td width="50%">

### 🧪 Test Case Generation

Generate relevant test scenarios, edge cases, and expected behavior based on the provided source code.

\</td>
\</tr>

\<tr>
\<td width="50%">

### 🛡️ Security Review

Analyze code for injection-related patterns, unsafe practices, and potential security concerns with actionable recommendations.

\</td>
\<td width="50%">

### 📊 Code Quality Review

Evaluate maintainability, readability, error handling, complexity, and overall code quality with structured findings.

\</td> \</tr>

\<tr>
\<td width="50%">

### 🔍 Visual Code Diff

Compare original and corrected code using side-by-side or inline views with highlighted additions and removals.

\</td>
\<td width="50%">

### 💬 Contextual AI Chat

Ask follow-up questions about your code and debugging report while preserving the current analysis context.

\</td>
\</tr>

\<tr>
\<td width="50%">

### 📚 Debug History

Search previous debugging sessions, revisit reports, and access saved solutions directly from the application.

\</td>
\<td width="50%">

### 🎨 Developer Experience

Monaco editor, syntax highlighting, automatic language detection, light and dark themes, keyboard shortcuts, and responsive layouts.

\</td>
\</tr>
\</table>

---

## ⚙️ How It Works

```mermaid
flowchart TD
    A["👨‍💻 Developer"] --> B["📝 Code Editor"]
    B --> C["Paste / Write / Upload Source File"]
    C --> D["Next.js API Layer"]
    D --> E["Request Validation"]
    E --> F["Google Gemini AI"]
    F --> G["AI Code Analysis"]
    G --> H["Structured JSON Response"]
    H --> I["Schema Validation"]
    I --> J["Debugging Report"]
    I --> K["Corrected Code"]
    I --> L["Recommendations"]
    I --> M["Suggested Test Cases"]
    J --> N["Results Workspace"]
    K --> N
    L --> N
    M --> N
    N --> O["Visual Diff & Follow-up Chat"]
```

### The debugging workflow

**01 — Provide Your Code**

Paste code directly into the Monaco editor or upload a supported source file.

**02 — Describe the Problem (Optional)**

Provide an error message or explain the expected behavior to give AI additional context.

**03 — AI-Powered Analysis**

The backend sends the source code and relevant context to Google Gemini for analysis.

**04 — Identify Root Causes**

AI identifies potential issues, classifies their severity, references relevant lines, and explains why the problems occur.

**05 — Generate Corrected Code**

Receive an improved implementation alongside explanations and recommendations.

**06 — Review the Changes**

Compare the original and corrected implementations using the visual diff viewer.

**07 — Continue the Conversation**

Ask follow-up questions, explore recommendations, and understand the debugging results through contextual AI chat.

---

## 🏗️ Architecture

CodeFix AI follows a modular full-stack architecture that separates the user interface, AI integration, validation, and local data management.

```mermaid
flowchart TB
    USER["👤 Developer"]
    subgraph FRONTEND["Frontend Layer"]
        UI["Next.js / React UI"]
        EDITOR["Monaco Editor"]
        TOOLS["AI Developer Tools"]
        RESULTS["Results & Diff Workspace"]
        CHAT["Contextual Chat"]
    end

    subgraph BACKEND["Backend Layer"]
        API["Next.js API Routes"]
        PROMPT["Prompt Management"]
        VALIDATION["Zod Validation"]
        PARSER["JSON Parsing & Repair"]
        ERRORS["Error Handling"]
    end

    subgraph AI["AI Layer"]
        GEMINI["Google Gemini API"]
    end

    subgraph DATA["Data Layer"]
        HISTORY["Local History Storage"]
        REPOSITORY["History Repository"]
    end

    USER --> UI
    UI --> EDITOR
    UI --> TOOLS
    EDITOR --> API
    TOOLS --> API
    API --> PROMPT
    PROMPT --> GEMINI
    GEMINI --> PARSER
    PARSER --> VALIDATION
    VALIDATION --> ERRORS
    ERRORS --> RESULTS
    RESULTS --> CHAT
    UI --> REPOSITORY
    REPOSITORY --> HISTORY
```

### Frontend Layer

- Dashboard and application navigation.
- Monaco-based source code editor.
- Debugging and analysis workspace.
- Results dashboard and visual diff viewer.
- Contextual AI chat.
- History and saved solutions.
- Settings and developer tools.

### Backend Layer

- Next.js API route handlers.
- Gemini API integration.
- AI prompt management.
- Request and response validation.
- Defensive JSON parsing and repair.
- Error handling and response normalization.

### AI Layer

Google Gemini powers the core intelligence behind debugging, explanation, optimization, test generation, security analysis, and code quality reviews.

### Data Layer

- Browser-based local history storage.
- Repository abstraction for history operations.
- Local search and saved session management.

---

## 🛠️ Tech Stack

| Technology        | Purpose                                |
| ----------------- | -------------------------------------- |
| Next.js 16        | Full-stack application framework       |
| React.js          | Interactive user interface             |
| TypeScript        | Type safety and maintainability        |
| Tailwind CSS      | Styling and responsive layouts         |
| Google Gemini API | AI-powered code analysis               |
| Google GenAI SDK  | Gemini API integration                 |
| Monaco Editor     | Advanced code editing experience       |
| Zod               | Request and response schema validation |
| localStorage      | Local debugging history                |
| Vercel            | Application deployment                 |

### AI Integration

Google Gemini acts as the intelligence layer for CodeFix AI.

The application uses AI for:

- Code debugging and root cause analysis.
- Code explanation and walkthroughs.
- Code optimization.
- Test case generation.
- Security reviews.
- Code quality evaluations.
- Contextual follow-up conversations.

### Structured AI Responses

One important engineering decision is how AI responses are handled.

Instead of directly rendering raw LLM output, CodeFix AI uses a structured response pipeline:

1. Request structured JSON from Gemini.
2. Parse the generated response.
3. Repair malformed JSON when possible.
4. Validate the response using Zod schemas.
5. Retry once when validation fails.
6. Return normalized errors instead of allowing invalid responses to crash the application.

This approach helps make AI-powered functionality more predictable and maintainable.

---

## 🔬 AI Developer Tools Breakdown

### 🐛 1. Fix Bugs

Analyzes source code and identifies potential problems.

- Logical errors.
- Runtime issues.
- Incorrect operators and conditions.
- Null and undefined access.
- Root cause explanations.
- Corrected code suggestions.

### 🧠 2. Explain Code

Makes unfamiliar code easier to understand.

- Overall code summary.
- Function-level explanations.
- Section-by-section walkthrough.
- Key programming concepts.
- Time and space complexity observations.

### ⚡ 3. Optimize Code

Improves existing implementations while considering their intended behavior.

- Readability improvements.
- Modern programming patterns.
- Performance suggestions.
- Optimization trade-offs.
- Original versus optimized code.

### 🧪 4. Generate Test Cases

Helps developers explore how their code should behave.

- Test scenarios.
- Edge cases.
- Expected outputs.
- Potential failure conditions.
- Testing recommendations.

### 🛡️ 5. Security Review

Identifies potentially unsafe coding patterns.

- Injection-related patterns.
- Unsafe implementation practices.
- Potential vulnerabilities.
- Security observations.
- Improvement recommendations.

### 📊 6. Code Quality Review

Evaluates the overall quality of the implementation.

- Quality score.
- Maintainability observations.
- Readability concerns.
- Error-handling improvements.
- Complexity-related findings.
- Actionable recommendations.

---

## 📂 Supported Languages & File Formats

CodeFix AI supports single-source-file analysis across multiple programming languages.

| Language   | Supported Extensions |
| ---------- | -------------------- |
| JavaScript | `.js`, `.jsx`        |
| TypeScript | `.ts`, `.tsx`        |
| Python     | `.py`                |
| Java       | `.java`              |
| C / C++    | `.c`, `.cpp`         |
| Go         | `.go`                |
| PHP        | `.php`               |
| HTML       | `.html`              |
| CSS        | `.css`               |
| JSON       | `.json`              |
| SQL        | `.sql`               |
| Vue        | `.vue`               |

### Input Limits

- Maximum file size: 200 KB.
- Maximum characters: 60,000.
- Maximum lines: 3,000.
- Maximum problem description: 4,000 characters.
- One source file per analysis.

**Note:** CodeFix AI currently focuses on individual source-file analysis. It does not support ZIP uploads, multi-file analysis, or complete repository analysis.

---

## 📸 Project Preview

Explore the different parts of the CodeFix AI experience.

\<!-- Replace the placeholders with your GitHub-hosted screenshot URLs -->

### 1. Main Dashboard

\<!-- \<img width="100%" src="YOUR_DASHBOARD_IMAGE_URL" alt="CodeFix AI Dashboard" /> -->

### 2. AI Code Debugging

\<!-- \<img width="100%" src="YOUR_DEBUG_IMAGE_URL" alt="AI Code Debugging" /> -->

### 3. Explain Code

\<!-- \<img width="100%" src="YOUR_EXPLAIN_IMAGE_URL" alt="Explain Code" /> -->

### 4. Code Optimization

\<!-- \<img width="100%" src="YOUR_OPTIMIZE_IMAGE_URL" alt="Code Optimization" /> -->

### 5. Security Review

\<!-- \<img width="100%" src="YOUR_SECURITY_IMAGE_URL" alt="Security Review" /> -->

### 6. Code Quality Review

\<!-- \<img width="100%" src="YOUR_QUALITY_IMAGE_URL" alt="Code Quality Review" /> -->

### 7. Debugging Results & Visual Diff

\<!-- \<img width="100%" src="YOUR_RESULTS_IMAGE_URL" alt="Debugging Results" /> -->

---

## 🔐 Privacy & Security

CodeFix AI uses a server-side API integration approach.

- Gemini API credentials are stored in server-side environment variables.
- API keys are not exposed to the browser.
- Source files are read in the browser.
- Code is transmitted to the backend only when the user initiates an analysis.
- Debugging history is stored locally in the browser.

**Important:** Submitted source code is transmitted to the configured Google Gemini service for processing. Avoid submitting confidential, proprietary, or sensitive code unless you have permission to do so.

---

## 🧩 Engineering Challenges

### Reliable LLM Responses

LLM responses can occasionally contain malformed JSON, missing fields, or unexpected structures.

The application addresses this through defensive parsing, JSON repair, schema validation, and controlled retries.

### AI Response Consistency

Different programming languages and code structures require different analysis approaches.

Structured prompts and response schemas help maintain consistency across the different developer tools.

### Meaningful Code Comparisons

Showing corrected code alone is not enough. Developers need to understand what changed and why.

The visual diff workspace highlights additions and removals, making proposed changes easier to review.

### Contextual AI Conversations

Follow-up questions should retain the context of the original debugging session.

The contextual chat uses the current source code and analysis report to support more relevant conversations.

### User Experience During AI Processing

AI operations can take time, especially when analyzing larger source files.

The application provides progress indicators, loading states, friendly errors, and responsive interactions to make these operations easier to understand.

### Secure API Integration

AI credentials should never be exposed in frontend code.

Gemini API requests are handled through server-side routes, with credentials accessed through environment variables.

---

## 🎯 Who Is It For?

- Software developers debugging everyday code.
- Students learning programming concepts.
- Developers exploring unfamiliar codebases.
- Engineers looking to improve code quality.
- Developers reviewing code for potential security concerns.
- Anyone interested in integrating AI into software development workflows.

---

## 🗺️ Future Possibilities

Potential directions for future development:

- [ ] Multi-file code analysis.
- [ ] GitHub repository integration.
- [ ] Pull request code review.
- [ ] Support for larger codebases.
- [ ] Automated test execution.
- [ ] Additional LLM provider integrations.
- [ ] Team-based debugging workspaces.
- [ ] Persistent cloud-based debugging history.

---

## 🚀 Try CodeFix AI

\<p align="center">

### Understand your code. Debug smarter. Build better.

\<a href="[https://codefix-ai-dev.vercel.app/](https://codefix-ai-dev.vercel.app/)">   \<b>⚡ Launch CodeFix AI\</b> \</a>

\<br/>\<br/>

Experience AI-powered debugging, code explanation, optimization, security review, and code quality analysis in one workspace.

\</p>

---

## 👨‍💻 About This Project

CodeFix AI is an independently developed personal project exploring practical applications of Generative AI in software engineering.

The project focuses on combining full-stack development with LLM integration, structured AI responses, prompt engineering, code analysis, and developer productivity workflows.

**Project Status:** Deployed — Live Demo Available.

**Source Code:** Private.

---

\<p align="center">
&#x20; \<b>Built with curiosity, code, and AI. ❤️\</b>
&#x20; \<br/>
&#x20; \<i>Understand the bug. Fix the code. Ship with confidence.\</i>
\</p>
