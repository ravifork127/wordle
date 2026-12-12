# Wordle

A single-player, Wordle-style word guessing game written in Python. The desktop version picks a random five-letter word and gives you six attempts to find it. It reveals tile feedback one letter at a time and plays a sound when you win or lose.

## Tech stack

| Technology | Role |
| --- | --- |
| Python 3.13 | Game rules, input validation, and random word selection |
| Pygame 2.6.1 | Desktop window, keyboard input, drawing, animation, and audio playback |
| `answers.txt`, PNGs, and MP3s | Local word list, graphics, and sound effects |

## Run locally

Install Python 3.13 and Git. Run the game from the repository root so it can find the word list, images, and sounds. Both versions initialize audio through Pygame, so the environment needs a working audio device or driver.

### Windows (PowerShell)

```powershell
git clone https://github.com/ravifork127/wordle.git
cd wordle
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install pygame==2.6.1
.\.venv\Scripts\python.exe final_wordle.py
```

### macOS and Linux

```bash
git clone https://github.com/ravifork127/wordle.git
cd wordle
python3.13 -m venv .venv
./.venv/bin/python -m pip install pygame==2.6.1
./.venv/bin/python final_wordle.py
```

To play the terminal version, replace `final_wordle.py` with `wordle.py` in the last command. The terminal version gives you five attempts and displays feedback as colored letters.

## How to play

Type a five-letter word, use **Backspace** to edit, and press **Enter** to submit. In the desktop version, invalid words and repeated guesses do not use an attempt.

| Tile | Meaning |
| --- | --- |
| Green | The letter is in the correct position. |
| Yellow | The letter appears elsewhere in the answer. |
| Gray | The letter is absent from the answer. |

Close and reopen the game to start a new round.
