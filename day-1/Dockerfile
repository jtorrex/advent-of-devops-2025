#Requirements:
#    Use multi-stage builds
#    Application must run successfully
#    Use Alpine Linux base images
#    Image must be under 25MB
#    Remove unnecessary dependencies

# Target
#    Image Size: Under 25MB
#    Startup Time: Under 2 seconds
#    Security: Minimal attack surface with Alpine base

# Python application
FROM python:3.14.1-alpine AS builder
WORKDIR /app
COPY src/app.py .
RUN chown -R 1001:1001 ./app.py && \
    chmod -R 755 ./app.py

# Executor stage
FROM python:3.14.1-alpine AS main
RUN adduser -g advent advent --uid 1001 --disabled-password --home /home/advent
#USER advent
COPY --from=python-src /app/app.py /app/app.py
EXPOSE 8080
CMD ["python", "/app/app.py"]
