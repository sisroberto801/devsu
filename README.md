# Bank Microservices

Microservicios Spring Boot para gestión bancaria con módulos `client` y `account`.

## Módulos

- **client** (puerto 8001): CRUD de clientes (`/api/clients`).
- **account** (puerto 8000): gestión de cuentas (`/api/accounts`) y transacciones (`/api/transactions`), más reportes de estado de cuenta por cliente y rango de fechas.

## Rest

- Cliente: http://localhost:8001
- Cuenta: http://localhost:8000

## Pruebas

Importa `collection_bank_postman.json` en Postman para probar los endpoints con datos de ejemplo.

## Author

Roberto Olguin
