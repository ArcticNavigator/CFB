# OrbitIndex — Expert Finder

A Flask application for collecting publicly listed experts from event pages, saving the results to SQLite, and browsing the collection in a responsive dashboard.

## Architecture

- **Flask** serves the dashboard and collection form.
- **Gunicorn** is the production WSGI server used by the container.
- **SQLite** stores the collection in a persistent Docker volume at `/data/experts.sqlite3`.
- The app fetches public HTML pages only. It supports Space Foundation speaker cards and pages with a “Speakers” or “Experts” section containing name headings followed by role-and-organization paragraphs. JavaScript-rendered pages are not supported.

The app validates public HTTP(S) URLs, limits each response to 2 MB, and uses a 10-second fetch timeout. It has no login or multi-user access controls; do not expose it as a shared service without adding authentication.

## Run with Docker Compose

On a Docker host, from this directory run:

```sh
docker compose up --build
```

Open <http://localhost:8000>. Compose keeps SQLite data in the named `expert_data` volume. Use `docker compose down` to stop the app; the data volume remains unless explicitly removed.

Docker is not required on the developer laptop for this submission: the GitHub Actions workflow builds and runs the container on a GitHub-hosted Ubuntu runner.

## Build and publish

The `Build, test, and publish container` GitHub Actions workflow runs on pushes and pull requests to `main`, and can be started manually. It builds the image, launches the container, and checks that `/` returns the expected Flask page. On a successful push to `main`, it publishes both the commit-SHA tag and `latest` to GitHub Container Registry (`ghcr.io`).

The image includes an `org.opencontainers.image.source` label linking it to the GitHub repository. The registry package is private by default and should inherit repository access permissions. In the package settings, confirm **Inherit access from repository** is enabled so repository collaborators receive the corresponding package access.

To run a published image on a Docker host:

```sh
docker pull ghcr.io/OWNER/REPOSITORY:latest
docker run --rm -p 8000:8000 -v expert_data:/data ghcr.io/OWNER/REPOSITORY:latest
```

For private packages, authenticate to `ghcr.io` with a GitHub token that has package read access before pulling.

## Configuration and data

- `EXPERTS_DATABASE` selects the SQLite file path; the container sets it to `/data/experts.sqlite3`.
- `FLASK_SECRET_KEY` is optional because the app currently does not use signed sessions. Set it through a secret manager if session-based features are added; never commit real secrets or `.env` files.
- The database, virtual environments, and local environment files are excluded from Git and the Docker build context. The checked-in app starts with a new, empty database.

## Dependencies and tests

The runtime dependencies are listed in `requirements.txt`: Flask for the web application and Gunicorn for production serving. Python's standard library provides SQLite and the HTML/network helpers.

Run the unit tests with:

```sh
python -m unittest discover -s tests -v
```

The tests use local fixtures and do not need to scrape the live website.
