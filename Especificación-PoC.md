# Especificación de Requisitos de Software
## Para Ankidemy - Versión PoC (Proof of Concept)

**Enlace a especificación MVP inicial:** [./especificaciones.md](./especificaciones.md)

Versión 2.0  
Preparado por Ankidemy Team  
Ankidemy  
Febrero 15, 2025  

## Historial de Revisiones
| Nombre         | Fecha          | Razón del Cambio           | Versión |
|---------------|---------------|-----------------------------|----------|
| Ankidemy Team | 11/02/2025    | Versión inicial del documento | 1.0      |
| Ankidemy Team | 15/02/2025    | Actualización para PoC implementado | 2.0      |

## 1. Introducción

### 1.1 Propósito
Este documento especifica los requisitos funcionales y no funcionales del sistema Ankidemy en su versión PoC (Proof of Concept), basado en la implementación actual que demuestra la viabilidad técnica del concepto de aprendizaje con repetición espaciada para estructuras jerárquicas de conocimiento.

### 1.2 Alcance del Producto
Ankidemy PoC es una aplicación web funcional que implementa:
- Sistema completo de autenticación y gestión de usuarios
- Creación y gestión de dominios de conocimiento con control de privacidad
- Editor visual de grafos para estructuras jerárquicas de conocimiento
- Sistema SRS (Spaced Repetition System) avanzado con propagación de créditos
- Interfaz de estudio interactiva con seguimiento de progreso
- API RESTful completa para integración y extensibilidad

### 1.3 Audiencia Prevista
Este documento está dirigido a:
- Stakeholders que evalúan la viabilidad del concepto
- Desarrolladores que continuarán el desarrollo hacia el MVP
- Inversores potenciales que necesitan entender las capacidades técnicas
- Usuarios beta que probarán el sistema PoC

## 2. Descripción General

### 2.1 Perspectiva del Producto
Ankidemy PoC es una aplicación web completa desarrollada con:
- **Frontend**: Next.js 14 con TypeScript, TailwindCSS y React
- **Backend**: API REST en Go con Gin framework
- **Base de datos**: PostgreSQL con esquema optimizado para SRS
- **Autenticación**: JWT-based con middleware de seguridad
- **Arquitectura**: Cliente-servidor con API stateless

### 2.2 Funciones Principales Implementadas
- ✅ **Autenticación completa**: Registro, login, gestión de sesiones con JWT
- ✅ **Gestión de dominios**: Creación, edición, configuración de privacidad (público/privado)
- ✅ **Sistema de nodos jerárquicos**: Definiciones y ejercicios con prerequisitos ponderados
- ✅ **Editor visual de grafos**: Interfaz drag-and-drop para crear y editar estructuras de conocimiento
- ✅ **Sistema SRS avanzado**: Algoritmo de repetición espaciada con propagación de créditos entre nodos
- ✅ **Interfaz de estudio**: Modos de repaso con retroalimentación inmediata
- ✅ **Seguimiento de progreso**: Análisis detallado de desempeño y estadísticas
- ✅ **Sistema de importación**: Carga masiva de contenido desde archivos JSON
- ✅ **API RESTful**: 45+ endpoints documentados para todas las funcionalidades

### 2.3 Características de Usuario Implementadas
- **Estudiantes**: Pueden inscribirse en dominios públicos, estudiar con SRS y ver su progreso
- **Creadores de contenido**: Pueden crear dominios privados/públicos y diseñar rutas de aprendizaje completas
- **Administradores**: Tienen acceso completo al sistema y pueden gestionar usuarios y contenido

### 2.4 Entorno Operativo Actual
- **Aplicación web**: Accesible desde navegadores modernos (Chrome, Firefox, Safari, Edge)
- **Deployment**: Docker containerizado con docker-compose para desarrollo y producción
- **Base de datos**: PostgreSQL 13+ con esquemas optimizados
- **Servidor**: Aplicación Go compilada que sirve API REST en puerto 8080
- **Cliente**: Aplicación Next.js en puerto 3000 con SSR/SSG

### 2.5 Restricciones de Diseño Implementadas
- **Arquitectura modular**: Separación clara entre frontend, backend y base de datos
- **Escalabilidad**: Diseño stateless que permite escalado horizontal
- **Seguridad**: Autenticación JWT, validación de entrada, control de acceso basado en roles
- **Performance**: Optimizaciones de base de datos, caching en memoria, lazy loading

## 3. Requisitos de Interfaz Implementados

### 3.1 Interfaz de Usuario
- ✅ **Dashboard principal**: Vista de dominios disponibles y progreso personal
- ✅ **Editor de grafos visual**: Interfaz intuitiva con herramientas de creación/edición de nodos
- ✅ **Panel de navegación**: Sidebar con filtros, búsqueda y herramientas de visualización
- ✅ **Interfaz de estudio**: Modal de estudio con diferentes tipos de ejercicios y retroalimentación
- ✅ **Panel de estadísticas**: Visualización de progreso, métricas de aprendizaje y calendario de repasos
- ✅ **Sistema de notificaciones**: Toast notifications para feedback inmediato
- ✅ **Diseño responsivo**: Optimizado para desktop y móvil con TailwindCSS

### 3.2 Interfaces de Software
- ✅ **API RESTful**: 45+ endpoints organizados por módulos (auth, domains, definitions, exercises, srs)
- ✅ **Autenticación JWT**: Sistema seguro con tokens de acceso y middleware de verificación
- ✅ **Base de datos relacional**: PostgreSQL con 15+ tablas optimizadas para SRS
- ✅ **Sistema de archivos**: Soporte para importación de archivos JSON con validación
- ✅ **WebSocket potencial**: Preparado para funcionalidades en tiempo real

## 4. Características del Sistema Implementadas

### 4.1 Gestión de Conocimiento
- ✅ **Nodos de definición**: Conceptos teóricos con descripción, notas y referencias
- ✅ **Nodos de ejercicio**: Problemas prácticos con enunciado, pistas y verificación automática
- ✅ **Sistema de prerequisitos**: Relaciones jerárquicas con pesos configurables
- ✅ **Posicionamiento visual**: Coordenadas X,Y para layout personalizado en el grafo
- ✅ **Importación masiva**: Carga de estructuras completas desde archivos JSON
- ✅ **Control de privacidad**: Dominios públicos (acceso libre) y privados (solo propietario)

### 4.2 Sistema de Ejercicios
- ✅ **Múltiples tipos**: Soporte para ejercicios verificables y no verificables
- ✅ **Niveles de dificultad**: Sistema de 5 niveles (1-5) para ajustar algoritmo SRS
- ✅ **Retroalimentación inmediata**: Validación de respuestas con feedback visual
- ✅ **Pistas dinámicas**: Sistema de ayudas contextuales durante el estudio
- ✅ **Tracking temporal**: Medición de tiempo de respuesta para optimizar algoritmos

### 4.3 Optimización de Aprendizaje (Sistema SRS Avanzado)
- ✅ **Algoritmo de repetición espaciada**: Implementación mejorada del algoritmo SM-2
- ✅ **Propagación de créditos**: Sistema único que propaga el aprendizaje a nodos relacionados
- ✅ **Estados de nodo**: 7 estados (New, Learning, Young, Mature, etc.) para seguimiento granular
- ✅ **Priorización inteligente**: Algoritmo que ordena repasos por urgencia y dependencias
- ✅ **Adaptación personal**: Ajuste automático basado en desempeño individual
- ✅ **Métricas avanzadas**: Factor de facilidad, intervalos dinámicos, análisis de patrones

## 5. Requisitos No Funcionales Implementados

### 5.1 Rendimiento
- ✅ **Tiempo de respuesta**: <2 segundos para la mayoría de operaciones
- ✅ **Optimización de queries**: Índices de base de datos y queries optimizadas
- ✅ **Caching**: Sistema de caché en memoria para datos frecuentemente accedidos
- ✅ **Paginación**: Implementada en endpoints que manejan grandes volúmenes de datos
- ✅ **Lazy loading**: Carga bajo demanda de componentes pesados en el frontend

### 5.2 Seguridad
- ✅ **Autenticación JWT**: Tokens seguros con expiración configurable
- ✅ **Middleware de autorización**: Verificación de permisos en cada endpoint protegido
- ✅ **Validación de entrada**: Sanitización y validación de todos los inputs del usuario
- ✅ **Control de acceso**: Sistema de roles (user, admin) con permisos granulares
- ✅ **Hashing de contraseñas**: Bcrypt para almacenamiento seguro de credenciales
- ✅ **CORS configurado**: Control de acceso para requests cross-origin

### 5.3 Usabilidad
- ✅ **Interfaz intuitiva**: Diseño moderno con UX optimizada para flujos de aprendizaje
- ✅ **Feedback visual**: Indicadores de estado, progreso y notificaciones en tiempo real
- ✅ **Navegación fluida**: SPA con routing del lado del cliente para experiencia nativa
- ✅ **Accesibilidad básica**: Estructura semántica y contraste de colores adecuado
- ✅ **Diseño responsivo**: Adaptado para móviles, tablets y desktop

### 5.4 Mantenibilidad
- ✅ **Código modular**: Separación clara de responsabilidades en ambos frontend y backend
- ✅ **TypeScript**: Tipado estático para reducir errores y mejorar mantenibilidad
- ✅ **Documentación API**: Documentación completa de todos los endpoints
- ✅ **Esquemas de base de datos**: Estructura bien documentada con comentarios
- ✅ **Containerización**: Docker para consistency entre entornos de desarrollo y producción

### 5.5 Escalabilidad
- ✅ **Arquitectura stateless**: API sin estado para permitir escalado horizontal
- ✅ **Database pooling**: Gestión eficiente de conexiones a base de datos
- ✅ **Separación de responsabilidades**: Frontend y backend completamente desacoplados
- ✅ **Configuración por entorno**: Variables de entorno para diferentes deployments

## 6. Implementación Técnica

### 6.1 Stack Tecnológico
- **Frontend**: Next.js 14, TypeScript, React 18, TailwindCSS
- **Backend**: Go 1.21+, Gin framework, GORM ORM
- **Base de datos**: PostgreSQL 13+
- **Autenticación**: JWT con middleware personalizado
- **Deployment**: Docker + Docker Compose
- **Testing**: Implementado para componentes críticos del backend

### 6.2 Estructura de Base de Datos
- **15+ tablas principales**: users, domains, definitions, exercises, node_prerequisites, user_nodes, study_sessions, reviews, etc.
- **Sistema SRS**: Tablas especializadas para seguimiento de progreso y propagación de créditos
- **Índices optimizados**: Para queries frecuentes y joins complejos
- **Constraints de integridad**: FK constraints y validaciones a nivel de DB

### 6.3 API Endpoints Implementados
- **Auth**: `/api/auth/*` - 4 endpoints para autenticación completa
- **Users**: `/api/users/*` - 3 endpoints para gestión de usuarios
- **Domains**: `/api/domains/*` - 8 endpoints para CRUD de dominios
- **Definitions**: `/api/definitions/*` - 6 endpoints para gestión de definiciones
- **Exercises**: `/api/exercises/*` - 6 endpoints para gestión de ejercicios
- **SRS**: `/api/srs/*` - 12 endpoints para sistema de repetición espaciada
- **Graph**: `/api/domains/*/graph` - Endpoints para visualización de grafos

## 7. Funcionalidades Únicas del PoC

### 7.1 Sistema de Propagación de Créditos
Implementación única en el mercado que propaga automáticamente el progreso de aprendizaje:
- **Créditos hacia prerequisitos**: Cuando se aprende un concepto, se refuerza automáticamente sus prerequisitos
- **Límites inteligentes**: Sistema de caps para evitar sobre-reforzamiento
- **Algoritmo adaptativo**: Ajusta la propagación basado en la estructura del grafo

### 7.2 Editor Visual de Grafos
- **Drag & drop**: Interfaz visual para crear y editar estructuras de conocimiento
- **Posicionamiento manual**: Los usuarios pueden organizar visualmente sus grafos
- **Visualización de dependencias**: Enlaces visuales entre nodos con indicadores de peso
- **Filtros dinámicos**: Filtrado por tipo de nodo, estado SRS, y otros criterios

### 7.3 Sistema de Estados SRS
Implementación de 7 estados granulares para seguimiento preciso:
- **New**: Nodos nunca estudiados
- **Learning**: En proceso de aprendizaje inicial
- **Young**: Recientemente aprendidos (intervalos cortos)
- **Mature**: Conocimiento consolidado (intervalos largos)
- **Relearning**: En proceso de re-aprendizaje después de olvido
- **Suspended**: Temporalmente pausados
- **Buried**: Ocultos del flujo normal de estudio

## 8. Limitaciones Conocidas del PoC

### 8.1 Limitaciones Técnicas
- **Concurrencia**: No optimizado para más de 50 usuarios concurrentes
- **Almacenamiento**: Sin CDN para archivos multimedia pesados
- **Backup**: Sistema básico de backup sin redundancia
- **Monitoreo**: Logging básico sin sistema de métricas avanzado

### 8.2 Limitaciones Funcionales
- **Tipos de ejercicio**: Limitado a texto, sin soporte nativo para multimedia
- **Colaboración**: Sin funcionalidades colaborativas en tiempo real
- **Analytics avanzados**: Métricas básicas sin machine learning
- **Integración externa**: Sin APIs de terceros (LMS, LTI, etc.)

### 8.3 Próximos Pasos hacia MVP
- **Escalabilidad**: Optimización para 1000+ usuarios concurrentes
- **Tipos de contenido**: Soporte para imágenes, audio, video, LaTeX avanzado
- **Colaboración**: Funcionalidades de equipo y compartición en tiempo real
- **Analytics**: Dashboard avanzado con insights impulsados por IA
- **Mobile apps**: Aplicaciones nativas para iOS y Android
- **Integración**: APIs para LMS externos y herramientas educativas

## 9. Conclusiones del PoC

### 9.1 Objetivos Alcanzados ✅
- **Viabilidad técnica**: Demostrada completamente
- **Concepto de usuario**: Validado con interfaz funcional
- **Algoritmo SRS**: Implementado y funcionando con propagación de créditos
- **Arquitectura escalable**: Base sólida para crecimiento futuro
- **Stack tecnológico**: Tecnologías modernas y mantenibles

### 9.2 Valor Diferencial Demostrado
- **Propagación de créditos**: Funcionalidad única no disponible en competidores
- **Estructuras jerárquicas**: Optimizado específicamente para conocimiento con prerequisitos
- **Editor visual**: Herramienta intuitiva para crear rutas de aprendizaje complejas
- **SRS granular**: Sistema de estados más detallado que implementaciones tradicionales

### 9.3 Preparación para MVP
El PoC establece una base sólida para el desarrollo del MVP, con:
- Arquitectura probada y escalable
- Core business logic implementado y testado
- Interfaz de usuario validada
- Stack tecnológico robusto y moderno
- Documentación técnica completa

## Apéndices

### Apéndice A: Glosario
- **SRS (Spaced Repetition System)**: Sistema de repetición espaciada para optimizar la retención
- **Propagación de Créditos**: Algoritmo que refuerza prerequisitos al aprender conceptos avanzados
- **Nodo**: Unidad básica de conocimiento (definición o ejercicio)
- **Dominio**: Colección organizada de nodos relacionados temáticamente
- **Grafo de Conocimiento**: Representación visual de las relaciones entre nodos

### Apéndice B: Métricas del PoC
- **Líneas de código**: ~15,000 líneas (8,000 Go + 7,000 TypeScript/React)
- **Endpoints API**: 45+ endpoints funcionales
- **Tablas de BD**: 15 tablas principales + auxiliares
- **Componentes React**: 50+ componentes modulares
- **Tiempo de desarrollo**: 3 meses con equipo de 2 desarrolladores

### Apéndice C: Enlaces de Referencia
- **API Documentation**: [./API.md](./API.md)
- **API Cheatsheet**: [./API-Cheatsheet.md](./API-Cheatsheet.md)
- **Project Structure**: [./tree.txt](./tree.txt)
- **Especificación MVP Original**: [./especificaciones.md](./especificaciones.md)