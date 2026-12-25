# StudyBuddy rules

How StudyBuddy decides. The chatbot follows these rules from its written instructions; the website task board and countdown run the same rules as code.

## Frames (how knowledge is stored)
- **Task:** name, subject, days left, difficulty, priority, rule applied, status
- **Student:** name, energy, coins, level, sessions completed
- **Flashcard:** front, back, status (mastered or again)
- **Session:** timer plan, focus minutes, break minutes, finished

## Priority rules (IF-THEN)
| Rule | IF | THEN |
|---|---|---|
| 1 | Due in 2 days or less AND hard | Urgent |
| 2 | Due in 3 to 7 days, OR due in 2 days or less and not hard, OR due in more than 7 days and hard | Important |
| 3 | Due in more than 7 days AND not hard | Later |

## Timer rules
| Energy | Task | Plan |
|---|---|---|
| Low | any | 25/5 |
| Medium | any | 45/15 |
| High | hard | 50/10 |
| High | not hard | 45/15 |

The student's latest energy statement always wins.

## Exam countdown targets
| Days left | Daily target |
|---|---|
| 2 or less | 4 or more focus sessions |
| 3 to 7 | 2 to 3 focus sessions |
| More than 7 | 1 focus session |

## Rewards
- Finished session: +10 coins
- Flashcard "Got it": +2 coins
- Quiz with 2 or more correct answers: +5 bonus coins

## Levels
- Beginner: 0 to 99 coins
- Scholar: 100 to 299 coins
- Master: 300 coins and up

## Quiz answer key
Q1 = B, Q2 = A, Q3 = B. The bonus is only given when at least 2 answers match.

## Known limits
- In the chatbot the rules live in the agent's instructions and a language model follows them, so it can occasionally slip on conflicting inputs.
- On the website the same rules are code and always give the same answer.
