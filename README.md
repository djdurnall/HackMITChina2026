# LEH Revision Portal

A modern, single-file web application designed to help students revise
efficiently for GCSE and A-Level subjects. The portal provides
structured revision modules, flashcards, exam-style questions, and
AI-powered feedback in a clean and responsive interface.

------------------------------------------------------------------------

## 📚 Project Background

The **LEH Revision Portal** was created to provide students with a fast,
accessible revision tool that works without installation or complex
setup. Many revision platforms require accounts, subscriptions, or large
frameworks. This project takes a different approach:

-   One single HTML file
-   Fully client-side
-   No build tools required
-   Easy for teachers to customise
-   Works instantly in a browser

The system is especially suited for schools that want a lightweight
revision portal students can open immediately from a shared drive,
website, or learning platform.

------------------------------------------------------------------------

## ✨ Features

### Core Features

-   GCSE and A-Level revision structure
-   Multi-subject support (Computer Science, Mathematics, English
    Literature, Economics, etc.)
-   Topic-based navigation
-   Flashcards with difficulty levels (Easy / Medium / Hard)
-   Exam-style question system
-   Marking criteria and model answers
-   Modern UI using Tailwind CSS
-   Fully responsive (mobile, tablet, and desktop)

------------------------------------------------------------------------

### AI Features

-   AI examiner using Gemini API
-   Automatic marking of student answers
-   Structured feedback
-   Results analysis
-   Performance insights

------------------------------------------------------------------------

### Teacher & Student Features

-   Teacher selection screen
-   Subject selection
-   Paper selection (e.g. Paper 1 / Paper 2)
-   Topic-based revision dashboard
-   Flashcard mode
-   Question practice mode
-   Mark scheme view
-   Results screen

------------------------------------------------------------------------

## 🧱 Project Structure

This project is intentionally built as a **single-file application** to
keep it easy to use and edit.

    leh-revision-portal.html
    │
    ├── <head>
    │   ├── Tailwind CSS (CDN)
    │   ├── Google Fonts
    │   ├── React 19 (ESM import)
    │   └── Theme configuration
    │
    ├── CONFIGURATION
    │   ├── API keys
    │   ├── Branding
    │   └── App settings
    │
    ├── DATA
    │   ├── Questions
    │   ├── Flashcards
    │   └── Course content
    │
    ├── COMPONENTS
    │   ├── Level selection
    │   ├── Teacher selection
    │   ├── Subject selection
    │   ├── Dashboard
    │   ├── Flashcards
    │   ├── Question system
    │   └── Results screen
    │
    └── APP LOGIC
        ├── Navigation
        ├── State management
        └── AI marking

------------------------------------------------------------------------

## 🚀 How to Run the Project

No installation is required.

### Step 1

Download the file:

    leh-revision-portal.html

### Step 2

Double-click the file to open it in your browser.

That's it. The portal will run instantly.

------------------------------------------------------------------------

## 🛠 How to Edit the Project

You can edit the project using any text editor:

-   VS Code
-   Notepad++
-   Sublime Text
-   Notepad

### Editing questions

Search for:

    getQuestionsForTopic()

Add a new question using the same format:

``` javascript
{
  id: 'cs-01-04',
  number: '4',
  marks: 3,
  text: "Your question here",
  hint: "Helpful hint",
  answerFocus: "keywords",
  modelAnswer: "Ideal answer",
  criteria: [
    { text: "Marking point 1", marks: 1 },
    { text: "Marking point 2", marks: 2 }
  ]
}
```

------------------------------------------------------------------------

### Editing flashcards

Search for:

    flashcards: [

Add a new card:

``` javascript
{ 
  id: "cs01-e4",
  difficulty: "Easy",
  front: "Question",
  back: "Answer"
}
```

------------------------------------------------------------------------

### Changing the app name or version

Search for:

``` javascript
const CONFIG = {
```

Edit:

``` javascript
APP_NAME: "LEH Revision Portal",
APP_VERSION: "1.0.0"
```

------------------------------------------------------------------------

## 🔑 Dependencies

This project uses CDN-based dependencies (no installation needed).

### Frontend

-   React 19 (ESM)
-   ReactDOM
-   Tailwind CSS
-   Google Fonts (Inter + Space Grotesk)
-   Material Symbols (icons)

### Optional

-   Gemini API (for AI marking)

------------------------------------------------------------------------

## 🔐 Setting Up the AI Marking System

To enable AI marking:

1.  Go to https://aistudio.google.com/
2.  Create a free API key.
3.  Find this line in the file:

``` javascript
GEMINI_API_KEY: "PASTE_YOUR_GEMINI_API_KEY_HERE"
```

4.  Replace it with your key.

------------------------------------------------------------------------

## 📱 Design Goals

The portal was built with the following priorities:

-   Fast loading
-   No installation required
-   Teacher-friendly editing
-   Mobile-first design
-   Clean academic aesthetic
-   Easy to expand with new subjects

------------------------------------------------------------------------

## 🧩 Future Improvements

Possible future features:

-   Progress tracking
-   Student login system
-   Exam timer mode
-   Past paper uploads
-   Analytics dashboard
-   Offline mode
-   Export results to CSV

------------------------------------------------------------------------

## 📄 License

This project is free to use for educational purposes.\
You may modify and adapt it for use in schools or personal revision
platforms.

------------------------------------------------------------------------

## 👨‍🏫 Author Purpose

This portal was designed to support students preparing for exams by
combining:

-   Structured revision
-   Flashcard recall
-   Exam-style questions
-   AI-based feedback
-   Simple usability
