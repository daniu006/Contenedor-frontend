# Contenerización de Aplicación Frontend React con API REST y PostgreSQL

## 1. Título
Contenerización de una aplicación Full Stack (React + Node.js + PostgreSQL) utilizando Docker y Docker Compose para visualizar datos de estudiantes mediante una API REST.

## 2. Tiempo de duración
Aproximadamente 90 minutos.

## 3. Fundamentos

### Docker y contenedores
Docker es una plataforma de virtualización a nivel de sistema operativo que permite empaquetar aplicaciones junto con todas sus dependencias en unidades llamadas **contenedores**. A diferencia de las máquinas virtuales, los contenedores comparten el kernel del sistema operativo anfitrión, lo que los hace mucho más ligeros y rápidos de iniciar.

Un **contenedor** es una instancia en ejecución de una **imagen Docker**. Una imagen es una plantilla de solo lectura que contiene el sistema de archivos, las bibliotecas y el código necesario para ejecutar una aplicación. Las imágenes se construyen a partir de un archivo llamado `Dockerfile`, que describe paso a paso cómo armar el entorno.

### Dockerfile
El `Dockerfile` es el archivo de instrucciones que Docker utiliza para construir una imagen. Cada instrucción crea una capa en la imagen final. Las instrucciones más comunes son:
- `FROM`: define la imagen base.
- `WORKDIR`: establece el directorio de trabajo dentro del contenedor.
- `COPY`: copia archivos desde el host al contenedor.
- `RUN`: ejecuta comandos durante la construcción de la imagen.
- `EXPOSE`: documenta el puerto que usará la aplicación.
- `CMD`: define el comando que se ejecuta al iniciar el contenedor.

### Docker Compose
Docker Compose es una herramienta que permite definir y ejecutar aplicaciones multi-contenedor mediante un archivo `docker-compose.yml`. En lugar de levantar cada contenedor manualmente con `docker run`, Compose permite describir todos los servicios, redes y volúmenes en un solo archivo y levantarlos con un único comando: `docker compose up`.

Las secciones principales del archivo `docker-compose.yml` son:
- `services`: define cada contenedor (imagen, puertos, variables de entorno, dependencias).
- `networks`: define redes internas para que los contenedores se comuniquen por nombre de servicio.
- `volumes`: define volúmenes persistentes para que los datos no se pierdan al detener los contenedores.

### Comunicación entre contenedores
Cuando los contenedores pertenecen a la misma red Docker, pueden comunicarse entre sí usando el **nombre del servicio** como hostname. Por ejemplo, el backend no necesita conocer la IP del contenedor de la base de datos; simplemente se conecta al host `db` (nombre del servicio), y Docker resuelve la dirección internamente.

### React y Vite
React es una biblioteca de JavaScript para construir interfaces de usuario basadas en componentes. Vite es un servidor de desarrollo moderno que ofrece arranque instantáneo y recarga en caliente (HMR). En esta práctica, el frontend React consume datos de la API REST mediante `fetch` y los renderiza en una tabla HTML.

### Node.js + Express
Express es un framework minimalista para Node.js que facilita la creación de APIs REST. En esta práctica, el backend expone el endpoint `/api/estudiantes` que consulta la base de datos PostgreSQL y devuelve los registros en formato JSON.



## 4. Conocimientos previos

Para realizar esta práctica el estudiante necesita tener claros los siguientes temas:
- Comandos básicos de Linux (navegación de directorios, creación de archivos, edición con `cat`).
- Conceptos básicos de JavaScript y Node.js.
- Fundamentos de React (componentes funcionales, hooks `useState` y `useEffect`).
- Conceptos básicos de SQL (CREATE TABLE, INSERT, SELECT).
- Manejo del terminal (WSL en Windows o terminal de Linux/Mac).
- Conceptos básicos de redes (puertos, HTTP, JSON).

## 5. Objetivos a alcanzar

- Crear un backend REST con Node.js y Express que sirva datos de una entidad (Estudiantes) desde PostgreSQL.
- Crear un frontend React que consuma la API y muestre los datos en una tabla.
- Contenerizar ambas aplicaciones utilizando Dockerfiles individuales.
- Orquestar los tres contenedores (frontend, backend, base de datos) con Docker Compose.
- Verificar la comunicación correcta entre contenedores dentro de una red Docker.

## 6. Equipo necesario

- Computador con sistema operativo Windows 11 con WSL2 (Ubuntu 22.04) o Linux nativo.
- Docker Desktop instalado y con integración WSL habilitada.
- Docker Compose v2 (plugin integrado en Docker Desktop).
- Node.js v18 instalado en WSL (para crear los proyectos localmente antes de contenerizar).
- Navegador web (Chrome, Brave, Firefox).
- Conexión a internet (para descargar imágenes base de Docker Hub).

## 7. Material de apoyo

- Documentación oficial de Docker: https://docs.docker.com
- Documentación de Docker Compose: https://docs.docker.com/compose/
- Documentación de Express.js: https://expressjs.com
- Documentación de React: https://react.dev
- Documentación del driver `pg` para Node.js: https://node-postgres.com
- Guía de la asignatura – Semana 8.
- Repositorio de referencia: https://github.com/maguaman2/informe-tendencias

## 8. Procedimiento

**Paso 1: Crear la estructura de directorios del proyecto**

Se creó la carpeta principal `practica8` con dos subcarpetas: `backend` y `frontend`.

```bash
mkdir -p ~/practica8/{backend,frontend}
cd ~/practica8
```
<img width="687" height="52" alt="image" src="https://github.com/user-attachments/assets/eafe49d4-38c1-4574-adf2-dca43e83eefa" />

**Paso 2: Crear el backend Node.js + Express**

Dentro de `backend/` se inicializó un proyecto Node.js y se instalaron las dependencias necesarias (`express`, `pg`, `cors`).

```bash
cd ~/practica8/backend
npm init -y
npm install express pg cors
```

Se creó el archivo `index.js` con la lógica de la API. El backend incluye una función `waitForDB()` que reintenta la conexión a PostgreSQL hasta 10 veces con intervalos de 2 segundos, resolviendo el problema de que el backend se inicie antes de que la base de datos esté lista.

```javascript
async function waitForDB(retries = 10) {
  for (let i = 0; i < retries; i++) {
    try {
      await pool.query('SELECT 1');
      return;
    } catch (e) {
      await new Promise(r => setTimeout(r, 2000));
    }
  }
}
```

Al iniciar, el backend crea la tabla `estudiantes` si no existe e inserta datos de prueba.

**Paso 3: Crear el Dockerfile del backend**

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3001
CMD ["node", "index.js"]
```

**Paso 4: Crear el frontend React con Vite**

Dentro de `frontend/` se creó un proyecto React usando Vite v4 (compatible con Node.js 18):

```bash
cd ~/practica8/frontend
npm create vite@4 . -- --template react
npm install
```

Se modificó `src/App.jsx` para consumir la API y mostrar la tabla de estudiantes usando `useEffect` para llamar al endpoint al montar el componente.

**Paso 5: Crear el Dockerfile del frontend**

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 5173
CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]
```

El flag `--host 0.0.0.0` es indispensable para que Vite acepte conexiones desde fuera del contenedor.

**Paso 6: Crear el archivo docker-compose.yml**

Se definieron tres servicios: `db` (PostgreSQL 15), `backend` (Node.js) y `frontend` (React/Vite), todos conectados a la red interna `practica_net`.

```yaml
version: "3.8"
services:
  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: escuela
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: admin123
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks:
      - practica_net

  backend:
    build: ./backend
    environment:
      DB_HOST: db
    ports:
      - "3001:3001"
    depends_on:
      - db
    networks:
      - practica_net
    restart: on-failure

  frontend:
    build: ./frontend
    ports:
      - "5173:5173"
    depends_on:
      - backend
    networks:
      - practica_net

volumes:
  pgdata:

networks:
  practica_net:
```



**Paso 7: Instalar Docker Compose v2**

La versión instalada en el sistema (`docker-compose` v1.29.2) tenía un bug de compatibilidad con imágenes modernas (`KeyError: 'ContainerConfig'`). Se instaló el plugin v2:

```bash
DOCKER_CONFIG=${DOCKER_CONFIG:-$HOME/.docker}
mkdir -p $DOCKER_CONFIG/cli-plugins
curl -SL https://github.com/docker/compose/releases/download/v2.24.5/docker-compose-linux-x86_64 \
  -o $DOCKER_CONFIG/cli-plugins/docker-compose
chmod +x $DOCKER_CONFIG/cli-plugins/docker-compose
```

**Paso 8: Construir y levantar los contenedores**

```bash
cd ~/practica8
docker compose up --build
```
<img width="1333" height="628" alt="image" src="https://github.com/user-attachments/assets/5ebb9728-f2e8-4f63-b439-8e32a4016587" />

Docker construyó las imágenes del backend y frontend, descargó la imagen oficial de PostgreSQL y levantó los tres contenedores en la red `practica_net`.


**Paso 9: Verificar el estado de los contenedores**

```bash
docker ps
```

Se verificó que los tres contenedores están en estado `Up`:
- `practica8_db` – PostgreSQL escuchando en el puerto 5432 interno.
- `practica8_backend` – API REST en el puerto 3001.
- `practica8_frontend` – Vite en el puerto 5173.

**Paso 10: Probar la aplicación**

Se accedió a `http://localhost:5173` en el navegador y se verificó que la tabla de estudiantes se mostraba correctamente con los datos obtenidos desde la API.

Se verificó también la API directamente:

```bash
curl http://localhost:3001/api/estudiantes
```
<img width="875" height="883" alt="image" src="https://github.com/user-attachments/assets/908fef08-9eae-4fb1-a4dc-60bb1ce83f02" />

Respuesta:
```json
[
  {"id":1,"nombre":"Ana Torres","cedula":"0101234567","carrera":"Ingeniería en Sistemas","semestre":5,"promedio":"8.90"},
  {"id":2,"nombre":"Luis Pérez","cedula":"0107654321","carrera":"Ingeniería Civil","semestre":3,"promedio":"7.50"},
  ...
]
```

## 9. Resultados esperados

Al completar la práctica se obtiene una aplicación full stack completamente contenerizada:

- **Contenedor `db`**: PostgreSQL con la base de datos `escuela` y la tabla `estudiantes` con 5 registros de prueba. Los datos persisten gracias al volumen `pgdata`.

- **Contenedor `backend`**: API REST que expone el endpoint `GET /api/estudiantes` devolviendo los registros en formato JSON. Se puede verificar en `http://localhost:3001/api/estudiantes`.

- **Contenedor `frontend`**: Aplicación React que muestra una tabla con columnas ID, Nombre, Cédula, Carrera, Semestre y Promedio, consumiendo los datos del backend. Accesible en `http://localhost:5173`.

Los tres contenedores se comunican correctamente dentro de la red `practica_net` sin necesidad de conocer IPs, usando únicamente los nombres de servicio definidos en el `docker-compose.yml`.

*Figura 9-1. Tabla de estudiantes renderizada en el navegador desde datos obtenidos de la API REST.*

*Figura 9-2. Respuesta JSON de la API en `http://localhost:3001/api/estudiantes`.*

*Figura 9-3. Salida de `docker ps` mostrando los tres contenedores en estado Up.*

## 10. Bibliografía

- Docker Inc. (2024). *Docker Documentation*. https://docs.docker.com

- Docker Inc. (2024). *Docker Compose Overview*. https://docs.docker.com/compose/

- OpenJS Foundation. (2024). *Node.js Documentation*. https://nodejs.org/en/docs

- Strongloop / IBM. (2024). *Express.js Documentation*. https://expressjs.com

- Brianc. (2024). *node-postgres (pg) Documentation*. https://node-postgres.com

- Meta Open Source. (2024). *React Documentation*. https://react.dev

- Evan You. (2024). *Vite Documentation*. https://vitejs.dev

- PostgreSQL Global Development Group. (2024). *PostgreSQL 15 Documentation*. https://www.postgresql.org/docs/15/
