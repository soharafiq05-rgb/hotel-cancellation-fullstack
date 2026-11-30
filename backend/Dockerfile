FROM python:3.12-slim
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends libgomp1 && rm -rf /var/lib/apt/lists/*
COPY requirements-docker.txt .
RUN pip install --no-cache-dir --retries 10 --timeout 120 -r requirements-docker.txt
# CPU-only XGBoost: same "xgboost" module, without the large NVIDIA GPU libraries
RUN pip install --no-cache-dir --retries 10 --timeout 120 xgboost-cpu==3.4.1 || pip install --no-cache-dir --retries 10 --timeout 120 xgboost==3.4.1
COPY . .
EXPOSE 5000
CMD ["flask", "--app", "app", "run", "--host", "0.0.0.0", "--port", "5000"]
