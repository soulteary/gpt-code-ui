FROM node:24.24.0-alpine AS frontend
WORKDIR /app/frontend
COPY frontend/package*.json ./
RUN npm ci
COPY frontend/ ./
RUN npm run build

FROM python:3.12.16-slim-bookworm AS backend
WORKDIR /app
COPY requirements.txt ./
RUN python -m pip install --no-cache-dir -r requirements.txt
COPY setup.py README.md ./
COPY gpt_code_ui/ ./gpt_code_ui/
COPY --from=frontend /app/frontend/dist/ ./gpt_code_ui/webapp/static/
RUN python -m pip install --no-cache-dir --no-deps . && python -m pip check
WORKDIR /app/gpt_code_ui/
ENTRYPOINT ["gptcode"]
