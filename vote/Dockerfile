# base defines a base stage that uses the official python runtime base image
FROM python:3.14.10-alpine3.24 AS base

# Add curl for healthcheck
RUN apk add --no-cache curl


# unpriviliged user for running the application
RUN addgroup -S -g 10001 app && \
    adduser -S -u 10001 -G app -H -s /sbin/nologin app


# Set the application directory
WORKDIR /usr/local/app

# Install our requirements.txt
COPY requirements.txt ./requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# dev defines a stage for development, where it'll watch for filesystem changes
FROM base AS dev
RUN pip install --no-cache-dir watchdog==4.0.1
ENV FLASK_ENV=development
USER app
CMD ["python", "app.py"]

# final defines the stage that will bundle the application for production
FROM base AS final
RUN pip uninstall -y wheel setuptools


# Copy our code from the current folder to the working directory inside the container
COPY --chown=app:app . .
ENV PORT=8080
# Make port 80 available for links and/or publish
EXPOSE 8080
USER app

# Define our command to be run when launching the container
CMD ["gunicorn", "app:app", "-b", "0.0.0.0:8080", "--log-file", "-", "--access-logfile", "-", "--workers", "4", "--keep-alive", "0"]
