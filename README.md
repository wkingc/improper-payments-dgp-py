# Overview

This is the code used to create the tutorial at <a href="https://www.kingcopeland.com/improper-payments-dgp-py/" target="_blank">https://www.kingcopeland.com/improper-payments-dgp-py/</a>.

## Dev container

Start Docker and open this folder in VS Code with the Dev Containers extension.
Run **Dev Containers: Reopen in Container** from the Command Palette.
The image includes Python 3.15, the packages pinned in `requirements.txt`, Quarto and the Codex CLI.
It uses `/opt/venv`, so you can leave your local `.venv` alone.

- **Use Codex** by running `codex login --device-auth` in the container terminal,
  following the browser instructions, then running `codex`. You can also sign in
  through the Codex extension in VS Code.
- **Preview HTML** by right-clicking `index.html` or another HTML file in the
  Explorer and selecting **Show Preview** from Microsoft Live Preview.
- **Regenerate the tutorial** with `bash render.sh`. This overwrites `index.html`.

To view the project in an external browser, run `python -m http.server 8000 --bind 127.0.0.1`
from the repo root in the container and open [localhost:8000](http://localhost:8000/).
Check the VS Code Ports panel for the forwarded address if the local port is busy.
Press Ctrl+C to stop the server.
