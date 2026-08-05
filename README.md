# Cybersecurity Awareness WPF App

A C# desktop application that helps beginners practise safer online behaviour through an interactive chatbot, a knowledge quiz, security-task reminders, and an activity log.

## What it demonstrates

- Multi-page WPF interface built with C# and XAML
- Event-driven desktop application development
- Cybersecurity education presented through guided interactions
- Quiz state, scoring, and immediate feedback
- Reminder creation and activity tracking
- Separation of interface elements from application logic

## Features

### Cybersecurity chatbot

Users can ask about passwords, phishing, malware, VPNs, safe browsing, and social engineering.

### Knowledge quiz

A ten-question quiz combines multiple-choice and true-or-false questions, provides immediate feedback, and tracks the user's score.

### Security reminders

Users can record security-related tasks and schedule reminders for later review.

### Activity log

The application records important interactions so users can review their recent learning activities.

## Technology

- C#
- WPF
- XAML
- .NET for Windows

## Run locally

1. Clone the repository.

```bash
git clone https://github.com/Khayaguzu/chatbot_wpf.git
cd chatbot_wpf
```

2. Open the solution in Visual Studio on Windows.
3. Restore any required packages.
4. Build the solution and run the application.

The exact supported .NET version is defined by the project file in the repository.

## Recruiter walkthrough

1. Start the application and enter a name.
2. Ask the chatbot a cybersecurity question.
3. Complete several quiz questions and review the feedback.
4. Add a reminder.
5. Open the activity view to inspect the recorded actions.

## Roadmap

- Refactor the application toward a complete MVVM architecture
- Persist reminders and activity history between sessions
- Add automated tests for quiz scoring and message handling
- Improve accessibility and keyboard navigation
- Add screenshots and a demonstration video

## Purpose

This project was created for educational use and portfolio demonstration. It is not a substitute for professional security advice.
