# Lab 11 Git : Containerisation d'une application Spring Boot avec Docker

Dépôt : `https://github.com/lahsainiyassine/lab11-git`

Application Spring Boot (`HelloController` exposant `/hello` et `/greet` avec `${GREETING:Bonjour}`), packagée en JAR exécutable et containerisée via un `Dockerfile` multi-stage (`maven:3.9-eclipse-temurin-17` → `eclipse-temurin:17-jre-alpine`) et `.dockerignore`.

## Commandes principales

```bash
.\mvnw.cmd clean package
java -jar target\demo-0.0.1-SNAPSHOT.jar --GREETING=Salut
docker build -t spring-boot-demo:2.0 .
```

## Captures d'écran d'exécution

### 1. Build JAR et tests d'intégration (`mvnw clean package`)
![Build JAR et tests d'intégration (`mvnw clean package`)](screenshots/01-maven-package-et-tests.png)

### 2. Appels HTTP live `/hello` et `/greet` avec variable `GREETING`
![Appels HTTP live `/hello` et `/greet` avec variable `GREETING`](screenshots/02-endpoints-hello-et-greet-live.png)

### 3. `Dockerfile` multi-stage optimisé et `.dockerignore`
![`Dockerfile` multi-stage optimisé et `.dockerignore`](screenshots/03-dockerfile-multistage.png)
