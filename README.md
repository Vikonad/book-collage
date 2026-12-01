**Live demo:** https://book-collage.vikonad.com

# Goodreads Collage Generator 📚

A small web app written in **Go** that turns your Goodreads CSV export into a 1200×1200 PNG with your reading stats (to-read, read, total) and your currently-reading list.

![Book Collage screenshot](docs/screenshot.png)

## 🚀 How to Run It

### Method 1: Docker (recommended)

You don't need Go installed. Run the pre-built image from Docker Hub (available for `amd64` and `arm64`):

```bash
docker run -d -p 8080:8080 --name book-collage vikonad/book-collage:latest
```

### Method 2: Go

1. Clone the repository:

```bash
git clone https://github.com/vikonad/book-collage.git
cd book-collage
```

2. Start the server:

```bash
go run ./cmd/book-collage
```

Then open http://localhost:8080 in your browser.

## 📖 How to Use It

1. On Goodreads, go to **My Books → Import and export → Export Library** and download the CSV.
2. Upload the CSV on the page.
3. Download your image.

The CSV is processed in memory: nothing is saved on the server.

## 🐳 The Docker Image

The `Dockerfile` uses a **multi-stage build**:

1. **Build stage** (`golang:1.26-alpine`): downloads the dependencies first, so Docker can cache them, then compiles the app.
2. **Runtime stage** (`alpine:3.24.4`): contains only the compiled binary, the fonts and images in `assets/`, and the HTML templates in `web/`. The Go toolchain and the source code are not in the final image.

Details:

- **Static binary:** built with `CGO_ENABLED=0`, so it doesn't depend on any C library in the image. Debug symbols are stripped with `-ldflags="-w -s"`.
- **Small image:** about **44 MB**.
- **Non-root user:** the app runs as an unprivileged `app` user, not as root. You can check it with:

```bash
docker run --rm --entrypoint id vikonad/book-collage:latest
# uid=100(app) gid=101(app) groups=101(app)
```

- **Multi-arch:** a GitHub Actions workflow builds the image for `linux/amd64` and `linux/arm64` and pushes it to Docker Hub on every push to `main`. It runs on my Raspberry Pi 5 homelab.

To build it yourself:

```bash
docker build -t book-collage .
docker run --rm -p 8080:8080 book-collage
```

## 🗂️ Project Structure

```
cmd/book-collage/     entry point and HTTP server
internal/parser/      reads the Goodreads CSV
internal/graphics/    draws the image
web/templates/        HTML page
assets/               font and logo
```

## 🛠️ Tech Stack

- Go, with the standard `net/http` package for the server
- [gg](https://github.com/fogleman/gg) to draw the image and the text
- Docker and GitHub Actions
