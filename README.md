# Wow Forever Raid companion guide

A static site served by nginx.

## Run

```sh
docker compose up -d --build
```

Then open http://your-server:8080. Change `8080` in `docker-compose.yml` to use another port.

Without Compose:

```sh
docker build -t barrow-deeps-guide .
docker run -d --name barrow-deeps -p 8080:80 --restart unless-stopped barrow-deeps-guide
```

## Add a boss video

1. Put `<name>.mp4` and `<name>.jpg` in `site/videos/`.
2. In `site/index.html`, add the boss to the `V` list, for example `dellynar:"dellynar"`.
3. Rebuild: `docker compose up -d --build`.

Fonts load from Google Fonts, so visitors need internet access. Everything else is served from the container.
