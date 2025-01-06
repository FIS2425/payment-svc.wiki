# **Equipo 2: María García Cáceres y Manuel Sánchez Jiménez**

**Leyenda de Equipos**:

- Equipo 1: Antonio Rodríguez Ruiz y Álvaro González Frías
- Equipo 2: María García Cáceres y Manuel Sánchez Jiménez
- Equipo 3: Álvaro Bernal Caunedo y Adrián Romero Flores
- Equipo 4: Carlos Baquero Villena y Aitor Rodríguez Dueñas
- Equipo 5: Daniel Arriaza Arriaza y Rafael González Castillero

## **Nivel de acabado**
| Categoría                          | Nivel de Acabado | 1-10 |
|------------------------------------|------------------|------|
| Microservicio Individual           |         |   |
| Aplicación Completa                |                  |      |


## **Descripción del API Rest**
**Descripción general**
El **API REST de Payment Service** está diseñado para gestionar pagos y crear clínicas. 
La informacion relativa a este microservicio se encuentra disponible en [Documentacion](https://github.com/FIS2425/payment-svc/blob/develop/openapi.md)


## **Endpoints principales**

| Method | Path | Description |
| --- | --- | --- |
| DELETE | /deleteClinic/{id} | Delete a clinic by ID |
| GET | /clinics/{id} | Get a clinic by ID |
| GET | /payments/{id} | Get a payment by ID |
| GET | /clinics | Retrieve all clinics |
| GET | /payments | Retrieve all payments |
| GET | /plans | Retrieve all plans |
| GET | /plans/{id} | Retrieve a plan by ID |
| POST | /payments | Process a payment |
| POST | /clinics | Register a new clinic |
| PUT | /clinics/{id} | Update a clinic by ID |
| GET | /payments/clinic/id | Retrieve all payments by clinic ID|

## **Requisitos del microservicio**

**Criterio**|**Cumplido**|**Evidencia**|
| --- | --- | --- |
|API REST: GET, POST, PUT y DELETE|[✅]|[API](https://github.com/FIS2425/payment-svc/blob/develop/openapi.md)|
|Autenticación|[✅]|[Middleware](https://github.com/FIS2425/authorization-svc/tree/main/src)|
|Frontend|[✅]|[Frontend](https://github.com/FIS2425/frontend/tree/main)|
|Desplegado y accesible|[✅] |(meter url)|
|Versionado|[✅]|[API YAML](https://github.com/FIS2425/payment-svc/blob/develop/openapi.yaml)|
|Documentación de la API|[✅]|[API](https://github.com/FIS2425/payment-svc/blob/develop/openapi.md)|
|MongoDB|[✅]|[Conexión](https://github.com/FIS2425/payment-svc/blob/develop/src/config/index.js)|
|Validación de los datos|[✅]|[Validación](https://github.com/FIS2425/payment-svc/blob/develop/src/schemas/Clinic.js)|
|GitFlow|[✅]|[Github](https://github.com/FIS2425/payment-svc/tree/develop)|
|Github Actions|[✅]|[Actions](https://github.com/FIS2425/payment-svc/actions)|
|Docker|[✅]|[Imagen](https://hub.docker.com/r/cloudmedix/payment)|
|Pruebas de componente|[✅]|[Pruebas](https://github.com/FIS2425/paymentsvc/blob/develop/tests/integration/controllers/clinicController.test.js)|
|Pruebas de integración con la BDD|[ x ]|[Pruebas](meter url)|

### **Microservicio Avanzado**

**Característica**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Frontend con rutas y navegación|[x]|Captura de una vista|
|Pruebas en interfaz de usuario|[ ]||
|Materialized view para otros microservicios|[]|[]|
|Cachés u optimización de acceso a datos|[]|[]()|
|Consumo de API externa|[x]|[Stripe](meter url)|
|Autenticación JWT|[x]|[Middleware](meter url)|
|Circuit breaker|[x]|[CircuitBreaker](meter url)|
|Serverless adicional|[ ]||
|Gestión de capacidad (throttling, toggles)|[ ]||
### **Aplicación Básica[](#aplicación-básica)**
[](#aplicación-básica)

|<a name="user-content-aplicación-básica"></a>**Criterio**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Integración completa entre microservicios|[ ]||
|Frontend común que integre los frontends de microservicios|[ ]||
|Pruebas de integración entre microservicios en CI/CD|[ ]||
|Uso de un API Gateway avanzado|[ ]||
|Sistema de comunicación asíncrona|[ ]||
|Mecanismo de deshacer transacciones distribuidas|[ ]||
|Customer Agreement documentado|[ ]||
|Presentación de 30 minutos|[ ]||
### **Aplicación Avanzada[](#aplicación-avanzada)**
[](#aplicación-avanzada)

|<a name="user-content-aplicación-avanzada"></a>**Característica**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Análisis de capacidad en Customer Agreement|[ ]||
|Estudio de costes para cada plan|[ ]||
|Documentación de API con Swagger (OpenAPI)|[ ]||
|3+ características de aplicación avanzada|[ ]||
||||
### **Hasta 5 puntos**


|<a name="user-content-hasta-5-puntos"></a>**Criterio**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Microservicio mínimo|[x]|Mostrado previamente|
|CA de la aplicación con > 2 planes y con API externa|[x]|Enlace|
|Doc de Resumen del microservicio|[x]|Contenido en la wiki|
|Vídeo del microservicio o app funcionando|[x]|Enlace al vídeo|
|Presentación de 30 minutos por grupo|[x]|Enlace al pdf|
### **Hasta 7 puntos[](#hasta-7-puntos)**
[](#hasta-7-puntos)

|<a name="user-content-hasta-7-puntos"></a>**Criterio**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Aplicación básica|[ x ]|Mostrado previamente|
|3 Microservicio avanzado|[x]|Mostrado previamente|
### **Hasta 9 puntos[](#hasta-9-puntos)**
[](#hasta-9-puntos)

|<a name="user-content-hasta-9-puntos"></a>**Criterio**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|20 pruebas implementadas (escenarios positivos y negativos)|[x]|[Pruebas](https://github.com/FIS2425/appointment-svc/blob/main/tests/unit/controllers/appointmentController.test.js)|
|API-REST con OpenAPI|[x]|[Doc](https://github.com/FIS2425/appointment-svc/blob/main/openapi.yaml)|
|5 Microservicio avanzado|[x]|Mostrado previamente|
|3 Aplicación avanzada|[x]|Mostrado previamente|
### **Hasta 10 puntos[](#hasta-10-puntos)**
[](#hasta-10-puntos)

|<a name="user-content-hasta-10-puntos"></a>**Criterio**|**Cumplido**|**Evidencia**|
| :-: | :-: | :-: |
|Feature toggles|[ ]||
|6 Microservicio avanzado|[x]|Mostrado previamente|
|4 Aplicación avanzada|[x]|Mostrado previamente|
## **Clockify**

## **Enlace al vídeo**
