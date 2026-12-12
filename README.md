# 212 English School: student portal

A student portal and a kids' games area for a small English school in Saitama, Japan. Built and run by one person (the school's teacher) on WordPress with custom PHP, JavaScript and CSV content. Students use it for homework, tests and practice, every day. The portal and the games are available in English and Japanese.

Live site: https://212english.com (the student pages need a login)

## What is in it

**Student portal** (`portal/`)
- Dashboard that shows where the student is and what to do next
- Homework split into practice parts, quizzes and tests, with a grades page
- Spelling, phonics, speaking, idioms, opposites and video sentence practice
- Mistakes are saved, so a student can retry the questions they got wrong
- Profile page, three colour themes, English and Japanese on every page
- A "Report a problem" button, plus automatic reports of JavaScript errors (emailed to the teacher, limited to one email per hour per error)

**Kids area** (`kids/`)
- Separate parent login, one profile per child
- About 70 word games from a single JSON file (memory, crossword, word search, missing letters, freeze dance, sorting and more), with voices and music
- Printable worksheets for grown-ups

**Teacher side** (`wp-content/mu-plugins/`)
- Student results page in wp-admin: progress, scores, wrong-answer history and "Last active"
- Homework admin and a kids teacher page

## How it works

- `wp-content/mu-plugins/212-progress.php` holds the shared rules: which questions exist, how far each student is, and what is unlocked. The next chapter opens when the student has finished 70% of the current chapter's questions. Once unlocked, a chapter stays unlocked.
- Pages load WordPress (`wp-load.php`) and check that the user is logged in with the `student` role (`portal/inc/auth.php`). Student pages are never cached.
- Questions live in CSV files (`portal/homework-content.csv` has about 1,900 questions in two levels). New questions and chapters appear in the portal and in the teacher results page without code changes.
- Per-student data is saved as WordPress user meta.
- All visible text goes through one translation table (`portal/inc/i18n.php`).

## Where the code I wrote is

| Folder or file | What it is |
|---|---|
| `portal/` | Student pages, shared PHP in `inc/`, browser code in `components/` |
| `kids/` | Kids area: pages, `games.json`, game engine (`game.js`) |
| `wp-content/mu-plugins/212-*.php` | Roles, progress rules, teacher results, kids, problem reports |
| `portal/*.csv` | Question content |

Everything else is WordPress itself, its themes and plugins (Elementor, Polylang, LiteSpeed Cache). `wp-config.php` and uploaded media are not in this repository.

## Privacy

No student data is in this repository. Names, scores and progress stay on the live site's database. Screenshots used elsewhere use a demo account.

## Built with

PHP, WordPress (roles, user meta, nonces), JavaScript, CSS, CSV and JSON content, Hostinger hosting.
