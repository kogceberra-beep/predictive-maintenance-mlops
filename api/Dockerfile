# 1. Temel imaj: Python 3.11 yuklu, kucultulmus bir Linux
FROM python:3.11-slim
# 2. Konteyner icindeki calisma klasoru
WORKDIR /app
# 3. Once SADECE paket listesini kopyala ve paketleri kur
COPY api/requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
# 4. Sonra uygulama kodunu kopyala
COPY api/ ./api/
# 5. Python ciktisini ara belellege almadan hemen yaz
ENV PYTHONUNBUFFERED=1
# 6. Konteynerin dinleyecegi port (belgeleme amacli)
EXPOSE 8000
# 7. Konteyner baslayinca calisacak komut
CMD ["uvicorn", "api.main:app", "--host", "0.0.0.0", "--port", "8000"]