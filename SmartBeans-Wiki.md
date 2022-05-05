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


## SmartBeans Installation




