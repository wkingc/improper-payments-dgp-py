FROM node:22-bookworm-slim AS codex
RUN npm install --global @openai/codex

FROM python:3.15-slim-bookworm
ARG QUARTO_VERSION=1.10.18
RUN apt-get update && apt-get install -y --no-install-recommends \
        ca-certificates curl git less procps ripgrep libatomic1 \
    && curl -fsSL "https://github.com/quarto-dev/quarto-cli/releases/download/v${QUARTO_VERSION}/quarto-${QUARTO_VERSION}-linux-$(dpkg --print-architecture).deb" -o /tmp/quarto.deb \
    && apt-get install -y --no-install-recommends /tmp/quarto.deb \
    && rm -rf /tmp/quarto.deb /var/lib/apt/lists/*

COPY --from=codex /usr/local/ /usr/local/
RUN useradd --create-home --shell /bin/bash vscode \
    && python -m venv /opt/venv && chown -R vscode:vscode /opt/venv
USER vscode
ENV VIRTUAL_ENV=/opt/venv PATH="/opt/venv/bin:${PATH}" QUARTO_PYTHON=/opt/venv/bin/python
COPY requirements.txt /tmp/requirements.txt
RUN pip install --no-cache-dir -r /tmp/requirements.txt \
    && pip check && quarto --version
