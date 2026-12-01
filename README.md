# Practica 6: servidor web Nginx con Docker

El proyecto sirve una pagina estatica `Hola Mundo` desde Nginx en un contenedor Docker.

## Estructura

```text
.
├── docker-compose.yml
└── src
    └── index.html
```

## Ejecutar

Con Docker Engine y Docker Compose instalados, desde la raiz del proyecto ejecuta:

```bash
docker compose up -d
docker ps
```

Abre [http://localhost:8080](http://localhost:8080). El volumen monta `./src` en `/usr/share/nginx/html` como solo lectura, y el puerto local `8080` se conecta al puerto `80` de Nginx.

Para detener el servidor:

```bash
docker compose down
```
