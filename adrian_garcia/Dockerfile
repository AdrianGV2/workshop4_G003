FROM python:3.11-alpine

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

RUN pip install uv

WORKDIR /app

# Crear entorno virtual con uv
RUN uv venv

# Copiar requirements primero (cache)
COPY docker_with_problems/src/requirements.txt .

# Instalar dependencias dentro del entorno
RUN uv pip install --no-cache-dir -r requirements.txt && \
    rm -rf /root/.cache

# Copiar código
COPY docker_with_problems/src/ .

EXPOSE 5001

# Ejecutar usando uv (usa el entorno automáticamente)
CMD ["uv", "run", "app.py"]