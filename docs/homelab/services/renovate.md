# Renovate
    
    

## Description

Renovate (the renovate/renovate:latest Docker image) is a self‑hosted bot that keeps your code’s dependencies fresh by automatically opening pull‑requests with version bumps, security patches, and changelog notes. It works with just about any Git platform—GitHub, GitLab, Bitbucket, Gitea, you name it—so you can run it on your home server and let it handle the tedious updating chores. Handy features include configurable schedules, grouping of related updates, and the ability to customize commit messages, branch names, and even the update strategy per‑package. All you need is a Docker container, a tiny config file, and Renovate will quietly keep your projects up to date.

## Docker Compose File

```yaml
services:
  renovate:
    image: renovate/renovate:latest
    container_name: renovate
    restart: unless-stopped
    environment:
      - RENOVATE_TOKEN=${GITHUB_RENOVATE_TOKEN}
    volumes:
      - ~/storage/renovate/config.js:/usr/src/app/config.js:ro
      - ~/storage/renovate/entrypoint.sh:/entrypoint.sh:ro
    entrypoint: ["/bin/bash", "/entrypoint.sh"]
```

## Notes

None