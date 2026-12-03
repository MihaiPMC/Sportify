# Sportify

Sportify manages a sports tournament. It provides pages for players, teams, games, and tournament fixtures. The web app uses Java 17, Spring Boot, Thymeleaf, and MySQL.

![Sportify homepage with shortcuts for players, teams, and games](docs/home.webp)

## Run locally

Install Java 17, Maven, and Docker Compose. From the repository root, enter the application directory, set local database passwords, and start MySQL.

```sh
cd SummerCampChampionship
export MYSQL_PASSWORD='choose-a-local-user-password'
export MYSQL_ROOT_PASSWORD='choose-a-different-local-root-password'
docker compose up -d
```

Once MySQL accepts connections, run `mvn spring-boot:run` in the same terminal and open [localhost:8080](http://localhost:8080). The default database is `testdb` and the app connects as `user`. Spring Boot can also read a custom database URL or user via `SPRING_DATASOURCE_URL` and `SPRING_DATASOURCE_USERNAME`.

The application code, templates, and static assets are in `SummerCampChampionship/src/main/`.
