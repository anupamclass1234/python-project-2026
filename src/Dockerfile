#############Simple Python base application docker image develop by Anupam=anupam.karmakar08@gmail.com 03-12-2026 19:00 IST######

FROM python:3.9-slim-buster

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

WORKDIR /app

#Copy requirements first so the dependency layer is cached

COPY requirements.txt .
RUN pip install -r requirements.txt

# Create a non-root user and copy the source owned by it

RUN useradd --create-home --uid 1000 appuser
COPY --chown=appuser:appuser run.py .
COPY --chown=appuser:appuser app/ ./app/

USER appuser
EXPOSE 5000
CMD ["python", "run.py"]

