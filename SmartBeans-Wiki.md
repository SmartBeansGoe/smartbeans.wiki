# SmartBeans

Welcome to the SmartBeans wiki! SmartBeans is a gamified learning environment for programming languages. In this task and courses can be created. Two programming languages are currently supported: C and Python.

The following explains how to create the complete stack.

## Installation Instructions

The stack includes the following technologies:
- [Sandbox](https://github.com/SmartBeansGoe/sandbox)
- [PostgreSQL database + PGAdmin](#Postgres-Installation)
- [HedgeDoc stack](#HedgeDoc-Installation)
- [SmartBeans](#SmartBeans-Installation)

### Sandbox
TODO

### Postgres Installation

```yaml
version: '3.8'
services:
  db:
    container_name: pg_container
    image: postgres
    restart: always
    environment:
      POSTGRES_USER: smartbeans
      POSTGRES_PASSWORD: password
      POSTGRES_DB: smartbeans
    ports:
      - 127.0.0.1:5432:5432
  pgadmin:
    container_name: pg_admin
    image: dpage/pgadmin4
    restart: always
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@example.com
      PGADMIN_DEFAULT_PASSWORD: password
```

### HedgeDoc Installation
```yaml
version: "3"
services:
  mariadb:
    image: ghcr.io/linuxserver/mariadb:latest
    container_name: hedgedoc_mariadb
    restart: always
    volumes:
      - config:/config
    environment:
      - MYSQL_ROOT_PASSWORD=password
      - MYSQL_DATABASE=hedgedoc
      - MYSQL_USER=hedgedoc
      - MYSQL_PASSWORD=password
      - PGID=1000
      - PUID=1000
      - TZ=Europe/London
  hedgedoc:
    image: ghcr.io/linuxserver/hedgedoc:latest
    container_name: hedgedoc
    restart: always
    depends_on:
      - mariadb
    volumes:
      - config:/config
    environment:
      - DB_HOST=mariadb
      - DB_USER=hedgedoc
      - DB_PASS=password
      - DB_NAME=hedgedoc
      - DB_PORT=3306
      - PGID=1000
      - PUID=1000
      - CMD_URL_PATH=pad
      - CMD_CSP_ENABLE=false
      - TZ=Europe/London
volumes:
  config:
```

### SmartBeans Installation
Look up the [readme](https://github.com/SmartBeansGoe/smartbeans/blob/main/README.md)
