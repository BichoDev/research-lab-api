# Análisis Técnico del Protocolo HTTP y su Aplicación en APIs Web

**Autor:** Vicente Díaz  
**Institución:** Bootcamp Desarrollo Full Stack Generation  
**Fecha:** 3 de noviembre de 2025  

---

## Introducción

El protocolo HTTP (HyperText Transfer Protocol) constituye la base de la comunicación en la web moderna. Su comprensión es fundamental para el desarrollo de APIs y sistemas cliente-servidor, dado que define cómo los datos son solicitados, enviados y respondidos entre aplicaciones.

Este documento analiza en profundidad los conceptos asociados a HTTP, su versión segura HTTPS, los métodos más utilizados, los códigos de estado y la estructura de las cabeceras, todo con un enfoque técnico y aplicado al contexto de las APIs RESTful.

---

## 1. Diferencia entre HTTP y HTTPS

**HTTP** es un protocolo de transferencia de hipertexto que permite la comunicación entre un cliente y un servidor. Sin embargo, transmite los datos en texto plano, lo que implica riesgos de interceptación.

**HTTPS** (HyperText Transfer Protocol Secure) añade una capa de seguridad mediante **SSL/TLS**, que cifra la información intercambiada.

### Funcionamiento del cifrado SSL/TLS

1. El cliente se conecta al servidor y solicita una conexión segura.
2. El servidor envía su certificado digital.
3. El cliente verifica su autenticidad.
4. Se establece una clave compartida temporal que cifra la comunicación.

**Ventajas de HTTPS:**
- Cifrado de extremo a extremo.  
- Verificación de identidad.  
- Protección contra ataques de intermediario (Man-in-the-Middle).

**Ejemplo visual:**  
![Candado HTTPS](\research-lab-api\images\candadohttp.jpg)

**Riesgos de no usar HTTPS:** los navegadores marcan el sitio como “No seguro”, y los datos enviados pueden ser interceptados.

---

## 2. Puertos de Comunicación

Un **puerto** es una puerta lógica de acceso en una red que permite el intercambio de información entre aplicaciones o servicios. Cada protocolo usa un puerto específico para identificar su tipo de tráfico.

| Puerto | Protocolo / Servicio | Descripción |
| :----: | :------------------- | :----------- |
| 80 | HTTP | Comunicación web sin cifrar |
| 443 | HTTPS | Comunicación cifrada SSL/TLS |
| 21 | FTP | Transferencia de archivos |
| 22 | SSH | Acceso remoto seguro |
| 25 | SMTP | Envío de correos electrónicos |
| 3306 | MySQL | Conexión a bases de datos MySQL |
| 8080 | HTTP alternativo | Usado comúnmente para entornos de prueba |

**Ejemplo visual:**  
![Diagrama de Puertos](\research-lab-api\images\Flujo-http-response.png)

---

## 3. Códigos de Estado HTTP

Los **códigos de estado HTTP** informan al cliente sobre el resultado de su solicitud.

| Categoría | Rango | Descripción | Ejemplo |
| :-------- | :---- | :----------- | :------- |
| 1xx – Informativos | 100–199 | El servidor recibió la solicitud y continúa procesándola. | 100 Continue |
| 2xx – Éxito | 200–299 | Solicitud procesada correctamente. | 200 OK |
| 3xx – Redirección | 300–399 | El recurso fue movido o redirigido. | 301 Moved Permanently |
| 4xx – Error del Cliente | 400–499 | Error en la solicitud del cliente. | 404 Not Found |
| 5xx – Error del Servidor | 500–599 | Fallo interno en el servidor. | 500 Internal Server Error |

**Códigos clave:**
- `200 OK`: solicitud exitosa.  
- `404 Not Found`: recurso no encontrado.  
- `500 Internal Server Error`: fallo del servidor.

**Uso en diagnóstico:**  
Permiten identificar rápidamente si el error proviene del cliente (4xx) o del servidor (5xx), facilitando la depuración de APIs.

---

## 4. Métodos HTTP

Los **métodos HTTP** indican la acción que se desea ejecutar sobre un recurso.

| Método | Descripción | Operación CRUD | Ejemplo |
| :----- | :----------- | :------------- | :------- |
| GET | Solicita datos de un recurso. | Read | `GET https://jsonplaceholder.typicode.com/users` |
| POST | Envía datos para crear un nuevo recurso. | Create | `POST https://jsonplaceholder.typicode.com/posts` |
| PUT | Actualiza completamente un recurso existente. | Update | `PUT https://jsonplaceholder.typicode.com/posts/1` |
| DELETE | Elimina un recurso. | Delete | `DELETE https://jsonplaceholder.typicode.com/posts/1` |

**Métodos adicionales:**
- **PATCH:** modifica parcialmente un recurso.  
- **HEAD:** obtiene encabezados sin cuerpo de respuesta.  
- **OPTIONS:** muestra los métodos permitidos por el servidor.

**Diagrama:**  
![Métodos HTTP](\research-lab-api\images\modeloApiRest.webp)

---

## 5. Cabeceras (Headers)

Las **cabeceras HTTP** contienen información adicional sobre una solicitud o respuesta. Permiten definir el tipo de contenido, autenticación o idioma, entre otros.

| Header | Ejemplo | Descripción |
| :------ | :------- | :----------- |
| Content-Type | application/json | Tipo de contenido enviado |
| Authorization | Bearer 123abc | Token o credencial de acceso |
| User-Agent | Mozilla/5.0 | Información del cliente |
| Accept | */* | Tipos de respuesta aceptados |

**Ejemplo de solicitud:**

```http
GET /users HTTP/1.1
Host: jsonplaceholder.typicode.com
Content-Type: application/json
Authorization: Bearer 123abc
User-Agent: Mozilla/5.0
```

**Diagrama:**  
![Cabeceras HTTP](\research-lab-api\images\request-headers.svg)

---

## Conclusiones y Reflexión Personal

Como estudiante del Bootcamp de Desarrollo Full Stack Generation, comprendía los fundamentos de HTTP de manera general, pero esta investigación me permitió afianzar los conceptos técnicos detrás de la comunicación entre cliente y servidor.  
El análisis del cifrado SSL/TLS y de los códigos de estado resultó especialmente relevante, ya que constituyen la base de la seguridad y estabilidad de las aplicaciones web.

Considero que el dominio del protocolo HTTP es indispensable para cualquier desarrollador moderno, especialmente al crear y consumir APIs RESTful. Comprender sus mecanismos garantiza no solo eficiencia, sino también confianza y protección de los datos de los usuarios.

---

## Fuentes Consultadas

- [MDN Web Docs - HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [W3Schools - HTTP Tutorial](https://www.w3schools.com/tags/ref_httpmethods.asp)

---

© 2025 Vicente Díaz | Bootcamp Desarrollo Full Stack Generation
