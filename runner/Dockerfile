FROM docker.io/gitea/act_runner:nightly

RUN apk update && apk add --no-cache \
  curl \
  bash \
  nodejs \
  npm \
  docker-cli \
  jq

RUN node -v && npm -v && docker --version && jq --version