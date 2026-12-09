# buenprecioco

El portal de **Buen Precio CO**: un destino único para los canales del proyecto, con la
divulgación de afiliado y la política de privacidad.

No es solo un "link in bio". Existe porque tres cosas lo exigen:

- **Instagram deja un solo enlace en la bio.** Sin un destino único, hay que elegir un
  canal y esconder los demás.
- **Pinterest no aprueba una app de desarrollador sin una URL de política de privacidad
  accesible.** Sin esta página, no hay acceso Standard, y sin acceso Standard los pines
  creados por API solo los ve su autor.
- **La divulgación de afiliado necesita un sitio permanente.** Las Guías de la FTC
  (16 CFR 255) y la Ley 1480 de 2011 piden que la relación comercial esté declarada
  donde el lector pueda encontrarla, no solo enterrada en un pie de publicación.

## Estructura

| Archivo | Para qué |
|---|---|
| `index.html` | El portal: marca, divulgación visible y los canales |
| `privacidad.html` | Privacidad y divulgación completas (Ley 1581, Ley 1480, FTC) |

Dos archivos estáticos, sin dependencias, sin build y sin analítica. Se sirve con GitHub
Pages desde `main`.

## Los canales

Los enlaces salen marcados **Pronto** hasta que la cuenta existe de verdad. Un enlace que
promete un canal vacío gasta la única visita que esa persona iba a hacer.
