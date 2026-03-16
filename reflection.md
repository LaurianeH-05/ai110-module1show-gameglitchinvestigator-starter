# 💭 Reflection: Game Glitch Investigator

Answer each question in 3 to 5 sentences. Be specific and honest about what actually happened while you worked. This is about your process, not trying to sound perfect.

## 1. What was broken when you started?

- What did the game look like the first time you ran it?
- List at least two concrete bugs you noticed at the start  
  (for example: "the hints were backwards").
  The hints were backward instead of hinting users to go higher it does the opposite, vice versa. The range displayed is different from the range of the level, for example easy is supposed to have a smaller range but that is not what is displayed. Even after clicking the restart game button the game still displays the 'out of attempts message' until I refresh the page.

---

## 2. How did you use AI as a teammate?

- Which AI tools did you use on this project (for example: ChatGPT, Gemini, Copilot)?
- Give one example of an AI suggestion that was correct (including what the AI suggested and how you verified the result).
- Give one example of an AI suggestion that was incorrect or misleading (including what the AI suggested and how you verified the result).

I first started with Copilot and while fixing the code logic, though it wasn't neccessarily wrong, it overcomplicated the code needed to fix the bug I gave it. I ran out of tokens so I switched to Claude and it did a much better job at implementing the changes. When it generates the fixes I go over it and see if I could have come up with a simple solution and fix I can I alter the code slight for the sake of simplicity. After the changes have been implemented, I run the app and test the features, ensuring they work appropriatly.
While refractoring the get_range_for_difficulty function from app.py to logic_utils.py, Claude kept saying it had done it but I could not see it, so I manually did it myself.
---

## 3. Debugging and testing your fixes

- How did you decide whether a bug was really fixed?
- Describe at least one test you ran (manual or using pytest)  
  and what it showed you about your code.
- Did AI help you design or understand any tests? How?

To decide whether a bug was fixed, I ran the game and replayed it in a similar way I had when I noticed the bug. By running a few tests I then observe whether the fix had been implemented. One of my fixes involved the logic behind the hints. Once I was done implementing a code I thought would fix the issue, I had Claude geenrate tests relating to the issue and ran those tests to see whether they passed as expected. AI did help me understand the tests' syntax as that was something I had gotten rusty on.

---

## 4. What did you learn about Streamlit and state?

- How would you explain Streamlit "reruns" and session state to a friend who has never used Streamlit?

---

## 5. Looking ahead: your developer habits

- What is one habit or strategy from this project that you want to reuse in future labs or projects?
  - This could be a testing habit, a prompting strategy, or a way you used Git.
- What is one thing you would do differently next time you work with AI on a coding task?
- In one or two sentences, describe how this project changed the way you think about AI generated code.
