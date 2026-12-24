# MedBrain OS Documentation

This directory is the project documentation index. Repository-confirmed facts are separated from proposed designs; proposed items require team confirmation.

## Navigation

- [Integration documentation](integration/README.md)
- [Diagrams](diagrams/README.md)

## Integration areas

- [Overview](integration/overview/README.md)
- [Database](integration/database/README.md)
- [AI](integration/ai/README.md)
- [IoT](integration/iot/README.md)
- [Backend](integration/backend/README.md)
- [Project workflow and decisions](integration/project/README.md)

## Repository status

The repository confirms a Spring Boot backend, PostgreSQL configuration, JPA/Hibernate, Flyway, and an identity/authentication implementation. The Flyway migration present in the repository creates identity tables; clinical, AI, and IoT schema and behavior are not established by that migration. Package directories for other modules do not by themselves confirm implemented clinical, AI, or IoT functionality.
