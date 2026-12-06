# Redbrick Email Generator
    
    

## Description

Automated process for generating the weekly newsletters

This project will not function due to it requiring access to the Redbrick newsletter templates and data. It is only here for reference.

Make sure python3 is installed on your system.

## Docker Compose File

```yaml
services:
  redbrick-email-generator:
    image: ghcr.io/cheeselad/redbrick-email-generator:latest
    container_name: redbrick-email-generator
    restart: unless-stopped
    ports:
      - "5172:5000"
    environment:
      - PYTHONUNBUFFERED=1
      - FLASK_APP=app.py
    volumes:
      - ~/storage/redbrick-email-generator/config.py:/python-docker/config.py:ro
      - ~/storage/redbrick-email-generator/event_config.py:/python-docker/event_config.py:ro
      - ~/storage/redbrick-email-generator/generated_emails:/python-docker/generated_emails
      - ~/storage/redbrick-email-generator/uploaded_files:/python-docker/uploaded_files
```

## Notes

- Access `redbrick-email-generator` at [https://app.py](https://app.py) (Publicly Accessible)