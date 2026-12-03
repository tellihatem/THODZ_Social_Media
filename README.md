<p align="center">
  <img src="assets/showcase/cover.png" alt="THODZ Social: posts, follows, likes, comments and private chat" width="100%">
</p>

<h1 align="center">THODZ Social</h1>

<p align="center">
  A social network written in plain PHP: a news feed with photos, links and PDFs, profiles with avatars and cover photos, follows, likes, threaded comments, and private chat with images and voice notes.<br>
  Runs locally with Docker on MariaDB, and on PostgreSQL in production.
</p>

<p align="center">
  <img alt="PHP 8.2" src="https://img.shields.io/badge/PHP_8.2-777BB4?logo=php&logoColor=white">
  <img alt="MariaDB" src="https://img.shields.io/badge/MariaDB-003545?logo=mariadb&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/Vanilla_JS-F7DF1E?logo=javascript&logoColor=black">
  <img alt="PHPMailer" src="https://img.shields.io/badge/PHPMailer-555">
  <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
</p>

---

## Overview

THODZ Social is a complete social network without a framework: PHP 8 with PDO for the server, vanilla JavaScript and CSS for the interface, and a small MVC-style split between `models/`, `controler/`, AJAX endpoints in `api/` and page templates.

The same code runs on MariaDB/MySQL (the local Docker setup) and PostgreSQL (the production deployment on Koyeb). The driver is picked from the environment and the few SQL differences are handled in the models.

## Key features

- **Accounts**: sign-up with email verification, log-in, password reset by email (Gmail SMTP through PHPMailer). Passwords are hashed with bcrypt, and legacy hashes are upgraded on the next log-in.
- **News feed**: text posts with photos or PDF attachments, links turned into clickable links, likes with a list of who liked, threaded comments with images, editing and deleting your own posts.
- **Profiles**: avatar and cover photo uploads, an about section, your posts, and settings to change your name, email and bio.
- **Followers and following** lists, with follow-back and message shortcuts, plus friend-of-friend suggestions on the feed.
- **Private chat**: conversation list with last-message previews and online status, messages with images and recorded voice notes, unread counts and read receipts, live updates by polling, and rate limiting.
- **Search** across people.
- **Security**: prepared statements throughout, upload validation by file type and size, random upload filenames, session hardening, and the user ID always taken from the session, never from the client.

## Visual showcase

> The screens use mock data created through the app's own AJAX endpoints: 10 members logged in, uploaded avatars and cover photos, published 13 posts (photos, a PDF and a link), followed each other, liked posts, wrote 12 comments and exchanged chat messages. The images and the PDF were generated for the demo.

### Walkthrough videos

| Desktop (1280×800) | Mobile (390×844) |
| :---: | :---: |
| [▶ Desktop walkthrough (29s)](assets/showcase/demo-desktop.mp4) | [▶ Mobile walkthrough (29s)](assets/showcase/demo-mobile.mp4) |
| Feed → open comments → like a post → scroll the feed → my profile → a friend's profile → followers → chat | Same flow on a phone |

### Screens

| Screen | Desktop (1440×900) | Mobile (390×844) |
| --- | :---: | :---: |
| **Log in** | <img src="assets/showcase/desktop-login.png" width="480"> | <img src="assets/showcase/mobile-login.png" width="180"> |
| **Sign up** | <img src="assets/showcase/desktop-signup.png" width="480"> | <img src="assets/showcase/mobile-signup.png" width="180"> |
| **Forgotten password** | <img src="assets/showcase/desktop-forgot-password.png" width="480"> | <img src="assets/showcase/mobile-forgot-password.png" width="180"> |
| **News feed** | <img src="assets/showcase/desktop-feed.png" width="480"> | <img src="assets/showcase/mobile-feed.png" width="180"> |
| **Post with a PDF** | <img src="assets/showcase/desktop-post-pdf.png" width="480"> | <img src="assets/showcase/mobile-post-pdf.png" width="180"> |
| **Post with a link and photo** | <img src="assets/showcase/desktop-post-link.png" width="480"> | <img src="assets/showcase/mobile-post-link.png" width="180"> |
| **My profile** | <img src="assets/showcase/desktop-profile.png" width="480"> | <img src="assets/showcase/mobile-profile.png" width="180"> |
| **A friend's profile** | <img src="assets/showcase/desktop-profile-other.png" width="480"> | <img src="assets/showcase/mobile-profile-other.png" width="180"> |
| **About** | <img src="assets/showcase/desktop-profile-about.png" width="480"> | <img src="assets/showcase/mobile-profile-about.png" width="180"> |
| **Settings** | <img src="assets/showcase/desktop-settings.png" width="480"> | <img src="assets/showcase/mobile-settings.png" width="180"> |
| **Followers** | <img src="assets/showcase/desktop-followers.png" width="480"> | <img src="assets/showcase/mobile-followers.png" width="180"> |
| **Following** | <img src="assets/showcase/desktop-following.png" width="480"> | <img src="assets/showcase/mobile-following.png" width="180"> |
| **Chats** | <img src="assets/showcase/desktop-chat.png" width="480"> | <img src="assets/showcase/mobile-chat.png" width="180"> |
| **Conversation** | <img src="assets/showcase/desktop-chat-conversation.png" width="480"> | <img src="assets/showcase/mobile-chat-conversation.png" width="180"> |

<details>
<summary><b>Full-page captures (desktop)</b></summary>

[Feed](assets/showcase/desktop-feed-full.png) ·
[My profile](assets/showcase/desktop-profile-full.png) ·
[A friend's profile](assets/showcase/desktop-profile-other-full.png) ·
[About](assets/showcase/desktop-profile-about-full.png) ·
[Settings](assets/showcase/desktop-settings-full.png) ·
[Followers](assets/showcase/desktop-followers-full.png) ·
[Following](assets/showcase/desktop-following-full.png)

</details>

## Tech stack

| Layer | Choice |
| --- | --- |
| Server | PHP 8.2 on Apache, PDO, MVC-style `models/` and `controler/`, AJAX endpoints in `api/` |
| Database | MariaDB 10.4 / MySQL locally (`thodz.sql`), PostgreSQL in production (`thodz_postgres.sql`) |
| Front end | Vanilla JavaScript, CSS (`Styles/`), Font Awesome |
| Email | PHPMailer over Gmail SMTP |
| Images | GD for upload processing |
| Deployment | Docker (PHP-Apache image with GD, `pdo_mysql`, `pdo_pgsql`); Koyeb with PostgreSQL |

## Getting started

### Docker (recommended)

Requires Docker with Compose.

```bash
git clone https://github.com/tellihatem/THODZ_Social_Media.git
cd THODZ_Social_Media
touch .env                 # add SMTP_USER / SMTP_PASS here to send real emails
docker compose up --build
```

Open <http://localhost:8080>. Compose starts MariaDB and imports `thodz.sql` on the first run. The project folder is mounted into the container for live editing, and uploads are kept in the `uploads` volume.

The dump includes three demo accounts (`user1@example.com`, `user2@example.com`, `user3@example.com`, password `1234`). Their old profile photos aren't in the repository, so upload new ones from the profile page. New accounts need the confirmation email, so set the SMTP variables before signing up.

```bash
docker compose down        # stop (database and uploads are kept)
docker compose down -v     # stop and delete the database and uploads
```

### Without Docker

1. PHP 8.1+ with `pdo_mysql` (or `pdo_pgsql`) and `gd`, and MySQL 5.7+ / MariaDB, or PostgreSQL.
2. Create a database and import the schema: `mysql -u <user> -p THODZ < thodz.sql`, or `psql < thodz_postgres.sql`.
3. Set the environment variables below.
4. Serve the repository root with Apache (`mod_rewrite` on, `AllowOverride All`) and make `uploads/` writable by the web server.

### Environment variables

| Variable | Description |
| --- | --- |
| `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS` | MySQL/MariaDB connection (Docker defaults: `db`, `THODZ`, `root`, empty) |
| `DATABASE_URL` or `DATABASE_HOST` / `_NAME` / `_USER` / `_PASSWORD` / `_PORT` | PostgreSQL connection; setting `DATABASE_URL` switches the driver to `pgsql` |
| `DATABASE_DRIVER` | Force `mysql` or `pgsql` |
| `BASE_URL` | Public URL, used in email links (auto-detected otherwise) |
| `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM` | Gmail address, app password and sender for verification and reset emails |

Never commit real credentials; `.env` is git-ignored.

## Project structure

```text
├── api/
│   ├── ajax.php          # Sign-up, log-in, posts, uploads, likes and follows, comments, settings, chat
│   └── process.php       # Feed, comments, likes list, chat lists and search fragments
├── controler/            # Sign-up, log-in and image controllers
├── models/               # Database, User, Post, Chat, Security, Settings, verification
├── templates/            # Post and comment cards
├── Js/, Styles/          # Front-end scripts and styles
├── home.php              # News feed
├── profile.php           # Profiles, about and settings
├── followers.php, following.php
├── chat.php              # Conversations
├── login.php, signup.php, forget.php, reset-password.php, verify.php
├── thodz.sql             # MariaDB/MySQL schema and demo data
├── thodz_postgres.sql    # PostgreSQL schema
├── Dockerfile, docker-compose.yml
└── assets/showcase/      # Screenshots, videos and cover for this README
```

---

<p align="center">Built by <a href="https://thodz.com">THODZ SOLUTIONS</a></p>
