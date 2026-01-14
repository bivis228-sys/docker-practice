FROM python:3.12-alpine

RUN adduser -D pyproject

RUN apk update && apk add --no-cache curl git wget

WORKDIR /app

USER pyproject

COPY . .

LABEL maintainer="sanya@devops.com" version="1.0.0" env="Prod"

CMD ["python", "app.py"]
