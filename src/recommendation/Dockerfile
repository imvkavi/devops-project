FROM python:3.13-slim AS base

WORKDIR /app

COPY requirements.txt ./
RUN pip install --upgrade pip "setuptools<81" wheel
RUN pip install -r requirements.txt

COPY . .

EXPOSE 8080
CMD ["python", "recommendation_server.py"]