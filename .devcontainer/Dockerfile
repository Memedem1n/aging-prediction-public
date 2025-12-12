# .devcontainer/Dockerfile

FROM python:3.10-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

# FIXED SECTION:
# Added 'procps' so the IDE can check running processes.
RUN apt-get update && apt-get install -y --no-install-recommends \
    procps \
    libgl1 \
    libglib2.0-0 \
    git \
    wget \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /workspace

# Create and use a virtual environment
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:${PATH}"

# Install PyTorch (CUDA 12.1)
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121

# Install requirements
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
