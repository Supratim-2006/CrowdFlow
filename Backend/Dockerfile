FROM python:3.10-slim

ENV PORT=7860

RUN apt-get update && apt-get install -y \
    libglib2.0-0 libsm6 libxext6 libxrender-dev \
    libspatialindex-dev \
    libgl1 \
    gcc g++ \
    && rm -rf /var/lib/apt/lists/*

# Create user FIRST before setting WORKDIR
RUN useradd -m -u 1000 user

WORKDIR /home/user/app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Now chown after files exist
RUN chown -R user:user /home/user/app

USER user

EXPOSE 7860

CMD ["uvicorn", "main_api:app", "--host", "0.0.0.0", "--port", "7860"]