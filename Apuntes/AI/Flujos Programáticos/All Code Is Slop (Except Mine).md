---
tags:
  - ai
  - ai/flujos-programáticos
---
# All Code Is Slop (Except Mine)

**Lauren Tan (poteto) · AI Engineering Summit** · [Ver la charla](https://www.youtube.com/watch?v=ZZ19zhYnDKY&t=3662s)

> [!summary] Tesis
> Cuando los agentes multiplican el volumen de código, el reto de ingeniería es mantener o mejorar la calidad al mismo tiempo. Para Tan, la confianza se construye diseñando un entorno que facilite hacer cambios correctos, detecte errores repetidos y permita comprobar que el resultado cumple la intención.

## Dónde invertir para ganar confianza

Tan propone una pirámide invertida para ordenar el esfuerzo. Las dos primeras capas son deterministas y la última recoge las decisiones que requieren criterio. [01:03:27](https://www.youtube.com/watch?v=ZZ19zhYnDKY&t=3807s)

| Capa                       | Qué aporta                                                                                                             |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Código y arquitectura      | APIs que facilitan el uso correcto, límites entre módulos y ejemplos que merece la pena copiar.                        |
| Comprobaciones automáticas | Tipos, compilador, lint y pruebas para detectar incumplimientos de forma reproducible.                                 |
| Verificación               | Comprobar el comportamiento en ejecución y, cuando compense, verificar propiedades e invariantes con métodos formales. |
| Instrucciones escritas     | Reglas, skills y `AGENTS.md` para transmitir contexto y decisiones que requieren criterio.                             |
| Revisión humana            | Lo más caro y escaso                                                                                                   |


## El repositorio es un ejemplo que el agente imita

El código existente es una de las principales entradas del agente. Una solución provisional o una API obsoleta pueden parecer convenciones del proyecto y propagarse con cada cambio. Tan propone convertir las correcciones repetidas en restricciones del propio sistema. Un lint con un mensaje que indique cómo resolver el problema ayuda al agente a corregirlo sin que alguien tenga que señalarlo en cada PR. [01:04:23](https://www.youtube.com/watch?v=ZZ19zhYnDKY&t=3863s) · [01:10:20](https://www.youtube.com/watch?v=ZZ19zhYnDKY&t=4220s)

- **Encapsular APIs fáciles de usar mal.** Su equipo restringió `useEffect` en el código de producto y reservó su uso a puntos concretos del framework Dune. Así dejó de revisar el mismo mal uso en cada PR. [01:06:50](https://www.youtube.com/watch?v=ZZ19zhYnDKY&t=4010s)
- **Hacer visibles y comprobables los límites de arquitectura.** Separaron el proceso principal y el *renderer* de Electron en directorios explícitos y bloquearon los imports cruzados mediante lint y análisis de dependencias. [01:07:34](https://www.youtube.com/watch?v=ZZ19zhYnDKY&t=4054s)
- **Corregir la causa de los parches que se propagan.** En Cursor, los agentes añadían temporizadores y comentarios que justificaban cada caso. El patrón se extendió y perjudicó la fluidez de la aplicación. Tan también observa que una corrección puntual en Markdown puede acabar tratándose como una regla absoluta. [01:08:20](https://www.youtube.com/watch?v=ZZ19zhYnDKY&t=4100s)

## Dar al agente medios para comprobar su trabajo

- **Ejecutar la aplicación y aportar evidencia.** Su equipo revisa vídeos, capturas y diagramas. Un mapa de funcionalidades desde el punto de vista del usuario les da un vocabulario compartido. Herramientas como Chrome DevTools y CLIs reutilizables permiten repetir comprobaciones y reducen el consumo de tokens. [01:11:04](https://www.youtube.com/watch?v=ZZ19zhYnDKY&t=4264s)
- **Comprobar propiedades e invariantes.** El equipo experimenta con TLA+ para modelar notificaciones entre dispositivos, Lean para verificar propiedades de un algoritmo de virtualización y Bombadil para hacer pruebas de interfaz basadas en propiedades. Los diagramas de estados también ayudan a revisar si el agente entendió cómo debe comportarse el producto. [01:12:14](https://www.youtube.com/watch?v=ZZ19zhYnDKY&t=4334s) · [01:14:18](https://www.youtube.com/watch?v=ZZ19zhYnDKY&t=4458s)
- **Dedicar capacidad a verificar.** Tan dice que la mayor parte de sus tokens se destina a verificación. Su argumento es que los agentes abaratan prácticas de pruebas y verificación que antes podían resultar demasiado costosas de escribir y mantener. [01:13:15](https://www.youtube.com/watch?v=ZZ19zhYnDKY&t=4395s)

## Automatizar cuando el ciclo de desarrollo ya funciona

El orden que propone Tan es bloquear nuevas apariciones de un antipatrón, limpiar las existentes y reforzar la verificación antes de orquestar agentes a gran escala. Automatizar un ciclo que ya genera código deficiente amplifica el problema y encarece las correcciones. [01:16:35](https://www.youtube.com/watch?v=ZZ19zhYnDKY&t=4595s)

Como ejemplo, cuenta que su equipo llegó a publicar una versión estable casi a diario y desplegó unos 11.000 PR en un mes, con una tasa de reversiones cercana al 0,5 % y mejoras de rendimiento en arranque, escritura y navegación entre chats. También describe cómo, al preparar una versión, sus agentes ejercitan la aplicación, abren PR con correcciones y fusionan esos cambios automáticamente. Son cifras y prácticas que Tan atribuye a su equipo en la charla. [01:14:56](https://www.youtube.com/watch?v=ZZ19zhYnDKY&t=4496s) · [01:17:45](https://www.youtube.com/watch?v=ZZ19zhYnDKY&t=4665s)
