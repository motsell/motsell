# Migrar n8n 3.4.2, PostgreSQL y Docker Compose a un VPS Linux en Europa

Mover una instancia de n8n o una pila con Docker Compose y PostgreSQL a otro servidor suele fallar por tres motivos concretos: el nombre del proyecto Compose cambia la ruta interna de los volúmenes, falta la clave `N8N_ENCRYPTION_KEY` al restaurar credenciales, o se intenta reutilizar un volumen de base de datos tras una actualización mayor de n8n.

Esta guía resume las comprobaciones técnicas antes del corte y las condiciones reales de los VPS Linux autogerenciados de MOTSELL en Alemania y Finlandia.

## Qué comprobar antes de mover Docker Compose y PostgreSQL

### 1. Deriva de nombres de volumen en Docker Compose

Si copias el mismo `compose.yaml` a una carpeta con otro nombre y no defines `name:` ni `--project-name`, Docker Compose genera prefijos distintos para cada volumen con nombre. En nuestra [prueba reproducible de nombres de proyecto](https://github.com/motsell/motsell/blob/main/notes/compose-project-name.md), normalizar el mismo archivo en `original-workspace` y `new-workspace` cambió el volumen `pgdata` de `original-workspace_pgdata` a `new-workspace_pgdata`. En el nuevo servidor, PostgreSQL arrancaría con una base vacía.

En sentido contrario, si en un mismo host Docker declaras un volumen con `name:` explícito o `external: true`, Compose no añade el prefijo del proyecto y dos entornos pueden apuntar al mismo almacenamiento.

Antes de levantar contenedores en el VPS nuevo, exporta la configuración normalizada de origen y destino en archivos locales privados (nunca los subas a un repositorio, porque `docker compose config` expande variables del entorno):

```sh
docker compose config --format json > source.json
```

Compara ambos archivos sin enviar datos fuera de tu equipo mediante la [herramienta offline en el navegador](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=i18n_20261218&utm_content=es_docker_n8n) o con `@motsell/compose-check`:

```sh
npx @motsell/compose-check@0.2.1 --file ./source.json --compare ./destination.json
```

La comparación detecta cambios en nombres físicos de volúmenes, redes, rutas de `bind mount` y puertos publicados. Igualar los nombres en el archivo no copia los datos: hace falta una copia lógica y una prueba real de restauración. Puedes practicar ese fallo de volumen vacío en un entorno desechable con el [laboratorio de restauración PostgreSQL](https://github.com/motsell/compose-migration-lab).

### 2. Clave de cifrado y estado completo de n8n 3.4.2

Exportar flujos en JSON no respalda una instancia de n8n. Para restaurar cuentas, credenciales guardadas y archivos locales necesitas conservar cuatro elementos juntos:

1. El archivo `.env` privado con el valor original de `N8N_ENCRYPTION_KEY`. Sin esa clave, n8n no puede descifrar las credenciales restauradas en PostgreSQL.
2. Un volcado lógico de PostgreSQL en formato personalizado (`pg_dump -Fc`), manteniendo la versión principal compatible (el [starter de n8n de MOTSELL](https://github.com/motsell/n8n-compose-starter) usa `postgres:17-alpine`).
3. El volumen de aplicación `n8n_data` montado en `/home/node/.n8n`.
4. La configuración de Caddy y sus volúmenes de certificados si migras con el mismo dominio.

En el ensayo público del 2 de diciembre de 2026 sobre n8n 3.4.2, PostgreSQL 17.12 y Caddy 2.11.9 ([registro de la prueba](https://github.com/motsell/n8n-compose-starter/blob/main/evidence/n8n-full-starter-20261202.md)), Docker llegó a inicializar un volumen vacío con archivos de la imagen al crear el contenedor, lo que impidió extraer la copia de seguridad encima. Al restaurar volúmenes de aplicación en un proyecto nuevo, extrae los archivos antes de crear los contenedores definitivos o evita la copia automática inicial sobre volúmenes vacíos, y nunca borres un volumen de producción para forzar una restauración.

Si actualizas desde n8n 2.x a 3.4.2, recuerda que la migración modifica el esquema de la base de datos: volver a 2.x requiere restaurar la copia de seguridad previa en volúmenes separados, no solo cambiar la etiqueta de la imagen. Las instalaciones con `npm` o `npx` deben pasar a Docker antes de subir a 3.x, y el soporte de n8n 1.x finaliza el 31 de diciembre de 2026.

## Calcular espacio en disco antes de alquilar el VPS

Durante una migración coexisten en el mismo disco el sistema operativo, las imágenes Docker, los volcados comprimidos, la base PostgreSQL ya restaurada (con índices) y el espacio temporal de descompresión y WAL. Antes de elegir tamaño de disco, revisa la [guía de n8n en VPS](https://motsell.com/en/guides/vps-for-n8n?utm_source=github&utm_medium=referral&utm_campaign=i18n_20261218&utm_content=es_docker_n8n) y estima el consumo total con la [calculadora de disco para migración Docker](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=i18n_20261218&utm_content=es_docker_n8n#migration-disk-fit).

## Planes de VPS Linux KVM en Alemania y Finlandia

MOTSELL ofrece servidores VPS Linux KVM autogerenciados con SSD NVMe locales en Alemania (Núremberg, Falkenstein) y Finlandia (Helsinki). Tras la entrega recibes una dirección IPv4 (IPv6 si el centro de datos la asigna) y acceso SSH como `root`. Las vCPU comparten recursos físicos del nodo y los servidores comparten una conexión redundante de 10 Gbit/s sin ancho de banda garantizado por VPS.

| Plan | Recursos | 1 mes | 3 meses | 6 meses | 12 meses |
| --- | --- | ---: | ---: | ---: | ---: |
| VPS 2 CPU / 4 GB RAM | 2 CPU, 4 GB RAM, 40 GB SSD | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 CPU, 8 GB RAM, 80 GB SSD | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 CPU, 16 GB RAM, 160 GB SSD | $32.90 | $98.70 | $197.40 | $394.80 |

Los precios del catálogo están en dólares estadounidenses (USD). El plan de 4 GB de RAM sirve como punto de partida para flujos pequeños; si ejecutas compilaciones, navegadores sin interfaz o cargas JSON grandes junto con PostgreSQL, conviene comparar el plan de 8 GB o 16 GB. Estos planes solo incluyen CPU compartida y no cuentan con GPU.

[Ver configuración y contratar VPS para n8n](https://motsell.com/en/n8n-vps?utm_source=github&utm_medium=referral&utm_campaign=i18n_20261218&utm_content=es_docker_n8n#order) · [Ver todos los planes VPS Linux](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=i18n_20261218&utm_content=es_docker_n8n#order)

## Condiciones de compra, pago y mantenimiento

Para tu primer pedido no necesitas crear una cuenta previa en MOTSELL ni cargar saldo por adelantado. Tras procesarse el pago recibes por correo el enlace de acceso al portal, donde eliges la ciudad disponible (Alemania o Finlandia) y la imagen Linux.

Los pagos se procesan mediante Digiseller. En la consulta en vivo de métodos de pago para este producto figuran tarjetas bancarias (`Card`), `PIX`, `PhonePe (UPI)`, `SberPay`, `Faster Payments System`, `Binance Pay`, `USDT`, `Bitcoin`, `Litecoin`, `Ethereum`, `WebMoney`, `PAYMER`, tarjetas regalo y `Digiseller`. La disponibilidad según país o cuenta de pago, la moneda aplicada y el importe final se muestran en la pasarela antes de confirmar; no se garantiza un método o divisa local concreto.

Ten en cuenta cuatro puntos operativos antes de pagar:

- Si la capacidad en la ubicación elegida es limitada, el pedido puede quedar en cola de espera. El periodo contratado empieza cuando se entrega el servidor.
- El servidor es autogerenciado: el sistema operativo, las actualizaciones de n8n y Docker, el DNS y las copias de seguridad externas quedan bajo tu responsabilidad.
- Los servidores están en Europa. Si tus usuarios o webhooks están en América Latina, mide la latencia desde tus puntos reales antes de decidir ubicación.
- Para consultas previas sobre facturación, métodos de pago o necesidades de tráfico, escribe a `support@motsell.com` antes de realizar el pedido.
