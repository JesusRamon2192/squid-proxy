# High-Performance Squid Proxy with Docker

Este proyecto despliega un proxy Squid optimizado para alto rendimiento y seguridad, diseñado para manejar 250+ clientes simultáneos. Utiliza Docker Compose y está configurado para ejecutarse en modo `host` para maximizar el rendimiento.

## Características Principales

- **Alto Rendimiento**: Configuración de red del host (`network_mode: host`) para evitar la sobrecarga de NAT de Docker.
- **Escalabilidad**: Optimizado para manejar un gran número de descriptores de archivos (`max_filedescriptors 65535`).
- **Persistencia**: Almacenamiento persistente para caché (10GB) y logs de acceso.
- **Seguridad**: Configuración estricta de ACL (Access Control Lists) para permitir solo tráfico de redes privadas locales y localhost.
- **Optimización de Caché**: 512MB de RAM para objetos frecuentes y 10GB en disco.

## Requisitos Previos

- Docker
- Docker Compose

## Cómo Levantar el Proyecto

1. Clona o copia los archivos `docker-compose.yml` y `squid.conf` en un directorio (ej. `/home/pi/docker/squid_proxy`).
2. Desde la terminal, navega hasta ese directorio.
3. Ejecuta el siguiente comando para levantar el contenedor en segundo plano:

```bash
docker-compose up -d
```

## Cómo Validar el Funcionamiento

Es fundamental confirmar que el tráfico está pasando realmente a través del proxy. Aquí tienes varias formas de validarlo:

### 1. Prueba básica con `curl`
Ejecuta este comando desde cualquier máquina dentro de la red permitida (incluyendo el host):

```bash
curl -v -x http://localhost:3128 http://www.google.com
```
*   **Qué buscar**: En la salida de `curl`, deberías ver líneas que indiquen el uso del proxy, como `Connected to localhost (127.0.0.1) port 3128`.

### 2. Verificación mediante Logs (Recomendado)
Para estar totalmente seguro de que Squid está procesando la petición, observa los logs en tiempo real mientras haces una petición:

1. En una terminal, deja corriendo el seguimiento de logs:
   ```bash
   docker logs -f squid-proxy
   ```
2. En otra terminal (o desde otro dispositivo), realiza una petición a traves del proxy.
3. Deberías ver una nueva línea en los logs con el código `TCP_MISS` (si no estaba en caché) o `TCP_HIT` (si se sirvió desde la caché).

### 3. Configuración por variables de entorno (Linux/macOS)
Puedes configurar tu terminal para que todo el tráfico de red use el proxy:

```bash
export http_proxy="http://YOUR_SERVER_IP:3128"
export https_proxy="http://YOUR_SERVER_IP:3128"
curl http://www.google.com
```

### 4. Prueba de Bloqueo (Seguridad)
Como el proxy tiene reglas estrictas, puedes probar que bloquea el tráfico no deseado:
- Intenta acceder a un puerto no permitido (ej. puerto 22 o 25):
  ```bash
  curl -x http://localhost:3128 http://www.google.com:25
  ```
  *   **Resultado esperado**: Un error de Squid indicando que el acceso está denegado (`Access Denied`).

## Explicación de `squid.conf`

El archivo de configuración `squid.conf` es el motor del proxy. Aquí se detalla qué hace cada sección:

### 1. Definición de Redes y Puertos (ACLs)
- **`acl localnet`**: Define los rangos de IP privadas (RFC 1918) que tienen permiso para usar el proxy. Si tu red usa un rango distinto, debes añadirlo aquí.
- **`acl Safe_ports`**: Lista de puertos a los que Squid permite conectarse (80, 443, etc.). Bloquea puertos peligrosos por seguridad.
- **`acl CONNECT`**: Método usado para túneles SSL (HTTPS). Solo se permite en el puerto 443.

### 2. Reglas de Acceso (`http_access`)
- **`http_access allow localnet`**: Permite que cualquier dispositivo en las redes locales definidas arriba use el proxy.
- **`http_access deny all`**: **Crucial**. Deniega cualquier petición que no venga de una red autorizada, evitando que el proxy sea "abierto" y usado por externos.

### 3. Rendimiento y Caché
- **`max_filedescriptors 65535`**: Permite que Squid maneje miles de conexiones simultáneas sin agotar los recursos del sistema.
- **`cache_mem 512 MB`**: Cantidad de RAM dedicada a guardar objetos muy frecuentes (muy rápido).
- **`cache_dir ufs ... 10000`**: Define el almacenamiento en disco de 10GB. El formato `16 256` optimiza la estructura de carpetas para búsquedas rápidas.

### 4. Ajustes Adicionales
- **`dns_v4_first on`**: Acelera la resolución DNS priorizando IPv4, útil en redes donde IPv6 puede ser lento.
- **`refresh_pattern`**: Reglas que deciden cuánto tiempo un objeto permanece en caché antes de considerarse "viejo".

---

## Estructura de Archivos

- `docker-compose.yml`: Define el servicio, volúmenes y límites del sistema. **Nota**: Usa `network_mode: host`, lo que significa que Squid se vincula directamente a los puertos del host (3128) sin necesidad de mapeo de puertos (`ports:`).
- `squid.conf`: Configuración detallada de Squid, incluyendo reglas de acceso, caché y puertos.
- `README.md`: Este archivo explicativo.

## Mantenimiento

### Ver Logs

Los logs de acceso se guardan de forma persistente. Puedes verlos en tiempo real con:

```bash
docker logs -f squid-proxy
```

O directamente desde el volumen si lo prefieres.

### Limpiar Caché

Si necesitas limpiar la caché, puedes reiniciar el servicio o eliminar los volúmenes asociados si deseas una limpieza total:

```bash
docker-compose down -v
docker-compose up -d
```
