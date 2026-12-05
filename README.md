# Tienda virtual

E-commerce full-stack: tienda para clientes y panel de administración, con un frontend en Angular y una API REST en Spring Boot.

![Angular](https://img.shields.io/badge/Angular_18-DD0031?style=flat-square&logo=angular&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3.3-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Java](https://img.shields.io/badge/Java_17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Azure](https://img.shields.io/badge/Azure_Static_Web_Apps-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)

## Funcionalidades

**Clientes**: registro e inicio de sesión, detalle de producto, carrito, historial de pedidos y perfil.

**Administración**: panel con productos, categorías, pedidos y carritos.

## Arquitectura

```
backend/                 # Spring Boot 3.3 · Java 17 · JPA · PostgreSQL
└── pack/
    ├── user/            # cada módulo: Controller, Service, Repository, DTOs y Mapper
    ├── product/
    ├── order/
    └── pay/
frontend/e-commerce/     # Angular 18 con SSR (@angular/ssr)
└── src/app/
    ├── routes/          # páginas de cliente y de administración
    ├── components/      # navbar, header, footer, banner…
    └── utils/           # sesión, validadores, pipes
```

## Cómo ejecutarlo

```bash
# Backend: la conexión a PostgreSQL se lee de variables de entorno
export DB_PASSWORD=tu_contraseña            # obligatoria
export DB_USERNAME=postgres                 # opcional (por defecto: postgres)
export DB_URL=jdbc:postgresql://localhost:5432/tienda  # opcional
cd backend && ./mvnw spring-boot:run

# Frontend
cd frontend/e-commerce && npm install && npm start
```

El despliegue está configurado con GitHub Actions hacia Azure Static Web Apps (`.github/workflows/`).
