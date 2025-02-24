# Documentación Técnica: Ankidemy
## Introducción
Ankidemy es una plataforma diseñada para organizar y visualizar conceptos relacionados, facilitando el aprendizaje a través de grafos de conocimiento. La aplicación permite a los usuarios crear, conectar y estudiar conceptos organizados por temarios, utilizando un sistema de repaso espaciado para optimizar la retención del conocimiento.
## Diagrama Entidad-Relación
El modelo de datos de Ankidemy se basa en tres entidades principales: Usuario, Tema y Temario. Estas entidades se relacionan entre sí de manera que un usuario puede interactuar con el sistema en dos roles diferentes:
1. Como **diseñador/creador** de temas y ejercicios por temario
2. Como **alumno** que estudia los temarios

<div align="center">
  <img src="https://github.com/ankidemy/ankidemy/blob/main/Docs/Diagramas/Diagrama-ER.png" alt="Diagrama Entidad-Relación">
</div>

Las relaciones clave del modelo incluyen:
- Un usuario puede crear múltiples temarios
- Un usuario puede estudiar múltiples temarios
- Un temario contiene múltiples temas
- Los temas pueden tener relaciones jerárquicas entre sí
## Arquitectura del Sistema (UML)
La arquitectura general del sistema está compuesta por varios módulos que trabajan en conjunto para proporcionar la funcionalidad completa de la aplicación.

<div align="center">
  <img src="https://github.com/ankidemy/ankidemy/blob/main/Docs/Diagramas/Diagrama-Modulos.png" alt="Diagrama General de Módulos">
</div>

### Módulo 1: BD Administrador
Este módulo gestiona la conexión con la base de datos y proporciona las operaciones básicas CRUD (Crear, Leer, Actualizar, Eliminar) a los demás módulos del sistema.

<div align="center">
  <img src="https://github.com/ankidemy/ankidemy/blob/main/Docs/Diagramas/Modulo1.png" alt="Módulo BD Administrador">
</div>

### Módulo 2: Autenticación
Encargado de manejar el inicio de sesión de usuarios, verificando las credenciales e iniciando la sesión cuando corresponda.

<div align="center">
  <img src="https://github.com/ankidemy/ankidemy/blob/main/Docs/Diagramas/Modulo2.png" alt="Módulo Autenticación">
</div>

### Módulo 3: ED Temas y Jerarquía
Proporciona la estructura de datos para la gráfica de conocimientos y gestiona la transmisión de cambios entre la sesión del usuario y la base de datos.

<div align="center">
  <img src="https://github.com/ankidemy/ankidemy/blob/main/Docs/Diagramas/Modulo3.png" alt="Módulo ED Temas y Jerarquía">
</div>

### Módulo 4: Sesión de Estudio
Módulo principal para el modo de estudio. El objeto SesiónRevisión utiliza el ElectorTema para seleccionar ejercicios basándose en el avance del usuario y en el concepto de repetición espaciada.

<div align="center">
  <img src="https://github.com/ankidemy/ankidemy/blob/main/Docs/Diagramas/Modulo4.png" alt="Módulo Sesión de Estudio">
</div>

### Módulo 5: Compartir
Se encarga de la creación y compartición de Temarios entre usuarios.

<div align="center">
  <img src="https://github.com/ankidemy/ankidemy/blob/main/Docs/Diagramas/Modulo5.png" alt="Módulo Compartir">
</div>

### Módulo 6: Main
Punto de entrada al sistema implementado mediante la librería Gin de Go para establecer el servidor.

<div align="center">
  <img src="https://github.com/ankidemy/ankidemy/blob/main/Docs/Diagramas/Modulo6.png" alt="Módulo Main">
</div>

### Módulo 7: UI
Módulo encargado de la interfaz gráfica de usuario.

<div align="center">
  <img src="https://github.com/ankidemy/ankidemy/blob/main/Docs/Diagramas/Modulo7.png" alt="Módulo UI">
</div>


## Wireframes

A continuación se presentan los componentes principales de la interfaz de usuario de Ankidemy, diseñados para facilitar la interacción con el sistema.

### Landing Page / Login Page

La página principal de Ankidemy sirve tanto como landing page para usuarios no registrados como punto de acceso para usuarios existentes. 

![Screenshot from 2025-02-24 16-04-44](https://github.com/user-attachments/assets/51fecf78-9505-4c55-81ef-ad382ab3d9a9)

**Componentes principales:**
- **Título de la aplicación:** "Ankidemy" claramente visible en la parte superior central
- **Opciones de acceso:** Botones de "Identifícate" y "Regístrate" en la esquina superior derecha
- **Área de login:** Cuando el usuario hace clic en "Identifícate", aparecen dos campos para ingresar usuario y contraseña

![Screenshot from 2025-02-24 16-04-58](https://github.com/user-attachments/assets/2f0c60e3-3618-44ff-8b58-446cfbc8857b)

Cuando un usuario ha iniciado sesión, la interfaz muestra "Bienvenido, [nombre_usuario]" en lugar de las opciones de acceso.

### Página Principal (Dashboard)

Esta es la interfaz principal donde los usuarios interactúan con los conceptos y temarios.

![Screenshot from 2025-02-24 16-05-37](https://github.com/user-attachments/assets/1c4fc0fb-dacf-47b6-b9c8-aa9c64632616)

**Componentes principales:**
- **Panel lateral "Temarios":** Ubicado a la izquierda, muestra la lista de temarios disponibles (Álgebra, Cálculo, Física, Rust from scratch, etc.)
- **Botón "Comenzar Repaso":** Ubicado en la esquina superior izquierda, permite iniciar una sesión de estudio
- **Área principal:** Muestra el grafo de conocimientos con nodos (conceptos) y conexiones entre ellos
- **Herramientas de edición:** Botones para crear nodos nuevos (+) y establecer relaciones entre ellos (→)

### Vista de Nodo

Cuando un usuario selecciona un nodo específico del grafo, se muestra información detallada sobre ese concepto.

![Screenshot from 2025-02-24 16-06-03](https://github.com/user-attachments/assets/0d4ebd8d-34bc-46be-8f83-92f45ed9223f)


**Componentes principales:**
- **Panel de información:** Se abre a la derecha al seleccionar un nodo
- **Título del concepto:** Nombre del concepto seleccionado (ej. "Anillo Conmutativo")
- **Sección de notas:** Contiene la definición y explicación del concepto, incluyendo referencias bibliográficas
- **Sección de ejercicios:** Lista de ejercicios relacionados con el concepto, cada uno con su nivel de dificultad
- **Indicador visual:** El nodo seleccionado aparece resaltado en el grafo (ej. en color azul)

