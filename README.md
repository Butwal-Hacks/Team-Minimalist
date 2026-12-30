# BookThrift

Every book deserves a second chapter. BookThrift helps people buy, sell or donate books near them.

## Why

- Waste and deforestation
- Limited access to affordable books

## Features

- List books to sell, give away or trade.
- See the books closest to you, using your browser's location.
- Upload photos, or take them with your camera, to show a book's condition.
- Coordinates are turned into readable addresses.

## Built with

- Backend: FastAPI and async SQLAlchemy
- Database: PostgreSQL
- Frontend: HTML, Tailwind CSS and JavaScript

## Run it

```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and fill in your own database URL and secret key. Then start the server:

```bash
uvicorn app.main:app --reload
```

The site opens at http://localhost:8000 and the API docs at http://localhost:8000/docs.

## Team

- Sittal Basyal ([sittal-basyal](https://github.com/sittal-basyal))
- Rohit Nyaupane ([rohit-496](https://github.com/rohit-496))
- Sandesh Aryal ([Sandesh-91](https://github.com/Sandesh-91))

## Built at HackDay Butwal

BookThrift was built at HackDay Butwal in January 2026.

- [BookThrift on Butwal Hacks](https://app.butwalhacks.com/projects/806a7cff-1bb3-4746-9b05-dad5f81744b6)
- [Team page](https://app.butwalhacks.com/teams/7be012ca-45dd-460e-88ee-7ce26e8aeecd)
- [BookThrift on Devpost](https://devpost.com/software/bookthrift)
- [HackDay Butwal](https://www.butwalhacks.com/events/hackday-butwal), the event
- [Butwal Hacks](https://www.butwalhacks.com), the student community that ran it
