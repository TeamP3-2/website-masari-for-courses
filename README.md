# Masari (مساري)

An Arabic website for finding online courses. It lists Coursera courses by field, lets a student search and enrol, and recommends similar courses.

![Course search in Masari, running locally](docs/courses.png)

## Features

- Course catalogue grouped by field, with search by name
- Course page with description, level, rating, skills and a link to Coursera
- Recommendations for one course, and for all courses the student enrolled in
- A Power BI dashboard about the course data
- Right-to-left Arabic pages

## How it works

| Part | What it does |
| --- | --- |
| `public/` | The website: HTML, CSS and JavaScript |
| `server.js` | Express server for the pages, plus `GET /api/course` |
| `server.py` | FastAPI service that returns recommendations |
| `coursera_processed_data.csv` | The course data |
| `similarity_matrix.pkl` | How similar each pair of courses is, computed beforehand |
| `build/` | A copy of `public/`, made by `npm run build` for GitHub Pages |

The browser loads the course list from a public GitHub gist, so it needs an internet connection.

## Run it

Website (Node.js 18 or newer):

```bash
npm install
npm start
```

Open http://localhost:3000.

Recommendation service (Python 3):

```bash
pip install -r requirements.txt
uvicorn server:app --port 8000
```

Then try http://localhost:8000/recommendations?course_id=17.

The pages call the hosted service on Render. To use your local one, change the address in `public/html/courseDetails.html` and `public/html/courses.html`.

## Not finished yet

- Sign-up and sign-in are a demo. The account, including the password, is kept as plain text in the browser, so do not use a real password.
- Enrolled courses are also kept only in the browser.
- The star rating shown at sign-out is not saved.
- `npm run build` works on Windows only, and `npm run deploy` needs the `gh-pages` package, which is not in `package.json`.
- There are no automated tests.

## Team

As listed on the site's About page:

- **AI:** Zahia Elabour, Ahmad AlHajji, Jehad Adhami
- **Web:** Mohammad Dawabsheh, Haneen Habash
- **Mentors:** Alaa Nairat, Sun Dose
