FROM python:3.9-slim-buster
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY run.py .
COPY app/ ./app
EXPOSE 5000
CMD ["python", "run.py"]

