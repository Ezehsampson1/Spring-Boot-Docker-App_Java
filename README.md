# Spring Boot Docker App

A simple Spring Boot REST API containerized with Docker using a multi-stage build.

## 📁 Project Structure

```
springboot-docker-app/
├── src/
│   └── main/
│       ├── java/com/example/app/
│       │   ├── Application.java       # App entry point
│       │   └── AppController.java     # REST endpoints
│       └── resources/
│           └── application.properties # App configuration
├── Dockerfile                         # Multi-stage Docker build
├── pom.xml                            # Maven dependencies & build
├── .gitignore                         # Files excluded from Git
└── README.md                          # Project documentation
```

## 🚀 Getting Started

### Prerequisites

- [Java 17+](https://adoptium.net/)
- [Maven 3.9+](https://maven.apache.org/)
- [Docker](https://docs.docker.com/get-docker/)
- [Git](https://git-scm.com/)

### Run Locally (without Docker)

```bash
# Build the project
mvn clean package -DskipTests

# Run the JAR
java -jar target/springboot-docker-app-0.0.1-SNAPSHOT.jar
```

Visit: http://localhost:8080

### Run with Docker

```bash
# Build the Docker image (multi-stage build)
docker build -t springboot-docker-app .

# Run the container
docker run -p 8080:8080 springboot-docker-app
```

Visit: http://localhost:8080

## 🛣️ API Endpoints

| Method | Endpoint  | Description         |
|--------|-----------|---------------------|
| GET    | `/`       | Returns hello world |
| GET    | `/health` | Health check        |

## 🐳 Why Multi-Stage Docker Build?

The Dockerfile uses two stages:

- **Stage 1 (builder)** — uses the full Maven + JDK image to compile and package the app into a JAR
- **Stage 2 (runner)** — uses a lightweight JRE-only Alpine image to run the JAR

This keeps the final image small and production-ready.

## 🛠️ Built With

- [Java 17](https://adoptium.net/)
- [Spring Boot 3.2](https://spring.io/projects/spring-boot)
- [Maven](https://maven.apache.org/)
- [Docker](https://www.docker.com/)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).