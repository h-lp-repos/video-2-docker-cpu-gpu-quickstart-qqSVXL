# Video 2: Inicio rápido con Docker (CPU & GPU)

## Objetivo
Demostrar cómo lanzar un contenedor local que expone un endpoint de inferencia para servir modelos,
mostrando variantes tanto para CPU como para GPU.

## Pasos

1. Inspeccioná los archivos de Docker Compose:
   ```bash
   cat docker-compose.cpu.yml docker-compose.gpu.yml
   ```

2. Construí y levantá el contenedor CPU:

   ```bash
   docker-compose -f docker-compose.cpu.yml up --build -d
   docker ps
   ```
3. (Opcional) Construí y levantá el contenedor GPU:

   ```bash
   docker-compose -f docker-compose.gpu.yml up --build -d
   docker logs <container_id>
   ```
4. Chequeo de salud del servicio:

   ```bash
   curl http://localhost:8000/health
   ```

## Solución de problemas

* **Falla el build de Docker**: usá un tag de modelo más liviano o incrementá el espacio en disco disponible.
* **GPU no disponible**: instalá NVIDIA Container Toolkit y asegurate de que esté configurado `runtime: nvidia`.
