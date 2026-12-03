# NQAT CYBER - GITHUB CTF

Welcome to the GitHub Capture The Flag challenge!

Complete all three challenges and earn 100 points.

---

## CHALLENGE 1: FIND THE README FLAG

Difficulty: EASY

Points: 20

Mission:
Find the hidden flag inside the repository.

Hint:
Investigate the challenge-1 folder.

---

## CHALLENGE 2: FORGOTTEN BRANCH

Difficulty: MEDIUM

Points: 30

Mission:
A developer created a hidden branch containing a secret.

Hint:
Investigate Git branches.

Commands:
```bash
git branch -a
git switch secret
ls
cat secret.txt
```

---

## CHALLENGE 3: THE FORGOTTEN SECRET

Difficulty: HARD

Points: 50

Mission:
A developer created a file containing a secret and then deleted it.

Can you recover it using Git history?

Hints:
```bash
git log --all --oneline
git log --all -- password.txt
git show COMMIT_ID:password.txt
```

---

## SCOREBOARD

| Challenge | Difficulty | Points |
|---|---|---:|
| Challenge 1 | Easy | 20 |
| Challenge 2 | Medium | 30 |
| Challenge 3 | Hard | 50 |
| TOTAL | | 100 |

---

Created by NQAT CYBER

Good luck, hackers!
