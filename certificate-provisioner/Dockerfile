FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# Install Certbot (Ubuntu production SSL), OpenSSL (Windows local SSL), and curl (healthcheck)
RUN apt-get update && apt-get install -y --no-install-recommends \
    certbot \
    openssl \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Install Python packages from lowercase app/requirements.txt
COPY app/requirements.txt ./requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# Copy lowercase app/ contents into /app
COPY app/ .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
