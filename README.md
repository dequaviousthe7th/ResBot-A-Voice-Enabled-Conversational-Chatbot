<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dequaviousthe7th/ResBot-Restaurant-Reservation-Chatbot/main/.github/readme/banner-dark.png">
    <img alt="ResBot: a restaurant reservation chatbot you can talk to." src="https://raw.githubusercontent.com/dequaviousthe7th/ResBot-Restaurant-Reservation-Chatbot/main/.github/readme/banner-light.png" width="100%">
  </picture>
</p>

<p align="center">
  <b>A conversational chatbot for restaurant staff, with voice input and output.</b>
</p>

<p align="center">
  <a href="https://github.com/dequaviousthe7th/ResBot-Restaurant-Reservation-Chatbot/actions/workflows/tests.yml"><img alt="Tests" src="https://github.com/dequaviousthe7th/ResBot-Restaurant-Reservation-Chatbot/actions/workflows/tests.yml/badge.svg"></a>
</p>

<p align="center">
  <a href="#run-it"><b>Run it</b></a> &nbsp;·&nbsp;
  <a href="#how-it-works"><b>How it works</b></a> &nbsp;·&nbsp;
  <a href="#tests"><b>Tests</b></a> &nbsp;·&nbsp;
  <a href="LICENSE"><b>MIT licence</b></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dequaviousthe7th/ResBot-Restaurant-Reservation-Chatbot/main/.github/readme/divider-dark.png">
    <img alt="" src="https://raw.githubusercontent.com/dequaviousthe7th/ResBot-Restaurant-Reservation-Chatbot/main/.github/readme/divider-light.png" width="100%">
  </picture>
</p>

> **Kept as submitted.** This is my Computer Science final year project at the University of Westminster, kept exactly as I submitted it in 2026. I haven't developed it since: it's a simple, working prototype. The only things added afterwards are this README, the licence and a check that runs its tests on GitHub. The README I submitted with it is in [docs/submitted-readme.txt](docs/submitted-readme.txt).

## Overview

My final year project at the University of Westminster. Staff manage table reservations by typing or speaking, and ResBot handles bookings, cancellations and availability checks through a guided conversation. It checks every answer as it goes, keeps to the restaurant's opening hours and capacity, and lets staff back out of any conversation at any point.

It's a single Python app with a desktop window, 62 unit tests, and no server or account to set up.

## What it does

| Feature | How it works |
| --- | --- |
| **Reservations** | Book, cancel, check availability and list every booking |
| **Plain language** | Understands "my name is Sara", "a table for four", "15 3 2027" and "7pm", not only exact formats |
| **Guided conversation** | Asks one question at a time and re-asks when an answer doesn't make sense |
| **Opening hours and capacity** | Refuses a time outside opening hours, and a booking that would go over the restaurant's capacity for that day |
| **Voice input** | Click the microphone, and the Google Speech API turns speech into text |
| **Voice output** | Replies are read aloud with pyttsx3, and can be muted at any time |
| **Setup screen** | The first run asks for the restaurant's name, opening hours and table layout, and Settings changes them later |
| **Tests** | 62 unit tests, all passing |

## A conversation

```text
You:     book a table
ResBot:  Sure, I can help you book a table at <your restaurant>.
         What name should I put the reservation under?
You:     my name is sara khoury
ResBot:  Thanks Sara Khoury! How many people will be dining?
You:     four
ResBot:  Party of 4. What date? (DD/MM/YYYY)
You:     15 3 2027
ResBot:  And what time? We're open 11:00 to 22:00
You:     at 7pm
ResBot:  Booking confirmed!
         Reference: #1004
         Name: Sara Khoury
         Guests: 4
         Date: 15/03/2027
         Time: 19:00
         Please save your reference number!
```

## How it works

- **Intents:** a message is matched to one of five intents (book, cancel, check, view and help) by its keywords, so "reserve", "table for" and "reservation" all start a booking.
- **A state machine:** each conversation moves through explicit states (name, guests, date, time), so ResBot always knows what it asked last. Typing `help` mid-booking shows the commands without losing your place, and asking to book again mid-booking asks whether to start over.
- **Cleaning the answers:** names lose phrases like "my name is" or "please" and are title-cased. Numbers can be digits or words. Dates are accepted in several shapes and refused if they've passed. Times work in 12 or 24-hour form, with or without "at".
- **Rules from the setup:** opening hours, capacity and tables come from `config.json`, written by the setup screen, so the same app works for any restaurant.
- **Storage:** reservations are saved to `reservations.json` after every change, with reference numbers that start at 1001.
- **Voice that never blocks:** listening and speaking run on their own threads, so the window stays responsive. If the voice libraries aren't installed, ResBot still runs, with text only.

## Built with

Python 3 · Tkinter · SpeechRecognition (Google Speech API) · pyttsx3 · unittest

## Run it

You need Python 3.

```bash
pip install -r requirements.txt
```

If PyAudio won't install on Windows, use:

```bash
pip install pipwin && pipwin install pyaudio
```

Then start it:

```bash
python chatbot.py
```

## Commands

Type a command, or use the quick buttons at the bottom of the window.

| Command | What it does |
| --- | --- |
| `book` | Start a new table reservation |
| `cancel` | Cancel a booking by its reference number |
| `check` | See how many bookings exist on a date |
| `view` | List all current reservations |
| `help` | Show the commands and opening hours |

During any conversation, type `cancel`, `quit` or `start over` to go back to the main menu.

## Tests

```bash
python -m unittest test_chatbot -v
```

GitHub runs them on every change, and each run's results are in [Actions](https://github.com/dequaviousthe7th/ResBot-Restaurant-Reservation-Chatbot/actions/workflows/tests.yml). 62 tests in nine groups: the reservation store, cleaning names, dates, times and numbers, understanding messages, and the booking, cancelling and checking conversations, including the edge cases (empty names, past dates, times outside opening hours and a full restaurant).

## Files

| File | What it holds |
| --- | --- |
| `chatbot.py` | The application: logic, interface and voice |
| `config.json` | Restaurant name, hours and tables |
| `reservations.json` | The reservation data, created on first run |
| `test_chatbot.py` | The unit tests |
| `docs/submitted-readme.txt` | The README as I submitted it |

## Licence

MIT, see [LICENSE](LICENSE).

---

<p align="center">
  <sub>Built by <a href="https://khaledjamal.dev"><b>Khaled Jamal</b></a>, known online as Dequavious.</sub>
</p>
