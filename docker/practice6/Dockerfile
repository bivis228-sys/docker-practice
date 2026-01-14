FROM python:3.12-alpine

RUN adduser -D pyproject

RUN apk update && apk add --no-cache curl git wget

WORKDIR /app

USER pyproject

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

LABEL maintainer="sanya@devops.com" version="1.0.0" env="Prod"

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s \
  CMD curl --fail http://localhost:8080 || exit 1

CMD ["python", "app.py"]
