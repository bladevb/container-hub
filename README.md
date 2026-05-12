# container-hub

Powerful, fast and lightweight container management web application.

## Quick Start

```bash
pip install -r requirements.txt
python wsgi.py
```

Or with Docker:

```bash
docker build -t container-hub:task .
docker run -d -p 5000:5000 --name container-hub container-hub:task
```

## Features

- Web-based container management UI
- Container lifecycle management (start, stop, restart, remove)
- Image management (pull, build, remove)
- Network and volume management
- Multi-host Docker support via socket proxy
- Real-time logs and metrics via WebSocket
- Multi-user authentication with role-based access control
- Built with Flask + Jinja2 templates
