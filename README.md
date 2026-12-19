# NarutoServer

A small REST API I built while learning Kotlin, Ktor, and Koin. It serves *Boruto* / *Naruto* characters (image, short bio, rating, power level, birthday, family, abilities, and nature types) in memory, shaped like the backend a mobile app would page through.

## Endpoints

| Request | Response |
| --- | --- |
| `GET /` | `Welcome to Boruto API!` |
| `GET /boruto/heroes?page=1` | One page of heroes (pages 1-5, three per page) with `prevPage` and `nextPage` |
| `GET /boruto/heroes/search?name=sa` | Case-insensitive substring search by name |
| `GET /images/<file>` | Character images (for example `/images/naruto.jpg`) |

All JSON responses follow this shape:

```json
{
  "success": true,
  "message": "Ok for page number: 1",
  "prevPage": null,
  "nextPage": 2,
  "heroes": [ { "id": 1, "name": "Sasuke", "image": "/images/sasuke.jpg", "...": "..." } ]
}
```

Invalid page parameters return `400` (not a number) or `404` (outside 1-5) with `success: false`.

## Stack

Kotlin 2.1, Ktor 3 (Netty), `kotlinx.serialization`, Koin, and Status Pages / Default Headers / Call Logging. Data lives in memory in `repository/HeroRepository.kt` (no database).

## Run it

You need JDK 17+.

```bash
git clone https://github.com/NinjaShadowBoy/NarutoServer.git
cd NarutoServer
chmod +x gradlew
./gradlew run          # listens on http://localhost:8080
```

Try `curl "http://localhost:8080/boruto/heroes?page=1"` or `curl "http://localhost:8080/boruto/heroes/search?name=sa"`.

Useful Gradle tasks: `./gradlew test`, `./gradlew buildFatJar`, `./gradlew buildImage`, and `./gradlew runDocker`.

## Notes and layout

- `src/main/kotlin/`: `Application.kt`, `di/`, `models/`, `plugins/`, `repository/`, `routes/`
- `src/main/resources/`: `application.yaml` (port/module config) and `images/`
- `problem.md`: notes on a Koin injection issue I hit while wiring up the routes
