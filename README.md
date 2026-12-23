# DevSecOps Java — ENSET

Application Spring Boot utilisée pour l’atelier DevSecOps du module Sécurité des applications.

## Prérequis

- Java 21
- Maven 3.9+
- Git

## Exécution locale

```bash
mvn clean verify
mvn spring-boot:run
```

L’application écoute sur `http://localhost:8080`.

## Tests de sécurité

```bash
mvn test
```

Les tests MockMvc vérifient les accès anonymes, USER et ADMIN. La ressource `/api/admin/**` exige explicitement le rôle `ADMIN`.

## Pipeline GitHub Actions

- `devsecops.yml` : tests Maven, contrôle d’accès et scan Trivy SCA/secret.
- `codeql.yml` : analyse statique CodeQL pour Java/Kotlin.

Le scan Trivy est configuré pour échouer en présence d’une vulnérabilité HIGH ou CRITICAL.
