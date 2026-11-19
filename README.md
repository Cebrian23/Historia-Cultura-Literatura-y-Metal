# ECE I: Historia, Cultura, Literatura y Metal

Aplicación Full Stack de consulta que conecta contenidos históricos, culturales y literarios con canciones y álbumes de rock y heavy metal. Está formada por un frontend web con **Deno Fresh/Preact** y una **API REST en TypeScript sobre Deno**.

## Índice

- [Resumen del proyecto](#resumen-del-proyecto)
- [Arquitectura](#arquitectura)
- [Frontend — Deno Fresh](#frontend--deno-fresh)
- [Backend — API REST TypeScript](#backend--api-rest-typescript)
- [Componentes y módulos principales](#componentes-y-módulos-principales)
- [Instalación y ejecución local](#instalación-y-ejecución-local)
- [Variables de entorno](#variables-de-entorno)
- [API REST](#api-rest)
- [Estructura de los proyectos](#estructura-de-los-proyectos)
- [Despliegue](#despliegue)
- [Autoría](#autoría)

## Resumen del proyecto

La aplicación permite explorar personas, acontecimientos, organizaciones, monumentos, heráldica, libros, escritores, leyendas, mitos y festividades, y descubrir la música relacionada con esos temas. Sus pantallas permiten listar, consultar el detalle y aplicar filtros por texto, fecha, rango temporal, país o fecha de festividad, según el dominio.

Características técnicas destacadas:

- Rutas basadas en archivos y renderizado en servidor mediante handlers de Fresh.
- Islas Preact para formularios y selección interactiva de filtros.
- API HTTP de solo lectura implementada con `Deno.serve`.
- Tipos de datos TypeScript por dominio.
- Persistencia MongoDB mediante el driver oficial `mongodb`.

## Arquitectura

El frontend contiene rutas, layout, componentes e islas. Sus handlers solicitan la información a la API con Axios y renderizan el resultado; las islas usan estado local de Preact para dirigir al usuario a las rutas de búsqueda. El backend centraliza el enrutado en `main.ts`, consulta colecciones MongoDB y delega la composición de cada respuesta en transformadores de `utilities/`.

```mermaid
flowchart LR
  U[Usuario] --> FE[Front End: <br/> Deno Fresh + Preact]
  FE -->|Peticiones HTTP| API[API Rest: <br/> Deno + TypeScript]
  API --> |Envío de datos| DB[(MongoDB)]
  API --> |Petición de datos| DB
  DB --> |Devolución de datos| API
  API --> |Devolución de datos| FE
```

Responsabilidades:

| Capa | Responsabilidad |
| --- | --- |
| `Front_End` | Navegación, vistas, filtros, carga de datos y presentación de relaciones. |
| `Back_End/main.ts` | Enrutado HTTP, lectura de parámetros y selección de consultas. |
| `Back_End/utilities` | Transformación de documentos y resolución de entidades relacionadas. |
| MongoDB | Persistencia de entidades musicales, históricas, culturales y sus referencias. |

La URL de API actualmente está codificada en las rutas del frontend como `https://ece-i-back-end.onrender.com`.

## Frontend — Deno Fresh

### Tecnologías y organización

El frontend usa Deno, Fresh `1.7.3`, Preact `10.22.0`, TypeScript y Axios. Los estilos globales residen en `static/styles.css`. `main.ts`, `dev.ts`, `fresh.config.ts` y `fresh.gen.ts` configuran e inician Fresh.

- `routes/`: Rutas basadas en archivos; los detalles (`[id].tsx`), resultados de filtros y listados incluyen handlers que llaman a la API.
- `routes/_layout.tsx`: Layout común con `Head` y `Footer`.
- `islands/Pages`: Menús interactivos por dominio.
- `islands/Forms`: Formularios reutilizables de nombre, fecha, rango, país, siglo y festividad; emplean `useState`/`useEffect`.
- `components/`: Presentación de detalles, colecciones y datos resumidos.
- `types/`: Tipos de datos del frontend para las respuestas de API.

### Navegación y funcionalidades

La portada explica el objetivo de recomendar canciones y álbumes según la temática seleccionada. La cabecera navega por eventos, personas, organizaciones, literatura, heráldica, leyendas, mitos, festividades y monumentos. Las páginas de selección derivan a listados, filtros y páginas de detalle. Los componentes de entidad muestran relaciones como canciones, álbumes, bandas, vídeos u otras entidades cuando los tipos de datos las aportan.

Las llamadas Axios se ejecutan en los handlers de las rutas de Fresh, por lo que los datos se obtienen antes del renderizado de la página.

## Backend — API REST TypeScript

### Diseño interno

`main.ts` define un único handler asíncrono, comprueba `req.method`, interpreta `pathname` y `searchParams`, y se publica con `Deno.serve({ port: 4000 }, handler)`. Solo atiende rutas `GET`; las rutas o métodos no resueltos terminan en `404 Path not found`.

`db/conection.ts` crea el cliente MongoDB, exige `MONGO_URL`, se conecta a la base `Historical-Music` y exporta las colecciones `Bands`, `Albums`, `Songs`, `Writers`, `Books`, `Events`, `Organizations`, `People`, `Heraldries`, `Legends`, `Miths`, `Festivities` y `Monuments`.

Los tipos distinguen documentos de persistencia (`*DB`), entidades y datos de respuesta (`Peticion_*` o versiones `*_Short`). Los transformadores de `utilities/` reciben documentos y colecciones, resuelven referencias y generan respuestas enriquecidas. Por ejemplo, un evento puede incluir personas, organizaciones, canciones y álbumes relacionados.

### Validación y errores

Las rutas validan la presencia de los parámetros necesarios y convierten los identificadores con `ObjectId`. La implementación lanza `Error` ante parámetros ausentes.

## Componentes y módulos principales

| Área | Elementos | Responsabilidad |
| --- | --- | --- |
| Layout | `Head`, `Footer`, `_layout.tsx` | Estructura y navegación común. |
| Interacción | `islands/Pages/*`, `islands/Forms/*` | Selección de filtros y construcción de la navegación a resultados. |
| Detalle | `*_Component.tsx`, `Videos_Components.tsx` | Representación de entidades y datos relacionados. |
| Colecciones | `Component_Songs`, `Component_Books`, `Component_Albums_I/II`, `Short_*` | Listados y representaciones compactas reutilizables. |
| API | `main.ts` | Handler y enrutado REST de lectura. |
| Datos | `db/conection.ts` | Conexión y colecciones MongoDB. |
| Dominio | `types/**` | Modelos de persistencia, entidades y respuestas. |
| Composición | `utilities/**` | Transformación y resolución de relaciones por dominio. |

## Instalación y ejecución local

### Requisitos

- Deno 2.x. El Dockerfile del frontend usa `denoland/deno:2.9.8`; el backend usa la imagen `denoland/deno:latest`.
- MongoDB accesible para ejecutar el backend y una URI válida en `MONGO_URL`.

### Backend

```powershell
cd Back_End
$env:MONGO_URL = "mongodb+srv://<usuario>:<contrasena>@<cluster>/<base>"
deno run --allow-net --allow-env --allow-read --allow-ffi main.ts
```

La API escucha en `http://localhost:4000`. También existe `deno task dev`, que inicia Deno en modo observación con `--allow-net`; dado que la conexión lee una variable de entorno, puede requerir permisos adicionales de entorno en función de cómo se ejecute Deno.

### Frontend

```powershell
cd Front_End
deno task start
```

Fresh resuelve las dependencias declaradas en `deno.json` al ejecutar las tareas. El Dockerfile expone el puerto `8000`; Fresh se sirve habitualmente en ese puerto. Tareas disponibles:

```powershell
deno task check
deno task build
deno task preview
deno task manifest
```

## Variables de entorno

| Variable | Servicio | Propósito | Estado |
| --- | --- | --- | --- |
| `MONGO_URL` | Backend / MongoDB | URI que utiliza `MongoClient` para conectarse. | Obligatoria |

Ejemplo de `.env.example`:

```dotenv
MONGO_URL=mongodb+srv://<usuario>:<password>@<cluster>/<base>
```

## API REST

Base local: `http://localhost:4000`. Todas las rutas implementadas son `GET`, devuelven JSON con estado `200` cuando se resuelven y usan parámetros de consulta. Una ruta no reconocida responde `404` con `Path not found`.

| Recurso | Ruta | Parámetros | Resultado |
| --- | --- | --- | --- |
| Música | `/band/id`, `/album/id`, `/song/id` | `id` | Banda, álbum o canción por `ObjectId`. |
| Eventos | `/events` | — | Todos los eventos. |
|  | `/event/id` | `id` | Evento por id. |
|  | `/events/name` | `name` | Eventos por nombre. |
|  | `/events/limit_start_date`, `/events/start_date` | `year`, `ac_dc` | Desde fecha inicial. |
|  | `/events/limit_end_date`, `/events/end_date` | `year`, `ac_dc` | Hasta fecha final. |
|  | `/events/double_date` | `year_a`, `ac_dc_1`, `year_b`, `ac_dc_2` | Eventos entre límites de inicio y fin. |
| Personas | `/people` | — | Todas las personas. |
|  | `/person/id` | `id` | Persona por id. |
|  | `/people/complete_name` | `name`, `surname` opcional | Búsqueda por nombre y apellido. |
|  | `/people/nickname` | `nickname` | Búsqueda por apodo. |
|  | `/people/limit_birth_date`, `/people/birth_date` | `year`, `ac_dc` | Desde nacimiento. |
|  | `/people/limit_death_date`, `/people/death_date` | `year`, `ac_dc` | Hasta fallecimiento. |
|  | `/people/double_date` | `year_a`, `ac_dc_1`, `year_b`, `ac_dc_2` | Rango de nacimiento/fallecimiento. |
| Organizaciones | `/organizations` | — | Todas las organizaciones. |
|  | `/organization/id` | `id` | Organización por id. |
|  | `/organizations/name` | `name` | Búsqueda por nombre. |
|  | `/organizations/limit_creation_date`, `/organizations/creation_date` | `year`, `ac_dc` | Desde creación. |
|  | `/organizations/limit_dissolution_date`, `/organizations/dissolution_date` | `year`, `ac_dc` | Hasta disolución. |
|  | `/organizations/double_date` | `year_a`, `ac_dc_1`, `year_b`, `ac_dc_2` | Rango de creación/disolución. |
| Heráldica | `/heraldries`, `/heraldry/id`, `/heraldries/name` | — / `id` / `name` | Listado y filtros. |
| Monumentos | `/monuments`, `/monument/id`, `/monuments/name`, `/monuments/country_in` | — / `id` / `name` / `country_in` | Listado filtros. |
| Literatura | `/books`, `/book/id`, `/writer/id`, `/books/title` | — / `id` / `id` / `title` | Libros, detalle de libro o escritor y título. |
|  | `/books/publish_date`, `/books/limit_min_date`, `/books/limit_max_date` | `year` | Fecha exacta, mínimo o máximo de publicación. |
|  | `/books/double_date` | `year_a`, `year_b` | Rango de publicación. |
| Leyendas y mitos | `/legends`, `/legend/id`, `/legends/name`; `/miths`, `/mith/id`, `/miths/name` | — / `id` / `name` | Listado y filtros. |
| Festividades | `/festivities`, `/festivity/id`, `/festivities/name`, `/festivities/date` | — / `id` / `name` / `month`, `day` | Listado y filtros. |

Ejemplos:

```http
GET /events/start_date?year=1815&ac_dc=d.C
GET /people/complete_name?name=Nombre&surname=Apellido
GET /festivities/date?month=Octubre&day=12
GET /book/id?id=<ObjectId>
```

Una respuesta de evento sigue el tipo de dato `Peticion_Event`; de forma representativa:

```json
{
  "id": "<ObjectId>",
  "name": "<nombre>",
  "start_date": { "normal_date": { "year": 1815, "ac_dc": "d.C" } },
  "people_involved": [],
  "organizations_involved": [],
  "talked_about_in_song": [],
  "talked_about_in_album": []
}
```

Los campos opcionales y los valores concretos dependen de los documentos almacenados.

## Estructura de los proyectos

```text
Front_End/
├── components/
│   ├── Components_Data/       # Componentes para el mostrado de datos
│   ├── Shorter_Data/          # Componentes para el mostrado de datos
│   └── Layouts/               # Cabecera y pie
├── islands/
│   ├── Forms/                 # Filtros interactivos
│   └── Pages/                 # Selectores por dominio
├── routes/                    # Páginas, handlers y rutas dinámicas
├── static/                    # Estilos y recursos públicos
├── types/                     # Tipos de datos
├── deno.json
├── Dockerfile
├── dev.ts
└── main.ts

Back_End/
├── db/conection.ts            # Cliente y colecciones MongoDB
├── types/                     # Tipos de datos
│   ├── festivity/
│   ├── history/
│   ├── legend/
│   ├── literature/
│   └── music/
├── utilities/                 # Transformadores por tipos de datos
├── main.ts                    # Handler y rutas REST
├── deno.json
├── Dockerfile
└── package.json
```

## Despliegue

A través de los siguientes enlaces se puede acceder tanto al backend como al frontend, ambos desplegados en Render:

- `Front_End`: https://ece-i-front-end.onrender.com
- `Back_End`: https://ece-i-back-end.onrender.com

## Autoría
Proyecto desarrollado como parte de la asignatura de Evaluación de las Capacidades en la Empresa I (ECE I) - Universidad de Nebrija 2025-2026.

Copyright (c) 2025 Miguel Ángel Cebrián.