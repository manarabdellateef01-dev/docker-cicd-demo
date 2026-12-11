# Docker CI/CD Demo 🚀

A simple static web app containerized with **Docker** and automatically built and tested on every push using **GitHub Actions**.

## Tech Stack
- Docker (Nginx Alpine)
- GitHub Actions (CI/CD)
- Git & GitHub

## How It Works
1. `index.html` is served by an Nginx web server.
2. The `Dockerfile` copies the page into an Nginx image.
3. On every push to `main`, GitHub Actions:
   - Builds the Docker image
   - Runs the container
   - Tests that the page responds using `curl`

## Run Locally
```bash
docker build -t mysite .
docker run -p 8080:80 mysite
```
Then open http://localhost:8080

## Author
Manar Abdel-Latif


