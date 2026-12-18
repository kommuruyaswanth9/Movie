# MOVIE HOST — Flask + SQLite

MOVIE HOST is a local cinema directory and ticket-booking application built with Flask and SQLite.

## Included features

- Theatre directory is the default homepage (`/` redirects to `/theatres`).
- The public navigation contains Theatres and account links only; there is no Movies navigation item, city selector, or locality navigation bar.
- Theatre photos are loaded from the existing `theater_media` SQLite table and displayed in the theatre directory.
- Movie posters are displayed beside each movie in its theatre listing.
- Admin can add theatres with a photo, replace an existing theatre photo, and delete a theatre.
- Admin can add movies with a poster, replace an existing movie poster, remove a movie from one theatre, or delete a movie from all public theatre listings.
- Movie/theatre deletion is a soft removal for show records: active shows are disabled and booking history is retained.
- The existing SQLite database and uploaded images are included in this package.

## Windows PowerShell setup

1. Extract the ZIP to a folder such as `C:\Users\YourName\Downloads\MOVIE_HOST`.
2. Open that folder in VS Code and open a PowerShell terminal.
3. Create a virtual environment and install dependencies:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

4. Create your local environment file:

```powershell
Copy-Item .env.example .env
```

Open `.env` and replace `FLASK_SECRET_KEY` with a unique random value of at least 32 characters. Generate one with `python -c "import secrets; print(secrets.token_hex(32))"`. Keep `.env` private. For local HTTP development keep `SESSION_COOKIE_SECURE=false`; on HTTPS hosting set it to `true`.

5. Start the website:

```powershell
.\.venv\Scripts\python.exe app.py
```

Open **http://127.0.0.1:5000**. The homepage opens the Theatre Directory. Keep the terminal open while using the site; press `Ctrl+C` to stop the server.

## Admin access

Open **http://127.0.0.1:5000/admin** after signing in with your existing administrator account. The supplied database already contains its admin record. Use the password you previously set for that account. Do not run `seed-data`, and do not delete or replace `moviemagic.db`, because it contains the supplied movies, shows, admin account, and theatre photo mappings.

## Image management

In **Admin → Theatres**, upload a photo when adding a theatre or use **Save photo** to replace an existing one. In **Admin → Manage Movie Posters & Movies**, upload a replacement poster or remove a movie. Supported image formats are JPG, PNG, and WEBP; maximum request size is 8 MB.

Uploaded files are stored under `static/uploads/theatres/` and `static/uploads/movies/`. Their relative paths are saved in SQLite.

## Data and safety notes

- `moviemagic.db` is intentionally included and must be preserved to retain the existing data.
- The package excludes `.env` and `.venv`; create a fresh `.env` and virtual environment locally.
- Deleting a movie or theatre disables its active showtimes rather than erasing booking history.
- The local SQLite adapter is intended for local development/coursework. The included local database file is not a substitute for managed persistent storage in a multi-instance production deployment.
- Booking email/SNS notifications are disabled in this local edition. Password reset emails can be enabled by configuring `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`, and `SMTP_FROM_EMAIL` in `.env`. Reset links expire after 30 minutes.
- Sign-in is temporarily rate-limited after 8 failed attempts from the same IP within 15 minutes.
- Active shows with dates before today are automatically deactivated; duplicate active showtimes are prevented when adding shows.
- On startup, orphaned theatre references are removed from active movie assignments and their show records are disabled without deleting booking history.
- Theatre records without an uploaded photo display a neutral local placeholder; upload the correct real theatre photo from Admin when available.
- For Render or another host with an ephemeral filesystem, attach a persistent disk (for example mount it at `/var/data`) and set `MOVIEMAGIC_DB_PATH=/var/data/moviemagic.db`. On the first start, the bundled database is copied there only if the target file does not already exist. Keep uploaded images on persistent storage too, or use object storage for them.
