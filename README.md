# Snake
Game developed in 25 minutes, [demo here](https://snake.gufoe.it/).

## Usage
Install dependencies and run the project like so:
```bash
yarn
yarn dev
```

## Deploy

Static app, no container in production: on gufoe run `/root/pro/bin/snake`, which builds the
Dockerfile and publishes `/app/dist` to `/srv/snake` (served by the host Caddy at snake.gufoe.it).
