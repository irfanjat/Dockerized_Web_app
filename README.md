# Library Management System (Static Web App)

A small browser-based library manager built with plain HTML, CSS, and JavaScript. It lets you add, search, filter, and delete books, with data stored in the browser's `localStorage`.

## Overview

- Single-page static app (no backend).
- Book entries include title, author, and year.
- Search filters by title, author, or year.
- Year filter is generated from the saved books.
- Data persists in the same browser via `localStorage`.
- Dockerfile serves the site with Nginx.

## Architecture

```mermaid
flowchart LR
    U[User Browser] --> UI[index.html + style.css]
    UI --> JS[script.js]
    JS <--> LS[(Browser localStorage)]
    subgraph Optional container
      N[Nginx container] --> UI
    end
```

## Tech Stack

- HTML
- CSS
- JavaScript (vanilla)
- Nginx (Docker image: `nginx:alpine`)

## Prerequisites

- A web browser (for local static run)
- Docker (optional, for containerized run)

## Quick Start

### Run locally (no build)

```bash
git clone https://github.com/irfanjat/Dockerized_Web_app.git
cd Dockerized_Web_app
python3 -m http.server 8000
```

Open `http://localhost:8000`.

### Run with Docker

```bash
docker build -t library-web-app .
docker run --rm -p 8080:80 library-web-app
```

Open `http://localhost:8080`.

## Usage

1. Enter a book title, author, and year.
2. Click **Add Book**.
3. Use the search box to filter by title/author/year.
4. Use the year dropdown to filter by a specific year.
5. Click **Delete** to remove a book entry.

## Project Structure

```text
.
├── .gitignore
├── Dockerfile      # Nginx static-site container
├── index.html      # UI markup
├── README.md
├── script.js       # App logic + localStorage persistence
└── style.css       # Styling
```

## Verification

Manual smoke check:

```bash
python3 -m http.server 8000
# open http://localhost:8000 and add/delete a book
```

Docker check:

```bash
docker build -t library-web-app .
docker run --rm -p 8080:80 library-web-app
# open http://localhost:8080
```

## Limitations

- No backend, authentication, or multi-user storage.
- Data is browser-local (`localStorage`) and is not shared across devices/browsers.
- No automated tests or CI workflow are configured in this repository.
