# A 4 Meses de empezar Ankidemy

Cuando iniciamos este proyecto hace cuatro meses, teníamos una visión clara: crear un sistema que resolviera los problemas fundamentales del aprendizaje moderno mediante la aplicación de repetición espaciada a estructuras jerárquicas de conocimiento. La idea, inspirada en el trabajo de Justin Skycak sobre sistemas de conocimiento jerárquicos, parecía tanto prometedora como desafiante desde el punto de vista técnico.


### Los Retos Técnicos

**Arquitectura de Propagación de Créditos**
Uno de los mayores desafíos resultó ser la implementación del sistema de propagación de créditos. La idea parecía directa: cuando un estudiante domina un concepto avanzado, automáticamente se debe reforzar el conocimiento de sus prerequisitos. Sin embargo, diseñar un algoritmo que maneje esta propagación sin crear loops infinitos o sobre-reforzamiento demostró ser considerablemente más complejo.

Después de múltiples iteraciones, desarrollamos un sistema de límites inteligentes que aplica caps dinámicos basados en la estructura del grafo y el historial de aprendizaje del usuario.

**Visualización de Grafos Jerárquicos**
Crear un editor visual intuitivo para estructuras de conocimiento complejas presentó sus propios desafíos. Inicialmente subestimamos la complejidad de renderizar grafos con cientos de nodos manteniendo una interfaz responsive y fluida. La solución requirió optimizaciones cuidadosas en el renderizado, implementación de lazy loading, y un sistema de filtros dinámicos que permite a los usuarios navegar estructuras masivas sin perder el contexto.

**Escalabilidad del Backend**
Diseñar una API que maneje tanto la lógica de SRS como la gestión de grafos complejos mientras mantiene tiempos de respuesta bajos requirió múltiples refactorizaciones. La decisión de utilizar Go con Gin framework resultó acertada, pero el diseño de la base de datos PostgreSQL requirió 15+ tablas especializadas con índices cuidadosamente optimizados para queries complejas.

### Las Dificultades

**Complejidad Conceptual**
Uno de los mayores obstáculos fue comunicar la complejidad conceptual del sistema entre el equipo. La repetición espaciada tradicional es relativamente simple, pero añadir propagación de créditos, dependencias jerárquicas, y optimización automática de rutas de aprendizaje creó un espacio de problema que requería entendimiento profundo de múltiples dominios: algoritmos de grafos, psicología del aprendizaje, y diseño de experiencia de usuario.

**Alcance vs. Tiempo**
La tensión constante entre implementar todas las funcionalidades visionadas y mantener un cronograma realista fue quizás el reto más persistente. Características como el "Pool of Exercises" tuvo que ser diferida para futuras iteraciones.


### El Estado Actual

Después de cuatro meses, tenemos algo que genuinamente resuelve los problemas que nos propusimos abordar. El sistema PoC demuestra que:

- **La propagación de créditos funciona**: Reduce efectivamente la carga de repaso sin sacrificar retención
- **Las estructuras jerárquicas son navegables**: Los usuarios pueden crear y usar grafos complejos intuitivamente  
- **La experiencia se siente "viva"**: La interfaz logra esa sensación de dinamismo que considerábamos fundamental

La aplicación cumple sus funciones principales, pero aún faltan elementos cruciales para la experiencia completa: rutas de aprendizaje automatizadas, ejercicios con variables dinámicas, sistema para compartir rutas con otros usuarios, y la gamificación que sabemos es esencial para la adopción masiva.

### El Camino Adelante

El objetivo sigue siendo crear un sistema que haga del aprendizaje algo dinámico, eficiente y genuinamente satisfactorio. Tenemos la base tecnológica; ahora se trata de refinar la experiencia.