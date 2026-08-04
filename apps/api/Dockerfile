FROM python:3.11-slim

ENV PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1

WORKDIR /app

COPY apps/api/requirements.txt ./requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

COPY apps/api/ ./

RUN addgroup --system opportunityos \
    && adduser --system --ingroup opportunityos --home /home/opportunityos opportunityos \
    && chown -R opportunityos:opportunityos /app /home/opportunityos

USER opportunityos

EXPOSE 8000

CMD ["sh", "-c", "python -m uvicorn main:app --host 0.0.0.0 --port ${PORT:-8000}"]
