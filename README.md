# 🎮 Game Glitch Investigator: The Impossible Guesser

## 🚨 The Situation

You asked an AI to build a simple "Number Guessing Game" using Streamlit.
It wrote the code, ran away, and now the game is unplayable. 

- You can't win.
- The hints lie to you.
- The secret number seems to have commitment issues.

## 🛠️ Setup

1. Install dependencies: `pip install -r requirements.txt`
2. Run the broken app: `python -m streamlit run app.py`

## 🕵️‍♂️ Your Mission

1. **Play the game.** Open the "Developer Debug Info" tab in the app to see the secret number. Try to win.
2. **Find the State Bug.** Why does the secret number change every time you click "Submit"? Ask ChatGPT: *"How do I keep a variable from resetting in Streamlit when I click a button?"*
3. **Fix the Logic.** The hints ("Higher/Lower") are wrong. Fix them.
4. **Refactor & Test.** - Move the logic into `logic_utils.py`.
   - Run `pytest` in your terminal.
   - Keep fixing until all tests pass!

## 📝 Document Your Experience

Game purpose: A number guessing game where the player picks a difficulty, then tries to guess a secret number within a certain number of attempts. The game should give correct hints (higher/lower) and keep the secret number consistent throughout the round.

Bugs I found:

Hints were backwards (said "Too high" when guess was lower).

The displayed range didn't match the actual secret range for the chosen difficulty.

The restart button didn't clear the "out of attempts" message properly.

The secret number kept changing every time you submitted a guess because it wasn't stored in session state.

Fixes I applied:

Fixed the hint logic in check_guess inside logic_utils.py.

Stored the secret number and game state in st.session_state so they persist across reruns.

Corrected the range display to reflect the actual difficulty range.

Refactored the range and hint functions into logic_utils.py and updated imports.

Added pytest cases to verify the hint logic and range behavior.

## 📸 Demo

- [ ] [Insert a screenshot of your fixed, winning game here]

## 🚀 Stretch Features

- [ ] [If you choose to complete Challenge 4, insert a screenshot of your Enhanced Game UI here]
