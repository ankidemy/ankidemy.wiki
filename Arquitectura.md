# Documentación de Arquitectura - Ankidemy

## Resumen

Ankidemy es una aplicación de aprendizaje adaptativo que implementa un sistema avanzado de repetición espaciada (SRS - Spaced Repetition System) para el estudio de conceptos y ejercicios. La aplicación permite crear dominios de conocimiento con definiciones y ejercicios interconectados mediante prerequisitos, facilitando un aprendizaje progresivo y optimizado.

## Arquitectura General

La aplicación sigue una arquitectura de tres capas con separación clara entre frontend, backend y base de datos:

- **Frontend**: Aplicación Next.js con React para la interfaz de usuario
- **Backend**: API REST desarrollada en Go con framework Gin
- **Base de Datos**: PostgreSQL para persistencia de datos
- **Containerización**: Docker para despliegue y desarrollo

## Tecnologías Principales

### Backend
- **Go** (Golang) - Lenguaje principal
- **Gin** - Framework web HTTP
- **GORM** - ORM para interacción con base de datos
- **JWT** - Autenticación basada en tokens
- **PostgreSQL** - Base de datos relacional

### Frontend
- **Next.js 15** - Framework React con SSR
- **React 19** - Biblioteca de UI
- **TypeScript** - Tipado estático
- **Tailwind CSS** - Framework de estilos
- **D3.js** - Visualización de grafos de conocimiento
- **MathJax** - Renderizado de fórmulas matemáticas

## Diagrama UML - Servidor (Backend)

![Diagrama UML del Servidor](Diagramas/uml-server.png)

### Descripción del Diagrama UML del Servidor

El backend implementa una arquitectura limpia con separación de responsabilidades en múltiples capas:

#### Capa de Enrutado y Middleware
- **main.go**: Punto de entrada de la aplicación que configura el servidor Gin, CORS, rutas y middleware
- **AuthMiddleware**: Valida tokens JWT y gestiona la autenticación
- **AdminRequired**: Middleware adicional para endpoints que requieren privilegios administrativos

#### Capa de Handlers (Controladores)
Los handlers procesan las peticiones HTTP y coordinan las operaciones:
- **UserHandler**: Gestión de usuarios (registro, login, perfil)
- **AuthHandler**: Autenticación y gestión de tokens
- **DomainHandler**: CRUD de dominios de conocimiento
- **DefinitionHandler**: Gestión de definiciones/conceptos
- **ExerciseHandler**: Gestión de ejercicios/problemas
- **GraphHandler**: Operaciones sobre el grafo de conocimiento
- **SRSHandler**: Sistema de repetición espaciada avanzado
- **ProgressHandler**: Sistema de progreso legado (compatibilidad)

#### Capa de Acceso a Datos (DAOs)
Los DAOs encapsulan la lógica de acceso a datos:
- **UserDAO**: Operaciones CRUD de usuarios
- **DomainDAO**: Persistencia de dominios
- **DefinitionDAO**: Gestión de definiciones con prerequisitos
- **ExerciseDAO**: Persistencia de ejercicios
- **GraphDAO**: Operaciones sobre grafos de conocimiento
- **SRSDAO**: Lógica compleja del sistema SRS
- **ProgressDAO**: Sistema de progreso legado

#### Capa de Modelos
Define las estructuras de datos principales:
- **User**: Información de usuarios y autenticación
- **Domain**: Dominios de conocimiento con privacidad configurable
- **Definition**: Conceptos/definiciones con prerequisitos
- **Exercise**: Ejercicios/problemas con verificación
- **NodeProgress**: Estado SRS de cada nodo por usuario
- **ReviewHistory**: Historial completo de revisiones

#### Servicios Especializados
- **SRS Algorithms**: Implementa algoritmos de repetición espaciada, propagación de créditos y optimización de revisiones
- **Credit Service**: Gestiona la propagación de créditos entre nodos relacionados
- **Review Optimization**: Optimiza el orden de revisión basado en impacto e interdependencias

## Diagrama UML - Cliente (Frontend)

![Diagrama UML del Cliente](Diagramas/uml-client.png)

### Descripción del Diagrama UML del Cliente

El frontend implementa una arquitectura basada en componentes con Next.js y React:

#### Capa de Páginas (App Router)
Las páginas principales de la aplicación:
- **app-page**: Página de inicio/landing
- **main-page**: Dashboard principal con dominios
- **dashboard-page**: Panel de control del usuario
- **study-page**: Interfaz de estudio con SRS
- **graph-page**: Visualización de grafos de conocimiento
- **profile-page**: Gestión de perfil de usuario
- **create-page**: Creación de dominios y contenido
- **explore-page**: Exploración de dominios públicos

#### Componentes de Navegación
- **Navbar**: Barra de navegación principal
- **Sidebar**: Panel lateral con navegación contextual
- **LeftPanel/RightPanel**: Paneles laterales específicos
- **LeftPanelToggle**: Control de visibilidad de paneles

#### Componentes de UI Core
Componentes reutilizables base:
- **Card**: Contenedores de contenido con variantes
- **Button**: Botones con diferentes estilos
- **Input**: Campos de entrada de datos
- **Tabs**: Navegación por pestañas

#### Componentes Especializados
Componentes específicos del dominio:
- **ExerciseView**: Visualización y resolución de ejercicios
- **DefinitionView**: Presentación de definiciones/conceptos
- **KnowledgeGraph**: Grafo interactivo de conocimiento (D3.js)
- **SubjectMatterGraph**: Grafo especializado por materia
- **NodeCreationModal**: Creación de nodos (definiciones/ejercicios)
- **StudyModeModal**: Configuración de sesiones de estudio
- **EnrollmentModal**: Inscripción en dominios

#### Componentes de Sistema SRS
- **SRSContext**: Context Provider para estado global SRS
- **ProgressDisplay**: Visualización de progreso de aprendizaje
- **StatusIndicator**: Indicadores de estado de nodos
- **CreditFlowOverlay**: Visualización de flujo de créditos

#### Capa de Servicios
- **api.ts**: Cliente HTTP principal para comunicación con backend
- **srs-api.ts**: API especializada para sistema SRS
- **types.tsx**: Definiciones de tipos TypeScript compartidos
- **utils.ts**: Utilidades y funciones auxiliares

#### Componentes de Utilidad
- **MathJaxWrapper**: Renderizado de fórmulas matemáticas
- **ToastNotification**: Sistema de notificaciones
- **TopControls**: Controles superiores de interfaz

## Diagrama Entidad-Relación de la Base de Datos

![Diagrama ER de la Base de Datos](Diagramas/er-db.png)

### Descripción del Diagrama Entidad-Relación

La base de datos implementa un diseño que soporta tanto el sistema legado como el sistema SRS avanzado:

#### Entidades Principales
- **users**: Información de usuarios con roles y permisos
- **domains**: Dominios de conocimiento con configuración de privacidad
- **definitions**: Conceptos/definiciones con posicionamiento en grafo
- **exercises**: Ejercicios/problemas con verificación automática y dificultad

#### Sistema de Prerequisites
- **node_prerequisites**: Tabla de relaciones que define prerequisitos entre nodos (definiciones y ejercicios) con pesos configurables

#### Sistema SRS Avanzado
- **user_node_progress**: Estado SRS por usuario y nodo, incluyendo factor de facilidad, intervalos, créditos acumulados y estado de aprendizaje
- **study_sessions**: Sesiones de estudio con duración y estadísticas
- **session_reviews**: Revisiones individuales dentro de sesiones con calidad y tiempo
- **review_history**: Historial completo de revisiones para análisis y estadísticas

#### Sistema Legado (Compatibilidad)
- **user_domain_progress**: Progreso general por dominio (sistema simple)
- **user_definition_progress**: Progreso individual por definición (Anki-style básico)
- **user_exercise_progress**: Progreso individual por ejercicio (sistema simple)

#### Características del Diseño
- **Escalabilidad**: Soporte para millones de revisiones con índices optimizados
- **Flexibilidad**: Sistema de prerequisitos con pesos para relaciones complejas
- **Compatibilidad**: Mantiene sistema legado para migración gradual
- **Integridad**: Claves foráneas y constraints para consistencia de datos
- **Auditabilidad**: Timestamps automáticos y historial completo de cambios

## Flujos de Datos Principales

### 1. Flujo de Autenticación
1. Usuario envía credenciales → AuthHandler
2. Validación en UserDAO → Base de datos
3. Generación de JWT → Respuesta al cliente
4. Cliente almacena token → Headers de requests subsequentes

### 2. Flujo de Estudio SRS
1. Cliente solicita revisiones debido → SRSHandler
2. Consulta nodos con algoritmo de optimización → SRSDAO
3. Presentación de contenido → ExerciseView/DefinitionView
4. Usuario responde → Envío de calidad de respuesta
5. Actualización de parámetros SRS → Propagación de créditos

### 3. Flujo de Creación de Contenido
1. Formulario de creación → DefinitionHandler/ExerciseHandler
2. Validación de permisos y prerequisitos → DAOs
3. Creación en base de datos → Actualización de grafo
4. Notificación de éxito → Actualización de UI

### 4. Flujo de Visualización de Grafo
1. Solicitud de grafo → GraphHandler
2. Consulta de nodos y relaciones → GraphDAO
3. Serialización a formato D3 → Respuesta JSON
4. Renderizado interactivo → KnowledgeGraph component

## Características Técnicas Destacadas

### Sistema de Repetición Espaciada (SRS)
- **Algoritmo SM-2 mejorado** con factor de facilidad adaptativo
- **Propagación de créditos** entre nodos relacionados
- **Optimización de orden de revisión** basada en impacto e interdependencias
- **Gestión de estados** (fresh → tackling → grasped → learned)

### Grafo de Conocimiento
- **Visualización interactiva** con D3.js y force simulation
- **Prerequisitos ponderados** para relaciones complejas
- **Navegación fluida** entre nodos relacionados
- **Posicionamiento persistente** de nodos en el espacio

### Seguridad y Autenticación
- **JWT con expiración** y refresh tokens
- **Middleware de autorización** por niveles
- **Validación de permisos** por recurso
- **Sanitización de datos** en todas las capas

### Rendimiento y Escalabilidad
- **Consultas optimizadas** con índices apropiados
- **Paginación** en endpoints con grandes datasets
- **Cacheo en cliente** para datos frecuentemente accedidos
- **Lazy loading** de componentes pesados

## Patrones de Diseño Implementados

### Backend
- **Repository Pattern**: DAOs abstraen el acceso a datos
- **Dependency Injection**: Inyección de dependencias en handlers
- **Middleware Pattern**: Pipeline de procesamiento de requests
- **Strategy Pattern**: Diferentes algoritmos SRS intercambiables

### Frontend
- **Component Composition**: Componentes reutilizables y composables
- **Context Pattern**: Estado global con React Context
- **Custom Hooks**: Lógica reutilizable encapsulada
- **Observer Pattern**: Actualizaciones reactivas de UI

## Consideraciones de Despliegue

### Desarrollo
- **Docker Compose** con servicios separados
- **Hot Reload** para desarrollo ágil
- **Variables de entorno** para configuración
- **Base de datos de desarrollo** con datos de prueba

### Producción
- **Containers optimizados** para cada servicio
- **Reverse proxy** para balanceo de carga
- **Base de datos administrada** con backups automáticos
- **Monitoring y logging** para observabilidad
