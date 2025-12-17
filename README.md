# 100 Mexas Dijeron – Web App

Aplicación web local para dinámicas de juego tipo *100 Mexicanos Dijeron*, pensada para ejecutarse en red local sin dependencia de internet.

El proyecto está diseñado para funcionar desde una sola máquina anfitriona y ser accedido por múltiples dispositivos conectados a la misma red.

---

## Características generales

- Aplicación web multipantalla
- Comunicación en tiempo real en red local
- Funcionamiento offline tras la primera carga
- Sin dependencias de servicios externos
- Soporte para múltiples dispositivos (móviles, tablets, laptops)
- Arquitectura separada entre cliente y servidor

---

## Estructura del proyecto

# 100MexasDijeron
- Node.js 18 o superior
- NPM o Yarn
- Navegador web moderno (Chrome, Safari, Firefox)

---

## Instalación


npm install
npm run play
Ejecución en entorno local
npm run play


Esto levantará:

El servidor local

La aplicación web

La app será accesible desde otros dispositivos conectados a la misma red utilizando la IP local del equipo anfitrión.

Acceso desde otros dispositivos

Conectar los dispositivos a la misma red Wi-Fi

Abrir un navegador

Ingresar la URL local del equipo anfitrión

Ejemplo:

http://<ip-local>:5173

Funcionamiento offline

La aplicación utiliza almacenamiento local para permitir su uso sin conexión a internet una vez cargada inicialmente.

No se realizan solicitudes a servicios externos.

Tecnologías utilizadas

Vite

React

TypeScript

Node.js

Socket.io

Service Workers (PWA)
