# Plantilla-Spec-Driven-Development
Esta es una plantilla de Spec-Driven-Development para usar para cualquier proyecto


# ✅ Spec-Driven Development Template (IA Ready)

Esta plantilla sirve como base universal para cualquier proyecto (API, microservicio, app web, backend, etc.) usando **Spec-Driven Development** con ayuda de IA.

---

## 📌 1. Información General del Proyecto

```yaml
ProjectName: ""
Description: ""

Goal:
  - ""

Scope:
  Includes:
    - ""
  Excludes:
    - ""

TechStack:
  Backend: ""
  Frontend: ""
  Database: ""
  Deployment: ""
```

---

## 🎯 2. Requisitos Funcionales (Features)

```yaml
Features:
  - Name: ""
    Description: ""
    Priority: High | Medium | Low
```

---

## 🧠 3. Reglas de Negocio (Business Rules)

```yaml
BusinessRules:
  - Rule: ""
    Reason: ""
    Validation: ""
```

---

## 🗃️ 4. Modelo de Datos (Entities / Tables)

```yaml
Entities:
  - EntityName: ""
    TableName: ""
    Fields:
      - Name: ""
        Type: ""
        Required: true | false
        Constraints: ""
    Relationships:
      - Type: OneToMany | ManyToOne | OneToOne
        TargetEntity: ""
```

---

## 🌐 5. Contrato de API (Endpoints)

```yaml
API:
  BaseURL: "/api"

  Endpoints:
    - Method: GET | POST | PUT | DELETE
      Path: ""
      Description: ""

      Input:
        Params: []
        Body:
          - Field: ""
            Type: ""
            Required: true | false

      Output:
        StatusCodes:
          200: ""
          400: ""
          404: ""
          500: ""

      ExampleRequest: ""
      ExampleResponse: ""
```

---

## 🏛️ 6. Arquitectura del Sistema

```yaml
Architecture:
  Style: Clean Architecture | Hexagonal | MVC | Microservices

  Layers:
    Domain:
      Contains:
        - Entities
        - Business Rules

    Application:
      Contains:
        - Use Cases
        - DTOs

    Infrastructure:
      Contains:
        - Database Access
        - External Services

    Presentation:
      Contains:
        - Controllers
        - Routes
```

---

## 🧱 7. Casos de Uso (Use Cases)

```yaml
UseCases:
  - Name: ""
    Actor: ""
    Steps:
      - ""
    SuccessOutput: ""
    ErrorCases:
      - Condition: ""
        Response: ""
```

---

## ⚠️ 8. Manejo de Errores

```yaml
Errors:
  - Code: ""
    Message: ""
    When: ""
```

---

## 🧪 9. Testing Criteria (Criterios de Prueba)

```yaml
Testing:
  UnitTests:
    - ""

  IntegrationTests:
    - ""

  AcceptanceCriteria:
    - ""
```

---

## 🔐 10. Seguridad y Autenticación

```yaml
Security:
  Authentication: JWT | OAuth2 | None
  Authorization:
    Roles:
      - Role: ""
        Permissions:
          - ""
```

---

## 🚀 11. Deployment / Infraestructura

```yaml
Deployment:
  Environment: Development | Staging | Production

  Tools:
    - Docker
    - CI/CD

  Notes:
    - ""
```

---

## 📌 12. Checklist Final para IA

Antes de pedirle código a la IA:

```yaml
AIImplementationChecklist:
  - Spec is complete
  - Entities are defined
  - Business rules are clear
  - API contract is explicit
  - Error cases included
  - Testing expectations written
```

---

# ⭐ Prompt Final para Usar con ChatGPT

```text
Aquí está la especificación completa.
Genera el backend siguiendo Clean Architecture,
con TypeORM y SQL Server.
Incluye entidades, repositorios, casos de uso y controladores.
Respeta todas las reglas y validaciones.
```

---

