# Cable Network Website
    
    

## Description

Cable Network Website (cablenetwork‑website) is a lightweight home‑server app that gives you a tidy web UI for browsing and managing your cable‑TV lineup right from your own network. It pulls channel guides, lets you stream live feeds or recorded shows, and even lets you set up simple DVR‑style recordings without needing a pricey set‑top box. The interface is responsive and works on phones, tablets, or a big screen, plus you can tweak schedules and favorites through an easy‑to‑use settings page. All of this runs on a single Docker container, so you can spin it up on any spare Raspberry Pi or home server in minutes.

## Docker Compose File

```yaml
services:
  cablenetwork-website-frontend:
    image: ghcr.io/cheeselad/cablenetwork-website-frontend:latest
    container_name: cablenetwork-website-frontend
    hostname: cablenetwork-website-frontend
    restart: unless-stopped
    depends_on:
      - cablenetwork-website-backend
    networks:
      - cheeselab
    ports:
      - "6022:80"
  cablenetwork-website-backend:
    image: ghcr.io/cheeselad/cablenetwork-website-backend-api:latest
    container_name: cablenetwork-website-backend
    hostname: cablenetwork-website-backend
    restart: unless-stopped
    environment:
      - STEAM_API_KEY=${STEAM_API_KEY}
      - STEAM_WORKSHOP_COLLECTION_ID=${STEAM_WORKSHOP_COLLECTION_ID}
      - UNTURNED_SERVER_DATABASE_HOST=${UNTURNED_SERVER_DATABASE_HOST}
      - UNTURNED_SERVER_DATABASE_USER=${UNTURNED_SERVER_DATABASE_USER}
      - UNTURNED_SERVER_DATABASE_PASSWORD=${UNTURNED_SERVER_DATABASE_PASSWORD}
      - UNTURNED_SERVER_DATABASE_NAME=${UNTURNED_SERVER_DATABASE_NAME}
      - UNTURNED_API_KEY=${UNTURNED_API_KEY}
      - SERVER_ID=${SERVER_ID}
      - ITEM_SHOP_DATABASE_URL=${ITEM_SHOP_DATABASE_URL}
      - PTERODACTYL_API_KEY=${PTERODACTYL_API_KEY}
      - APP_URL="https://cablenetwork-api.jakefarrell.ie"
    networks:
      - cheeselab
    ports:
      - "6023:5000"

networks:
  cheeselab:
    external: true
```

## Notes

- Access `cablenetwork-website-frontend` at [https://cablenetwork.online](https://cablenetwork.online) (Publicly Accessible)
- Access `cablenetwork-website-backend` at [https://cablenetwork-api.jakefarrell.ie](https://cablenetwork-api.jakefarrell.ie) (Publicly Accessible)