# NarutoServer

A small REST API, built with Ktor, that serves characters from *Boruto* /
*Naruto*: Naruto, Sasuke, Sakura, Boruto, Sarada, Kawaki, Kakashi, Orochimaru
and more. Each hero comes with an image, a short bio, a rating and power
level, a birthday, family, abilities and nature types. It is the kind of
backend a mobile app would page through.

## Endpoints

| Method and path | What it returns |
|---|---|
| `GET /` | `Welcome to Boruto API!` |
| `GET /boruto/heroes?page=1` | One page of heroes (pages 1 to 5, three heroes each), with `prevPage` and `nextPage` |
| `GET /boruto/heroes/search?name=sa` | Heroes whose name contains the text, case-insensitive |
| `GET /images/<file>` | Hero pictures, for example `/images/naruto.jpg` |

Every JSON response has the same shape:

```json
{
  "success": true,
  "message": "Ok for page number: 1",
  "prevPage": null,
  "nextPage": 2,
  "heroes": [ { "id": 1, "name": "Sasuke", "image": "/images/sasuke.jpg", "...": "..." } ]
}
```

An invalid page number returns `400` (not a number) or `404` (outside 1 to 5)
with `success: false`.

## Tech

- Kotlin 2.1 and Ktor 3 (Netty engine)
- kotlinx.serialization for JSON
- Koin for dependency injection
- Status Pages, Default Headers and Call Logging plugins
- The hero data is held in memory in `repository/HeroRepository.kt`, so there
  is no database

## Run it

You need a JDK (17 or newer). Gradle is downloaded by the wrapper.

```bash
git clone https://github.com/NinjaShadowBoy/NarutoServer.git
cd NarutoServer
chmod +x gradlew       # macOS/Linux: the wrapper is not marked executable in git
./gradlew run          # Windows: gradlew.bat run
```

The server listens on http://localhost:8080 (set in
`src/main/resources/application.yaml`). Try:

```bash
curl "http://localhost:8080/boruto/heroes?page=1"
curl "http://localhost:8080/boruto/heroes/search?name=sa"
```

## Other Gradle tasks

| Task | What it does |
|---|---|
| `./gradlew test` | Run the tests in `src/test/kotlin/ApplicationTest.kt` |
| `./gradlew buildFatJar` | Build a self-contained JAR in `build/libs/` |
| `./gradlew buildImage` | Build a Docker image from the fat JAR |
| `./gradlew runDocker` | Run the server from that Docker image |

## Project layout

```
src/main/kotlin/
├── Application.kt   entry point, installs the plugins
├── di/              Koin module
├── models/          Hero and ApiResponse
├── plugins/         routing, serialization, status pages, headers, logging
├── repository/      the in-memory hero data and search
└── routes/          the endpoint handlers
src/main/resources/
├── application.yaml port and module configuration
└── images/          hero pictures
```

`problem.md` is a write-up of a Koin injection issue hit while building the
routes.
