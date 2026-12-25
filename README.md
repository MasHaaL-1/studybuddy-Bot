# StudyBuddy

A study assistant that ranks tasks with explainable rules, recommends focus timers, and rewards progress. It works on Telegram and on a website.

**Plan it. Focus it. Earn it.**

- Website: https://rainbow-lolly-d82f81.netlify.app
- Telegram: https://t.me/Studybuddy_APU_Bot

![Front page](screenshots/01-front-page.png)

## Chatbot features
- Ranks tasks as Urgent, Important or Later and names the rule used
- Timer plans by energy: 25/5, 45/15, 50/10
- Panic mode, mood check-in, flashcards, and a 3-question quiz with bonus coins
- Coins and levels (Beginner, Scholar, Master)
- Edit tasks by chat: mark done, delete, change a deadline
- Exam countdown with a daily study target
- Session summary, music mood links, productivity tips
- Telegram commands: /plan /panic /flashcards /quiz /music /summary /countdown /timer

![Ranked tasks](screenshots/02-ranked-tasks.png)
![Panic mode](screenshots/03-panic-mode.png)

## Website features
- Search bar and one-click buttons that open the chat and send the request
- Focus timer (25/5, 45/15, 50/10, 90/20, custom) that tells the chat when a round ends
- Progress dashboard: rounds, minutes, coins, day streak, level bar
- Task board that sorts tasks into Urgent, Important and Later, with tick boxes
- Exam countdown with an "Add to calendar" file
- Study from your notes: drop a text or PDF file, or paste text, and get fill-in-the-blank flashcards
- Seven focus sounds generated in the browser: rain, fireplace, soft piano, wind, jazz, lo-fi beats, night crickets

![Focus timer](screenshots/04-focus-timer.png)
![Task board and countdown](screenshots/05-task-board-and-countdown.png)
![Notes to flashcards](screenshots/06-notes-to-flashcards.png)
![Telegram](screenshots/07-telegram.png)

## How it works
- **Chatbot:** built on Botpress. Knowledge is stored as frames (task, student, flashcard) and IF-THEN rules. The language model reads messy text; the rules decide. See [rules.md](rules.md).
- **Website:** plain HTML, CSS and JavaScript in `index.html`. Sounds use the Web Audio API. Tasks and exams are saved in the user's own browser.
- **Telegram bot:** created with BotFather and connected through Botpress.

The chatbot itself is configured inside Botpress, so it is not part of this repository. The rules document describes its logic.

## Limits
- The bot cannot send reminders by itself, so the website offers an "Add to calendar" file.
- Memory lasts one conversation. The website and Telegram do not share data.
- No photo or video generation.
- The language model is provided by Botpress and can occasionally slip on conflicting inputs.
- The chat runs on a free plan with a limited number of conversations, so it may stop replying when the limit is reached. The rest of the website keeps working.

## Team
Mashaal, Behruzbek, Shukhrant, Mukhtar. Course project for Introduction to Artificial Intelligence.

## Run it
Open `index.html` in a browser. An internet connection is needed for the chat and the fonts.
