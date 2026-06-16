# Awesome Python Automation [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of Python tools, libraries, and resources for automating common developer tasks.

Focused on practical, actively-maintained tools you can drop into real projects. Contributions welcome.

## Contents

- [File & Filesystem](#file--filesystem)
- [Data Processing](#data-processing)
- [Web Scraping](#web-scraping)
- [Task Scheduling](#task-scheduling)
- [APIs & Networking](#apis--networking)
- [Browser Automation](#browser-automation)
- [PDF & Documents](#pdf--documents)
- [Email](#email)
- [CLI Tools](#cli-tools)
- [Testing Automation](#testing-automation)
- [Resources](#resources)

## File & Filesystem

- [watchdog](https://github.com/gorakhargosh/watchdog) — Cross-platform filesystem event monitoring.
- [pathlib](https://docs.python.org/3/library/pathlib.html) — Object-oriented filesystem paths (stdlib).
- [shutil](https://docs.python.org/3/library/shutil.html) — High-level file operations (stdlib).
- [send2trash](https://github.com/arsenetar/send2trash) — Cross-platform move-to-trash.

## Data Processing

- [pandas](https://github.com/pandas-dev/pandas) — Data analysis and manipulation.
- [polars](https://github.com/pola-rs/polars) — Fast DataFrame library (Rust-backed).
- [openpyxl](https://openpyxl.readthedocs.io/) — Read/write Excel 2010+ files.
- [csvkit](https://github.com/wireservice/csvkit) — Command-line CSV processing.

## Web Scraping

- [requests](https://github.com/psf/requests) — HTTP for humans.
- [httpx](https://github.com/encode/httpx) — Modern async-capable HTTP client.
- [beautifulsoup4](https://www.crummy.com/software/BeautifulSoup/) — HTML/XML parsing.
- [scrapy](https://github.com/scrapy/scrapy) — Full-featured scraping framework.
- [playwright](https://github.com/microsoft/playwright-python) — Browser automation that handles JS.

## Task Scheduling

- [schedule](https://github.com/dbader/schedule) — Python job scheduling for humans.
- [APScheduler](https://github.com/agronholm/apscheduler) — In-process task scheduler with cron-like triggers.
- [rq](https://github.com/rq/rq) — Simple Python job queue backed by Redis.

## APIs & Networking

- [requests-cache](https://github.com/requests-cache/requests-cache) — Transparent caching for requests.
- [tenacity](https://github.com/jd/tenacity) — General-purpose retry library.
- [python-dotenv](https://github.com/theskumar/python-dotenv) — Load .env files.

## Browser Automation

- [playwright-python](https://github.com/microsoft/playwright-python) — Modern cross-browser automation.
- [selenium](https://github.com/SeleniumHQ/selenium) — Classic browser automation.
- [pyppeteer](https://github.com/pyppeteer/pyppeteer) — Port of Puppeteer.

## PDF & Documents

- [PyPDF2](https://github.com/py-pdf/pypdf) — Pure-Python PDF library.
- [pdfplumber](https://github.com/jsvine/pdfplumber) — Better text and table extraction.
- [python-docx](https://github.com/python-openxml/python-docx) — Read/write Word .docx files.

## Email

- [smtplib](https://docs.python.org/3/library/smtplib.html) — SMTP client (stdlib).
- [yagmail](https://github.com/kootenpv/yagmail) — Gmail SMTP wrapper.
- [imap-tools](https://github.com/ikvk/imap_tools) — Work with IMAP mailboxes.

## CLI Tools

- [click](https://github.com/pallets/click) — Composable command-line framework.
- [typer](https://github.com/tiangolo/typer) — Click built on type hints.
- [rich](https://github.com/Textualize/rich) — Rich text and formatting in terminal.

## Testing Automation

- [pytest](https://github.com/pytest-dev/pytest) — The Python testing framework.
- [hypothesis](https://github.com/HypothesisWorks/hypothesis) — Property-based testing.
- [locust](https://github.com/locustio/locust) — Scalable user load testing.

## Resources

- [Full Stack Python — Automation](https://www.fullstackpython.com/automation.html)
- [Real Python — Automate the Boring Stuff archive](https://realpython.com/tutorials/automation/)
- [Python Automation Toolkit (preview)](https://github.com/Devtoolkit26/python-automation-toolkit-lite) — 3 free standalone scripts (bulk file renamer, CSV merger, API cacher).
- [Build a job board scraping agent](https://superhighway.walls.sh/guides/job-board-agent) — Python tutorial: search job boards, scrape full descriptions, research companies, and score fit against your profile with an LLM.

## Contributing

Pull requests welcome. Please:
- Link must be to an actively maintained project (commit within last 12 months).
- Include a one-line description focused on what the tool does.
- Keep categories focused — if a tool fits multiple, pick the best one.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the author has waived all copyright and related or neighboring rights to this work.
