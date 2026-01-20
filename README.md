DailyCode – Daily Coding Question App

This project is my submission for the GDG App Domain – Round 2.

DailyCode is a minimal mobile application designed to help students and beginners
build a consistent coding habit by solving exactly one curated coding question per day.
Tech Stack:
1.Flutter
2.Firebase Authentication
3.Firebase Firestore

Core Features:
1.Secure user authentication using Firebase Auth
2.One coding question unlocked per day for all users
3.Question locked after viewing
4.Answer submission required before solution reveal
5.Daily streak tracking
6.Difficulty & topic categorization
7.Simple analytics for consistency

App Flow:

Login → Home → Question → Submit → Solution → Analytics

Firestore Schema:
Questions:
{
  "title": "Two Sum",
  "difficulty": "Easy",
  "topic": "Arrays",
  "solution": "Use a hashmap"
}

Users:
{
  "currentStreak": 3,
  "lastAttemptDate": "2026-01-17"
}

Future Scope:
1.Offline caching
2.Push notifications
3.Bookmark questions
4.Codeforces API integration
