# Discovery Service

This module runs the Eureka Discovery Server used by services to register and discover each other.

Running locally

From the `discovery-service` folder:

```powershell
.\mvnw.cmd spring-boot:run
```

Build

```powershell
.\mvnw.cmd clean package -DskipTests
```

Notes

- If using Docker Compose and other services, start the discovery service early so other modules can register with it.
