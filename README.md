\# Quote Generator with History



A full-stack Quote Generator web application built using Python Flask, SQLite, HTML, CSS and JavaScript. Users can fetch random inspirational and programming-related quotes, view the author and maintain a history of the latest 10 unique quotes.



!\[Screenshot](screenshot.png)



\## Built with



\- Python

\- Flask

\- SQLite

\- HTML

\- CSS

\- JavaScript (Fetch API)

\- Requests



\## Run it on your computer



Requirements: Python 3.10 or newer.



\### Windows (PowerShell)



```powershell

python -m venv .venv

.venv\\Scripts\\python -m pip install -r requirements.txt

.venv\\Scripts\\python app.py

```



Open http://127.0.0.1:5000



\## API



| Method | Path | What it does |

|---|---|---|

| GET | `/api/quote` | Fetches a new quote, saves it and returns it with history |

| GET | `/api/history` | Returns the latest 10 saved unique quotes |

| GET | `https://dummyjson.com/quotes/random` | External API providing random quotes |



The application calls the external API through the Flask server. It uses a 5-second timeout and handles API errors gracefully.



\## How I tested it



| Test | Result |

|---|---|

| Normal API – 5 clicks | Passed |

| API failure – `--fail 1` | Passed |

| Slow API – `--slow 8` | Passed |

| Repeating quotes – `--repeat` | Passed – no duplicate entries |

| Broken JSON – `--bad-json` | Passed |

| Restart Flask application | Passed – history preserved |

| History limit – 15 clicks | Passed – latest 10 displayed |



\## Project structure



```text

starter/

│

├── app.py

├── requirements.txt

├── README.md

├── quotes.db

│

└── static/

&#x20;   ├── index.html

&#x20;   ├── app.js

&#x20;   └── style.css

```



\## What I learned



\- Building a full-stack web application using Flask.

\- Connecting a Python backend to an external API.

\- Using JavaScript Fetch API to communicate with Flask.

\- Handling API failures, invalid JSON and timeouts.

\- Saving data using SQLite.

\- Preventing duplicate records using UNIQUE constraints and INSERT OR IGNORE.

\- Maintaining persistent data and limiting history records.



\## Credits



\- DummyJSON Quotes API: https://dummyjson.com/docs/quotes

\- Python Requests documentation: https://requests.readthedocs.io/

\- VirtualWorks Full Stack Development Internship – Task 4 starter project.



