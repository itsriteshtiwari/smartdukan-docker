# SmartDukaan --- Docker Installation Guide

Run SmartDukaan on your own computer using the published frontend and
backend Docker images. You do **not** need to install Python, Node.js,
React, or FastAPI.

> **Publisher note:** Before committing this README and the Compose
> file, replace `YOUR_DOCKERHUB_USERNAME` with the Docker Hub username
> that owns these public images: -
> `YOUR_DOCKERHUB_USERNAME/smartdukaan-frontend:1.0` -
> `YOUR_DOCKERHUB_USERNAME/smartdukaan-backend:1.0`

## 1. Requirements

-   Windows, macOS, or Linux.
-   Docker Desktop (Windows/macOS), or Docker Engine plus the Docker
    Compose plugin (Linux).
-   Internet access to download the images.
-   The `docker-compose.yml` file from this repository.

Install Docker Desktop from
[docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/),
start it, then check:

``` powershell
docker --version
docker compose version
```

You do not need to clone the SmartDukaan source-code repository to run
the prebuilt images.

## 2. What runs

  Service    Image                          Container port   Default computer port
  ---------- ---------------------------- ---------------- -----------------------
  Frontend   `smartdukaan-frontend:1.0`                 80                    8080
  Backend    `smartdukaan-backend:1.0`                8000                    8000

The browser opens the frontend at `http://localhost:8080`. Nginx in the
frontend container forwards `/api/` requests to the backend service over
Docker's private network at `http://backend:8000`. The backend runs
inside its own container; you do not need to start FastAPI separately.

The SQLite database is stored in the named Docker volume
`smartdukaan_data`, so it remains when containers are removed and
recreated, provided the volume is not deleted.

## 3. Get the deployment files

Download `docker-compose.yml` from this repository. Put it in a folder,
for example:

``` text
SmartDukaan-Docker/
└── docker-compose.yml
```

Open PowerShell or a terminal in that folder:

``` powershell
cd D:\SmartDukaan-Docker
dir
```

The Compose file must be named `docker-compose.yml` or `compose.yaml`.

## 4. Docker Compose configuration

The file should contain:

``` yaml
services:
  backend:
    image: YOUR_DOCKERHUB_USERNAME/smartdukaan-backend:1.0
    container_name: smartdukaan-backend
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: sqlite:////data/smartdukaan.db
      OPENMRP_API_KEY: ${OPENMRP_API_KEY:-}
    volumes:
      - smartdukaan_data:/data
    restart: unless-stopped

  frontend:
    image: YOUR_DOCKERHUB_USERNAME/smartdukaan-frontend:1.0
    container_name: smartdukaan-frontend
    ports:
      - "8080:80"
    depends_on:
      - backend
    restart: unless-stopped

volumes:
  smartdukaan_data:
```

**The publisher must replace** both occurrences of
`YOUR_DOCKERHUB_USERNAME` with the actual Docker Hub username before
publishing the Compose file. For example, if the username is
`exampleuser`, use `exampleuser/smartdukaan-backend:1.0` and
`exampleuser/smartdukaan-frontend:1.0`.

### What the settings mean

-   `image`: the image Docker downloads from Docker Hub.
-   `ports`: maps a computer port (left side) to a container port (right
    side).
-   `environment`: sets the backend database location and optional
    catalogue API key.
-   `volumes`: keeps the SQLite database outside the container's
    temporary writable layer.
-   `depends_on`: starts the backend service before the frontend; it
    does not guarantee the backend is fully ready immediately.
-   `restart`: asks Docker to restart the container after certain exits
    or Docker restarts.

Keep the Compose service name `backend`. The frontend Nginx
configuration must proxy API requests to `http://backend:8000`. Do not
change this internal address unless you also update and republish the
frontend image.

## 5. Download the images

For public Docker Hub repositories, no login is needed. From the folder
containing `docker-compose.yml`, run:

``` powershell
docker compose pull
```

Compose reads the image names in the file and downloads both images.

If the repositories are private, the owner must grant you access. Then
log in:

``` powershell
docker login
docker compose pull
```

If you see `pull access denied`, check the username, repository names,
tag, repository visibility, and permissions.

## 6. Start SmartDukaan

Run:

``` powershell
docker compose up -d
```

Check the services:

``` powershell
docker compose ps
```

Open:

-   **SmartDukaan website:** http://localhost:8080
-   **Backend API documentation:** http://localhost:8000/docs

The website should send API requests through the frontend's Nginx proxy.
You do not need to run a local React development server or local Python
backend.

## 7. Create your owner account

Each installation has its own database. Create your own owner account in
the backend container:

``` powershell
docker compose exec backend python create_owner.py
```

Follow the prompts and enter your own owner details. Run this once for a
new database, not every time you start the application.

If Docker says `create_owner.py` cannot be found, the published backend
image does not contain the script. Contact the publisher for a corrected
backend image.

## 8. Optional external catalogue API key

If your installation needs an OpenMRP API key, create a file named
`.env` in the same folder as `docker-compose.yml`:

``` env
OPENMRP_API_KEY=your_own_api_key
```

Replace the example with your own valid key. Apply the setting by
recreating the backend container:

``` powershell
docker compose up -d --force-recreate backend
```

If the integration is not being used, leave the key empty. Never publish
private API keys in a public repository, README, Compose file, or Docker
image.

## 9. Change ports if they are busy

The **left number** is the port on your computer. The **right number**
is the port inside the container.

If computer port `8080` is busy, change the frontend mapping from:

``` yaml
ports:
  - "8080:80"
```

to:

``` yaml
ports:
  - "8081:80"
```

Then apply the change:

``` powershell
docker compose up -d
```

Open http://localhost:8081.

If computer port `8000` is busy, change the backend mapping from:

``` yaml
ports:
  - "8000:8000"
```

to:

``` yaml
ports:
  - "8001:8000"
```

The API documentation will then be at http://localhost:8001/docs.

Keep the **right-side container ports** (`80` and `8000`) unchanged
unless the images and internal configuration have also been changed. The
frontend still connects to `backend:8000` inside Docker, even if the
computer-side backend port is changed to `8001`.

If direct access to the backend from the computer is not needed, you can
remove the backend `ports` section. The frontend can still reach the
backend over the private Compose network.

## 10. Useful commands

Run these in the folder containing `docker-compose.yml`.

  Task                            Command
  ------------------------------- -----------------------------------
  Start/create services           `docker compose up -d`
  Stop services                   `docker compose stop`
  Start stopped services          `docker compose start`
  Check status                    `docker compose ps`
  Backend logs                    `docker compose logs -f backend`
  Frontend logs                   `docker compose logs -f frontend`
  Recent logs                     `docker compose logs --tail=100`
  Remove containers and network   `docker compose down`
  Download newer images           `docker compose pull`
  Apply newer images              `docker compose up -d`

Press `Ctrl+C` to stop following logs; this does not stop the
containers.

## 11. Update to a newer release

When the publisher releases a new tag, for example `1.1`, update both
image tags in `docker-compose.yml`:

``` yaml
image: YOUR_DOCKERHUB_USERNAME/smartdukaan-backend:1.1
```

``` yaml
image: YOUR_DOCKERHUB_USERNAME/smartdukaan-frontend:1.1
```

Then run:

``` powershell
docker compose pull
docker compose up -d
```

Read the release notes before updating a production installation,
especially if a database migration or configuration change is required.

## 12. Database and data safety

-   Every installation has its own `smartdukaan_data` volume and SQLite
    database.
-   Different users do not automatically share products, bills, owner
    accounts, or other database records.
-   `docker compose down` removes containers and the network but
    preserves the named database volume.
-   **Do not run `docker compose down -v` unless you intentionally want
    to delete the database volume and its data.**
-   Back up important business data regularly. A Docker volume is
    persistent storage, not a backup.

## 13. Troubleshooting

### Website does not open

``` powershell
docker compose ps
docker compose logs --tail=100 frontend
```

Confirm Docker is running and the frontend computer-side port is not
already in use.

### Website opens but API requests fail

``` powershell
docker compose ps
docker compose logs --tail=150 backend
```

Check that Nginx proxies `/api/` to `http://backend:8000/` with the
correct path, and that the frontend uses relative API URLs (such as
`/api/products`) rather than a browser URL hardcoded to
`http://localhost:8000`.

### Port already allocated

Change the left-hand (computer-side) port in `docker-compose.yml`, save
the file, and run:

``` powershell
docker compose up -d
```

### Image pull denied

Check the Docker Hub username, repository name, tag, visibility, and
access permissions. For private repositories, run `docker login` using
an account with access.

### Backend owner script missing

The backend image must include `create_owner.py`. Contact the publisher
for a corrected image.

## 14. Security notes

-   Use your own owner account and a strong password.
-   Keep API keys and secrets out of public source code and Docker
    images.
-   Do not expose the application to the public internet without HTTPS,
    appropriate authentication, firewall restrictions, backups, and a
    production security review.
-   The sample Compose file publishes the backend port for convenient
    local API inspection. For a local setup where direct backend access
    is unnecessary, remove its `ports` mapping; Nginx can still access
    it internally.
-   Protect and back up the database volume. Anyone with access to the
    Docker host and its volume may be able to access the stored data.

## Quick start

After Docker is installed and running, and the publisher has put the
correct Docker Hub username in `docker-compose.yml`, the normal
first-time installation is:

``` powershell
docker compose pull
docker compose up -d
docker compose exec backend python create_owner.py
```

Then visit http://localhost:8080.

**Both the SmartDukaan frontend and backend run inside Docker. You do
not need to start either service manually on your computer.**
