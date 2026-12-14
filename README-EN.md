
## EN

# DailyNihongo

**DailyNihongo** is an iOS Japanese learning app designed for Korean speakers.

Study Japanese vocabulary, kanji, and grammar from **JLPT N5 to N1** through structured learning stages, quizzes, and daily practice.

All learning content is bundled with the app as local JSON files. Learning lists, quizzes, Daily Word, and Lock Screen widgets work entirely offline. Learning progress and user preferences are stored locally on the device.

App Download link : https://apps.apple.com/kr/app/dailynihongo/id6831482489

---
| Home | Kanji | Vocab
|:---:|:---:|:---:
| ![Home](images/home.png) | ![Home](images/kanji.png) | ![Home](images/vocab.png) 

| Grammar | Quiz | Record | Rockscreen |
|:---:|:---:|:---:|:---:
| ![Home](images/grammar.png) | ![Home](images/quiz.png) | ![Home](images/record.png) | ![Home](images/rockscreen.png) 
---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
  - [JLPT Learning](#jlpt-learning)
  - [Japanese Placement Test](#japanese-placement-test)
  - [Quizzes](#quizzes)
  - [Favorites](#favorites)
  - [Learning Records](#learning-records)
  - [Daily Learning](#daily-learning)
  - [Lock Screen Widget](#lock-screen-widget)
  - [Study Reminders and Appearance](#study-reminders-and-appearance)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Contact](#contact)

---

## Project Overview

DailyNihongo consists of four main tabs.

| Tab | Description |
| --- | --- |
| **Home** | Daily Word, Daily Grammar, monthly learning statistics, and favorites |
| **Learning** | JLPT-level vocabulary, kanji, and grammar learning, including mixed stage-based exercises |
| **Quiz** | Category-based quizzes, incorrect-answer reviews, and JLPT practice questions |
| **Records** | Learning calendar and quiz and stage-learning history |

On the first launch, users can take a **20-question Japanese placement test** to determine their recommended starting level.

Users can then study content for their selected JLPT level through structured learning stages or browse the complete content list, followed by quizzes using the same learning data.

### Bundled Learning Data

| Category | N5 | N4 | N3 | N2 | N1 | Total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Vocabulary | 674 | 630 | 1,659 | 1,778 | 3,070 | **7,811** |
| Kanji | 84 | 169 | 387 | 398 | 1,345 | **2,383** |
| Grammar | 81 | 98 | 101 | 123 | 123 | **526** |
| **Total** | **839** | **897** | **2,147** | **2,299** | **4,538** | **10,720** |

---

## Key Features

### JLPT Learning

- **Vocabulary (N1–N5)**
  - Browse vocabulary by JLPT level.
  - View written forms, readings, meanings, and example sentences.
  - Search by word, reading, or meaning.

- **Kanji (N1–N5)**
  - Explore kanji with on'yomi, kun'yomi, meanings, stroke counts, and related vocabulary.
  - Search by character, meaning, or reading.

- **Grammar (N1–N5)**
  - Study grammar patterns, meanings, connection forms, example sentences, and additional notes.
  - Search by grammar pattern, meaning, reading, connection form, romaji, or notes.

- **Stage-based Learning**
  - Study vocabulary and kanji in groups of 20 items.
  - Study grammar in groups of 10 items.
  - Use flashcards to review each stage.
  - Completed stages are saved as learning progress.

- **Full Content List**
  - Browse all items for the selected JLPT level in one list.
  - Navigate between adjacent items from the detail screen.

### Japanese Placement Test

The app offers a **Japanese Placement Test** on the first launch.

- 20 questions in total.
- 2 vocabulary and 2 grammar questions for each JLPT level from N5 to N1.
- Recommends a learning level based on accuracy at each level.
- Users can start with the recommended level or manually select another level.
- The test can also be skipped.

### Quizzes

All quizzes use a four-choice multiple-choice format.

| Setting | Options |
| --- | --- |
| Question Count | 10, 20, 30, 50, 100, Unlimited |
| JLPT Range | Individual Level or All Levels |
| Time Limit | 5 or 10 seconds |
| Additional Options | Haptic Feedback, Consecutive Correct Answer Effects |

**Available Quiz Types**

- **Vocabulary Quiz**
  - Meaning recognition
  - Reading recognition
  - Word selection based on meaning
  - Example sentence fill-in-the-blank

- **Kanji Quiz**
  - Meaning recognition
  - On'yomi / Kun'yomi questions

- **Grammar Quiz**
  - Grammar pattern to meaning
  - Meaning to grammar pattern
  - Example sentence fill-in-the-blank

- **Incorrect Answer Review**
  - Retry incorrectly answered questions from vocabulary, kanji, and grammar quizzes.
  - Correctly answered questions are automatically removed from the review list.

- **Mixed Stage Quiz**
  - Combines kanji, vocabulary, and grammar questions from the same learning stage.
  - Uses the same stage sizes as flashcard learning.

- **JLPT Practice Questions**
  - 30 questions each for N1 and N2.
  - Covers kanji readings, contextual vocabulary, similar meanings, correct word usage, grammar, and sentence ordering.

> **Note:** Incorrect answers from Daily Word, Mixed Stage Quizzes, JLPT Practice Questions, and the Placement Test are not added to the incorrect answer review list.

### Favorites

- Bookmark vocabulary, kanji, and grammar using the star button.
- Revisit saved items by category through the Favorites section on the Home tab.

### Learning Records

The Records tab provides:

- Monthly learning calendar.
- Number of study days in the current month.
- Longest consecutive study streak.
- Question-level correct and incorrect answer history for vocabulary, kanji, and grammar quizzes.
- Daily Word learning history.
- Stage-based flashcard completion history.

Completing a stage-based flashcard session also counts as a study day.

### Daily Learning

- **Daily Word**
  - Opens a meaning-based quiz from the Home tab.
  - JLPT level selection: All or N1–N5.
  - Question count: 5, 10, 20, or 30.
  - Available once per day.
  - Displays the number of correct answers on the Home screen.

- **Daily Grammar**
  - Selects one grammar item per day based on the date.
  - Uses the JLPT level configured in Settings.
  - Opens the selected grammar item's detail screen.

### Lock Screen Widget

DailyNihongo provides a WidgetKit Lock Screen widget called **Daily Japanese**.

- Supports the rectangular accessory widget (`accessoryRectangular`).
- Displays either vocabulary or kanji.
- Vocabulary: Written form, reading, and meaning.
- Kanji: Character, on'yomi / kun'yomi, and meaning.
- JLPT level selection.
- Content type selection (Vocabulary / Kanji).
- Refresh intervals: 15, 20, 25, 30, 45, or 60 minutes.
- Default refresh interval: 30 minutes.
- Tapping the widget opens the corresponding vocabulary or kanji detail screen in the Learning tab.

### Study Reminders and Appearance

- **Study Reminders**
  - Recurring daily local notifications.
  - Customizable reminder time.
  - Default reminder time: 9:00 AM.

- **Appearance**
  - System
  - Light
  - Dark

- **Data Management**
  - Reset learning records.
  - Reset incorrect answers.
  - Reset favorites.
  - Reset Daily Word progress.
  - Reset all user data.
  - Bundled learning JSON files are preserved when user data is reset.

---

## Tech Stack

| Category | Technology |
| --- | --- |
| Language | Swift 5 |
| UI Framework | SwiftUI |
| Architecture | Feature-based MVVM |
| Development Environment | Xcode 26.2 |
| Deployment Target | iOS 18.6+ |
| Platform | iPhone |
| Learning Data | Local JSON |
| User Data Storage | UserDefaults |
| Widget Settings | App Group UserDefaults |
| Widgets | WidgetKit |
| Notifications | UserNotifications |
| Version Control | Git / GitHub |

The project has **no external Swift Package dependencies**.

**Current Version:** `1.2.1`

---

## Project Structure

```text
DailyNihongo/
├── DailyNihongo.xcodeproj
├── DailyNihongo/
│   ├── App/
│   ├── Core/
│   │   ├── Components/
│   │   ├── Services/
│   │   ├── Theme/
│   │   └── Utilities/
│   ├── Data/
│   │   ├── Models/
│   │   └── Stores/
│   ├── Features/
│   │   ├── Home/
│   │   ├── Learning/
│   │   ├── Vocabulary/
│   │   ├── Kanji/
│   │   ├── Grammar/
│   │   ├── Quiz/
│   │   ├── Placement/
│   │   ├── DailyWord/
│   │   ├── Favorites/
│   │   ├── StudyRecord/
│   │   └── Settings/
│   ├── Resources/
│   └── Shared/
└── DailyNihongoWidget/
```

## Getting Started

### Requirements

- Xcode 26.2 or later
- iOS 18.6 or later
- iPhone Simulator or physical iPhone

---

## Contact

If you encounter any issues while using the app, feel free to contact us.

- **Email:** dailynihongo2026@gmail.com

When reporting an issue, please include your device model, iOS version, and app version to help us investigate more efficiently.
