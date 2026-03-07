FROM mcr.microsoft.com/devcontainers/base:ubuntu

ARG NODE_VERSION=22

RUN apt-get update && apt-get install -y --no-install-recommends \
    jq \
    git \
    curl \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

RUN curl -fsSL https://deb.nodesource.com/setup_${NODE_VERSION}.x | bash - \
    && apt-get install -y nodejs \
    && rm -rf /var/lib/apt/lists/*

RUN npm install -g @openai/codex
