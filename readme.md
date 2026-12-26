# Higher or Lower

Guess which celebrity has more Instagram followers. Two names are shown with their professions and follower counts; guess higher or lower, and the run ends on the first wrong answer.

```bash
python3 main.py
```

| File | Role |
| --- | --- |
| `main.py` | the game loop, scoring and the guess prompts |
| `Data.py` | the celebrity list: name, profession, residence, follower count |
| `art.py` | the ASCII logo and the versus banner |

Standard library only. Follower counts are stored as display strings such as `396M`, so the comparison reads the number out of the string.
