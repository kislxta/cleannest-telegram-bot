# CleanNest — Telegram bot for cleaning requests · case study

**Site:** https://kislxta.github.io/cleannest-telegram-bot/ (English · Українська · Русский)

A portfolio case study of a Telegram bot for a cleaning company. The client answers a 9-step quiz and sees an approximate price; the request lands in the managers' group as a card; one manager takes it in one tap, talks to the client through the bot and changes the status; every request is copied to Google Sheets for the owner.

CleanNest, its clients and requests are fictional.

## What is in this repository

Only the static case page (HTML, CSS, a few lines of JS, images and the demo videos) and the privacy policy page:

- `en/`, `uk/`, `ru/` — the case study in three languages
- `privacy/` — the CleanNest privacy policy in three languages
- `assets/` — styles, script, icon and media

## Stack of the bot

Python 3.12 · aiogram 3 · SQLite (aiosqlite) · APScheduler · Google Sheets API (gspread) · phonenumbers · pytest · Telegram Bot API
