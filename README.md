# AI System Design: Architect a ChatGPT-Scale Application

Class materials for the course by Sujal Singh. Everything here runs in your browser and costs ₹0.

## Set up in 3 clicks

**1. Open the labs**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/sujalprakash64-pixel/ai-system-design-course/blob/main/notebooks/AI-System-Design-Labs.ipynb)

Sign in with any Google account. Press ▶ on the pre-flight cell. If Colab shows a warning about GitHub, press **Run anyway**.

**2. Get the Capacity Sheet**

Open [the Sheet](sheet/ChatGPT-Scale-Capacity-Sheet.xlsx) and press the download button. Then upload it to your Google Drive and open it with Google Sheets. It also works in Excel.

**3. Choose your model**

Leave `MOCK_MODE` on. A free practice model runs inside the notebook, so you need no key and no payment.

When the green line says **READY FOR COURSE**, you are done.

## What to use in each lesson

| Lesson | Use this | Then fill |
|---|---|---|
| M0 Setup | Pre-flight cell | App name, at the top of the Spec |
| M1 Naive app | Lab 1A | Spec section 1 |
| M2 LLM vs API | Lab 1B | Spec section 2 |
| M3 Prefill and decode | Lab 1C | Spec section 3 |
| M4 KV cache | Sheet, tab KV cache M4 | Spec section 4 |
| M5 Serving | Sheet, tab Serving M5 | Spec section 5 |
| M6 Backend | Lab 2 | Spec section 6 |
| M7 Cost | Labs 3A and 3B, then Sheet, tab Cost M7 | Spec section 7 |
| M8 Capstone | Sheet, tab Capacity M8 | Spec section 8 and your board |

## Files

| File | What it is |
|---|---|
| [notebooks/AI-System-Design-Labs.ipynb](notebooks/AI-System-Design-Labs.ipynb) | All labs in one notebook |
| [sheet/ChatGPT-Scale-Capacity-Sheet.xlsx](sheet/ChatGPT-Scale-Capacity-Sheet.xlsx) | GPU, memory and cost calculator |
| [spec/ARCHITECTURE-SPEC.md](spec/ARCHITECTURE-SPEC.md) | Your portfolio project. Fill one section after each lesson |
| [spec/HOW-TO-PUBLISH.md](spec/HOW-TO-PUBLISH.md) | Export your board and put the project on your GitHub |
| [boards/Master-6-Zones-Student.excalidraw](boards/Master-6-Zones-Student.excalidraw) | The final board, ready to copy and change |

## Use a real model (optional)

1. Get a free key from [Google AI Studio](https://aistudio.google.com/apikey) or [Groq](https://console.groq.com/keys).
2. In the pre-flight cell, turn `MOCK_MODE` off and choose your provider.
3. Press ▶ and paste the key when asked. It stays hidden and is not saved in the notebook.

To avoid pasting it every time, open the key icon on the left side of Colab and save it as `GEMINI_API_KEY` or `GROQ_API_KEY`.

- Never write your key inside a cell, a file or a screenshot. Anyone who sees it can use it.
- Free plans have daily limits. If you reach one, the practice model takes over and the lab continues.
- On the free Gemini plan, Google can use your prompts to improve its products. Never paste private or work data.

## If something goes wrong

| You see | Do this |
|---|---|
| `RUN_THE_PREFLIGHT_CELL_FIRST is not defined` | Run the pre-flight cell, then run the lab again |
| "The key was not accepted" | Copy the key again without spaces, then run the pre-flight cell |
| "You reached the free limit" | Wait one minute, or turn `MOCK_MODE` on |
| Your changes disappeared | Use **File → Save a copy in Drive** before you edit |
| Your numbers are different from the video | Normal with a real key. Turn `MOCK_MODE` on to match the video |
