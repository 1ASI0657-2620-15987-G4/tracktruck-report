<p align="center">
  <img src="./assets/images/shared/logo_upc.png" alt="Logo UPC" width="200"/>
</p>

<h1 align="center">Universidad Peruana de Ciencias Aplicadas</h1>
<h2 align="center">Carrera de Ingeniería de Software</h2>

<h3 align="center">1ASI0657</h3>

<h3 align="center">Fundamentos de Arquitectura de Software </h3>
<h3 align="center">15987</h3>

<h1 align="center">Informe de Trabajo Final</h1>

<h3 align="center">Docente</h3>
<h2 align="center">Wilder Aurelio Vega Calero</h2>

<h3 align="center">Equipo</h3>
<h2 align="center">LogiGo</h2>

<h3 align="center">Proyecto</h3>
<h2 align="center">TrackTruck</h2>

<h2 align="center">Integrantes</h2>

<table align="center">
  <tr>
    <th>Código</th>
    <th>Apellidos y Nombres</th>
  </tr>
  <tr>
    <td>U20241E406</td>
    <td>Loa Rojas, Jean Franck</td>
  </tr>
  <tr>
    <td>U20221C803</td>
    <td>Rocca Leon, Anhelo Rodrigo</td>
  </tr>
  <tr>
    <td>U202019498</td>
    <td>Fernandez Garfias, Alexander Piero</td>
  </tr>
  <tr>
    <td>U202213553</td>
    <td>De Las Casas Latour, Sebastián</td>
  </tr>
  <tr>
    <td>U20201f051</td>
    <td>Aldair Joaquin Ramos Aguirre</td>
  </tr>
</table>

<h3 align="center">Periodo 202620</h3>


<h2 align="center">Registro de Versiones del Informe</h2>

| Versión | Fecha      | Autor | Descripción de modificación                                                                                                                                                                                                                                                              |
|---------|------------|-------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| AV1     | 07-09-2026 | LogiGo | Creación del informe. Inclusión de los Capítulos I, II y III, junto con el avance del diseño arquitectónico del Capítulo IV.                                                                                                                                                                                              |

<div style="page-break-after: always;"></div>

<h2 align="center">Project Report Collaboration Insights</h2>

![Project Report Collaboration Insights AV1](./assets/images/shared/report_av1.png)

**AV1.** Para la AV1, la elaboración del informe se centró en desarrollar los contenidos establecidos en la rúbrica, incluyendo la presentación de la startup y del producto, el proceso Lean UX, el análisis de competidores, las entrevistas, el Needfinding y la especificación de requisitos mediante User Stories, Impact Map y Product Backlog. Todos los integrantes participaron en la elaboración y revisión del informe, coordinándose mediante reuniones presenciales y reuniones virtuales por Discord, además del uso de GitHub para gestionar y consolidar los avances realizados.

![Project Report Collaboration Insights TB1](./assets/images/shared/report_av1.png)

**TB1.** Para TB1, el equipo distribuyó el trabajo de las cinco iteraciones ADD: estructura global del sistema; envíos y operaciones de almacén; planificación inteligente y asignación de recursos; ejecución de viajes, seguimiento y entrega; y facturación, historial y análisis operacional. Los integrantes coordinaron la definición de responsabilidades, contratos, vistas arquitectónicas y decisiones de diseño, revisando su relación con las historias de usuario y los atributos de calidad. Asimismo, se desarrolló el Sprint 1, que presentó el avance inicial del backend con C# y ASP.NET Core y del frontend móvil con Kotlin y Jetpack Compose. Esta entrega incluyó la organización de los proyectos, el desarrollo de los primeros componentes y pantallas y la documentación de sus avances. GitHub permitió consolidar el código y el informe, mientras que los tableros de trabajo y las reuniones del equipo facilitaron la distribución y revisión de las tareas.

![Project Report Collaboration Insights AV1](./assets/images/shared/report_av2.png)

**AV2.** Para la AV2, el equipo concentró su trabajo en el Sprint 2, dando continuidad al avance presentado en TB1. Se ampliaron y mejoraron las funcionalidades del backend y de la aplicación móvil, avanzando en el consumo de las API, la navegación, la gestión del estado y las validaciones. También se revisaron las pruebas unitarias y de integración del backend, las pruebas instrumentadas de la app y los escenarios de aceptación documentados. La coordinación entre los integrantes permitió resolver observaciones, consolidar los cambios y mantener actualizados el informe y el Product Backlog. Al cierre de este avance, el backend y la app se encontraban cerca de su finalización, con las funcionalidades restantes distribuidas entre los Sprints 3, 4 y 5. Se mantuvo el uso de GitHub, los tableros de trabajo y las reuniones de coordinación para integrar y revisar los aportes del equipo.

<div style="page-break-after: always;"></div>

## Contenido

- [Student Outcome](#student-outcome)
- [Capítulo I: Introducción](#capítulo-i-introducción)
    - [1.1. Startup Profile](#11-startup-profile)
        - [1.1.1. Descripción de la Startup](#111-descripción-de-la-startup)
        - [1.1.2. Perfiles de integrantes del equipo](#112-perfiles-de-integrantes-del-equipo)
    - [1.2. Solution Profile](#12-solution-profile)
        - [1.2.1. Nombre del producto](#121-nombre-del-producto)
        - [1.2.2. Antecedentes y problemática](#122-antecedentes-y-problemática)
        - [1.2.3. Lean UX Process](#123-lean-ux-process)
            - [1.2.3.1. Lean UX Problem Statement](#1231-lean-ux-problem-statement)
            - [1.2.3.2. Lean UX Assumptions](#1232-lean-ux-assumptions)
            - [1.2.3.3. Lean UX Hypothesis](#1233-lean-ux-hypothesis)
            - [1.2.3.4. Lean UX Canvas](#1234-lean-ux-canvas)
    - [1.3. Segmentos objetivo](#13-segmentos-objetivo)
- [Capítulo II: Requirements Elicitation & Analysis](#capítulo-ii-requirements-elicitation--analysis)
    - [2.1. Competidores](#21-competidores)
        - [2.1.1. Análisis Competitivo](#211-análisis-competitivo)
        - [2.1.2. Estrategias y tácticas frente a competidores](#212-estrategias-y-tácticas-frente-a-competidores)
    - [2.2. Entrevistas](#22-entrevistas)
        - [2.2.1. Diseño de entrevistas](#221-diseño-de-entrevistas)
        - [2.2.2. Registro de entrevistas](#222-registro-de-entrevistas)
        - [2.2.3. Análisis de entrevistas](#223-análisis-de-entrevistas)
    - [2.3. Needfinding](#23-needfinding)
        - [2.3.1. User Personas](#231-user-personas)
        - [2.3.2. User Task Matrix](#232-user-task-matrix)
        - [2.3.3. Empathy Maps](#233-empathy-maps)
        - [2.3.4. As-Is Scenario Mapping](#234-as-is-scenario-mapping)
- [Capítulo III: Requirements Elicitation & Analysis](#capítulo-iii-requirements-elicitation--analysis)
    - [3.1. To-Be Scenario Mapping](#31-to-be-scenario-mapping)
    - [3.2. User Stories](#32-user-stories)
    - [3.3. Impact Map](#33-impact-map)
    - [3.4. Product Backlog](#34-product-backlog)
- [Capítulo IV: Product Architecture Design](#capítulo-iv-product-architecture-design)
    - [4.1. Design Concepts, ViewPoints & ER Diagrams](#41-design-concepts-viewpoints--er-diagrams)
        - [4.1.1. Principles Statements](#411-principles-statements)
        - [4.1.2. Approaches Statements Architectural Styles & Patterns](#412-approaches-statements-architectural-styles--patterns)
        - [4.1.3. Context Diagram](#413-context-diagram)
        - [4.1.4. Approach Driven ViewPoints Diagrams](#414-approach-driven-viewpoints-diagrams)
        - [4.1.5. Relational/Non Relational Database Diagram](#415-relationalnon-relational-database-diagram)
        - [4.1.6. Design Patterns](#416-design-patterns)
        - [4.1.7. Tactics](#417-tactics)
        - [4.1.8. Product UI/UX Design Guidelines](#418-product-uiux-design-guidelines)
            - [4.1.8.1. General Style Guidelines](#4181-general-style-guidelines)
            - [4.1.8.2. Information Architecture](#4182-information-architecture)
            - [4.1.8.3. Landing Page UI Design](#4183-landing-page-ui-design)
            - [4.1.8.4. Mobile Applications UX/UI Design](#4184-mobile-applications-uxui-design)
            - [4.1.8.5. Mobile Applications Prototyping](#4185-mobile-applications-prototyping)
    - [4.2. Architectural Drivers](#42-architectural-drivers)
        - [4.2.1. Design Purpose](#421-design-purpose)
        - [4.2.2. Primary Functionality (Primary User Stories)](#422-primary-functionality-primary-user-stories)
        - [4.2.3. Quality Attribute Scenarios](#423-quality-attribute-scenarios)
        - [4.2.4. Constraints](#424-constraints)
        - [4.2.5. Architectural Concerns](#425-architectural-concerns)
    - [4.3. ADD Iterations](#43-add-iterations)
        - [4.3.1. Iteration 1: Global System Structure](#431-iteration-1-global-system-structure)
            - [4.3.1.1. Architectural Design Backlog 1](#4311-architectural-design-backlog-1)
            - [4.3.1.2. Establish Iteration Goal by Selecting Drivers](#4312-establish-iteration-goal-by-selecting-drivers)
            - [4.3.1.3. Choose One or More Elements of the System to Refine](#4313-choose-one-or-more-elements-of-the-system-to-refine)
            - [4.3.1.4. Choose One or More Design Concepts That Satisfy the Selected Drivers](#4314-choose-one-or-more-design-concepts-that-satisfy-the-selected-drivers)
            - [4.3.1.5. Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces](#4315-instantiate-architectural-elements-allocate-responsibilities-and-define-interfaces)
            - [4.3.1.6. Sketch Views (C4 & UML) and Record Design Decisions](#4316-sketch-views-c4--uml-and-record-design-decisions)
            - [4.3.1.7. Analysis of Current Design and Review Iteration Goal (Kanban Board)](#4317-analysis-of-current-design-and-review-iteration-goal-kanban-board)
        - [4.3.2. Iteration 2: Shipment and Warehouse Operations](#432-iteration-2-shipment-and-warehouse-operations)
            - [4.3.2.1. Architectural Design Backlog 2](#4321-architectural-design-backlog-2)
            - [4.3.2.2. Establish Iteration Goal by Selecting Drivers](#4322-establish-iteration-goal-by-selecting-drivers)
            - [4.3.2.3. Choose One or More Elements of the System to Refine](#4323-choose-one-or-more-elements-of-the-system-to-refine)
            - [4.3.2.4. Choose One or More Design Concepts That Satisfy the Selected Drivers](#4324-choose-one-or-more-design-concepts-that-satisfy-the-selected-drivers)
            - [4.3.2.5. Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces](#4325-instantiate-architectural-elements-allocate-responsibilities-and-define-interfaces)
            - [4.3.2.6. Sketch Views (C4 & UML) and Record Design Decisions](#4326-sketch-views-c4--uml-and-record-design-decisions)
            - [4.3.2.7. Analysis of Current Design and Review Iteration Goal (Kanban Board)](#4327-analysis-of-current-design-and-review-iteration-goal-kanban-board)
        - [4.3.3. Iteration 3: Intelligent Dispatch Planning and Resource Assignment](#433-iteration-3-intelligent-dispatch-planning-and-resource-assignment)
            - [4.3.3.1. Architectural Design Backlog 3](#4331-architectural-design-backlog-3)
            - [4.3.3.2. Establish Iteration Goal by Selecting Drivers](#4332-establish-iteration-goal-by-selecting-drivers)
            - [4.3.3.3. Choose One or More Elements of the System to Refine](#4333-choose-one-or-more-elements-of-the-system-to-refine)
            - [4.3.3.4. Choose One or More Design Concepts That Satisfy the Selected Drivers](#4334-choose-one-or-more-design-concepts-that-satisfy-the-selected-drivers)
            - [4.3.3.5. Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces](#4335-instantiate-architectural-elements-allocate-responsibilities-and-define-interfaces)
            - [4.3.3.6. Sketch Views (C4 & UML) and Record Design Decisions](#4336-sketch-views-c4--uml-and-record-design-decisions)
            - [4.3.3.7. Analysis of Current Design and Review Iteration Goal (Kanban Board)](#4337-analysis-of-current-design-and-review-iteration-goal-kanban-board)
        - [4.3.4. Iteration 4: Trip Execution, Tracking and Delivery](#434-iteration-4-trip-execution-tracking-and-delivery)
            - [4.3.4.1. Architectural Design Backlog 4](#4341-architectural-design-backlog-4)
            - [4.3.4.2. Establish Iteration Goal by Selecting Drivers](#4342-establish-iteration-goal-by-selecting-drivers)
            - [4.3.4.3. Choose One or More Elements of the System to Refine](#4343-choose-one-or-more-elements-of-the-system-to-refine)
            - [4.3.4.4. Choose One or More Design Concepts That Satisfy the Selected Drivers](#4344-choose-one-or-more-design-concepts-that-satisfy-the-selected-drivers)
            - [4.3.4.5. Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces](#4345-instantiate-architectural-elements-allocate-responsibilities-and-define-interfaces)
            - [4.3.4.6. Sketch Views (C4 & UML) and Record Design Decisions](#4346-sketch-views-c4--uml-and-record-design-decisions)
            - [4.3.4.7. Analysis of Current Design and Review Iteration Goal (Kanban Board)](#4347-analysis-of-current-design-and-review-iteration-goal-kanban-board)
        - [4.3.5. Iteration 5: Billing, Operational History and Analytics](#435-iteration-5-billing-operational-history-and-analytics)
            - [4.3.5.1. Architectural Design Backlog 5](#4351-architectural-design-backlog-5)
            - [4.3.5.2. Establish Iteration Goal by Selecting Drivers](#4352-establish-iteration-goal-by-selecting-drivers)
            - [4.3.5.3. Choose One or More Elements of the System to Refine](#4353-choose-one-or-more-elements-of-the-system-to-refine)
            - [4.3.5.4. Choose One or More Design Concepts That Satisfy the Selected Drivers](#4354-choose-one-or-more-design-concepts-that-satisfy-the-selected-drivers)
            - [4.3.5.5. Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces](#4355-instantiate-architectural-elements-allocate-responsibilities-and-define-interfaces)
            - [4.3.5.6. Sketch Views (C4 & UML) and Record Design Decisions](#4356-sketch-views-c4--uml-and-record-design-decisions)
            - [4.3.5.7. Analysis of Current Design and Review Iteration Goal (Kanban Board)](#4357-analysis-of-current-design-and-review-iteration-goal-kanban-board)
- [Capítulo V: Product Implementation, Validation & Deployment](#capítulo-v-product-implementation-validation--deployment)
    - [5.1. Testing Suites & General Patterns](#51-testing-suites--general-patterns)
        - [5.1.1. Backend Application Core Testing Suite](#511-backend-application-core-testing-suite)
            - [5.1.1.1. Core Entities Unit Tests](#5111-core-entities-unit-tests)
            - [5.1.1.2. Core Integration Tests](#5112-core-integration-tests)
            - [5.1.1.3. Core Behavior-Driven Development](#5113-core-behavior-driven-development)
            - [5.1.1.4. Core System Tests](#5114-core-system-tests)
            - [5.1.1.5. Static Testing & Verification](#5115-static-testing--verification)
        - [5.1.2. Pattern Based Backend Application(s)](#512-pattern-based-backend-applications)
        - [5.1.3. Pattern Based Custom Software Library](#513-pattern-based-custom-software-library)
        - [5.1.4. Framework Pattern Driven Refactoring Report](#514-framework-pattern-driven-refactoring-report)
    - [5.2. Software Configuration Management](#52-software-configuration-management)
        - [5.2.1. Software Development Environment Configuration](#521-software-development-environment-configuration)
        - [5.2.2. Source Code Management](#522-source-code-management)
        - [5.2.3. Source Code Style Guide & Conventions](#523-source-code-style-guide--conventions)
            - [5.2.3.1. Backend — .NET y C#](#5231-backend--net-y-c)
            - [5.2.3.2. Mobile Application — Kotlin y Jetpack Compose](#5232-mobile-application--kotlin-y-jetpack-compose)
            - [5.2.3.3. Landing Page — HTML, CSS y JavaScript](#5233-landing-page--html-css-y-javascript)
            - [5.2.3.4. Tests, contratos y revisión](#5234-tests-contratos-y-revisión)
        - [5.2.4. Software Deployment Configuration](#524-software-deployment-configuration)
    - [5.3. MicroServices Implementation](#53-microservices-implementation)
        - [5.3.1. Sprint 1](#531-sprint-1)
            - [5.3.1.1. Sprint Backlog 1](#5311-sprint-backlog-1)
            - [5.3.1.2. Development Evidence for Sprint Review](#5312-development-evidence-for-sprint-review)
            - [5.3.1.3. Testing Suite Evidence for Sprint Review](#5313-testing-suite-evidence-for-sprint-review)
            - [5.3.1.4. Execution Evidence for Sprint Review](#5314-execution-evidence-for-sprint-review)
            - [5.3.1.5. Microservices Documentation Evidence for Sprint Review](#5315-microservices-documentation-evidence-for-sprint-review)
            - [5.3.1.6. Software Deployment Evidence for Sprint Review](#5316-software-deployment-evidence-for-sprint-review)
            - [5.3.1.7. Team Collaboration Insights During Sprint](#5317-team-collaboration-insights-during-sprint)
            - [5.3.1.8. Kanban Board](#5318-kanban-board)
        - [5.3.2. Sprint 2](#532-sprint-2)
            - [5.3.2.1. Sprint Backlog 2](#5321-sprint-backlog-2)
            - [5.3.2.2. Development Evidence for Sprint Review](#5322-development-evidence-for-sprint-review)
            - [5.3.2.3. Testing Suite Evidence for Sprint Review](#5323-testing-suite-evidence-for-sprint-review)
            - [5.3.2.4. Execution Evidence for Sprint Review](#5324-execution-evidence-for-sprint-review)
            - [5.3.2.5. Microservices Documentation Evidence for Sprint Review](#5325-microservices-documentation-evidence-for-sprint-review)
            - [5.3.2.6. Software Deployment Evidence for Sprint Review](#5326-software-deployment-evidence-for-sprint-review)
            - [5.3.2.7. Team Collaboration Insights During Sprint](#5327-team-collaboration-insights-during-sprint)
            - [5.3.2.8. Kanban Board](#5328-kanban-board)
        - [5.3.3. Sprint 3](#533-sprint-3)
            - [5.3.3.1. Sprint Backlog 3](#5331-sprint-backlog-3)
            - [5.3.3.2. Development Evidence for Sprint Review](#5332-development-evidence-for-sprint-review)
            - [5.3.3.3. Testing Suite Evidence for Sprint Review](#5333-testing-suite-evidence-for-sprint-review)
            - [5.3.3.4. Execution Evidence for Sprint Review](#5334-execution-evidence-for-sprint-review)
            - [5.3.3.5. Microservices Documentation Evidence for Sprint Review](#5335-microservices-documentation-evidence-for-sprint-review)
            - [5.3.3.6. Software Deployment Evidence for Sprint Review](#5336-software-deployment-evidence-for-sprint-review)
            - [5.3.3.7. Team Collaboration Insights During Sprint](#5337-team-collaboration-insights-during-sprint)
            - [5.3.3.8. Kanban Board](#5338-kanban-board)
- [Conclusiones](#conclusiones)
- [Referencias Bibliográficas](#referencias-bibliográficas)
- [Anexos](#anexos)
- [Links](#links)

<div style="page-break-after: always;"></div>

# Student Outcome

### ABET – EAC - Student Outcome 7

**Aprendizaje Continuo y Autónomo**

**Criterio:** La capacidad de adquirir y aplicar nuevos conocimientos según sea necesario, utilizando estrategias de aprendizaje apropiadas.

En el siguiente cuadro se describen las acciones realizadas y los enunciados de conclusiones por parte del equipo, que permiten sustentar el haber alcanzado el logro del ABET – EAC - Student Outcome 7.

| **Avance** | **Integrante** | **Actualiza conceptos y conocimientos necesarios para su desarrollo profesional y en especial para su proyecto en soluciones de software.** | **Reconoce la necesidad del aprendizaje permanente para el desempeño profesional y el desarrollo de proyectos en soluciones de software.** |
|---|---|---|---|
| **AV1** | **Loa Rojas, Jean Franck** | Investigó y aplicó conceptos de Lean UX para contribuir en la definición de la problemática, los supuestos y las hipótesis de la solución propuesta. | Reconoció la importancia de actualizar continuamente sus conocimientos sobre metodologías UX para comprender mejor las necesidades de los usuarios y orientar el desarrollo del producto. |
|  | **Rocca Leon, Anhelo Rodrigo** | Aplicó técnicas de análisis de competidores y entrevistas para obtener información relevante sobre el mercado, los usuarios y sus principales necesidades. | Identificó la necesidad de fortalecer continuamente sus conocimientos en investigación y análisis de usuarios para sustentar decisiones durante el desarrollo de soluciones de software. |
|  | **Fernandez Garfias, Alexander Piero** | Profundizó en técnicas de Needfinding mediante la elaboración de User Personas, User Task Matrix y Empathy Maps para representar las características y necesidades de los usuarios. | Reconoció que el aprendizaje continuo de técnicas de UX y análisis de usuarios permite adaptar las soluciones de software a necesidades y contextos cambiantes. |
|  | **De Las Casas Latour, Sebastián** | Aplicó nuevos conocimientos en la especificación de requisitos mediante la elaboración y organización de User Stories orientadas a las necesidades identificadas. | Reconoció la importancia de actualizar sus conocimientos sobre gestión y especificación de requisitos para mantener una adecuada relación entre las necesidades del usuario y las funcionalidades del producto. |
|  | **Aldair Joaquin Ramos Aguirre** | Fortaleció sus conocimientos sobre planificación de productos mediante la elaboración del Impact Map y la organización y priorización del Product Backlog. | Identificó la necesidad del aprendizaje permanente en técnicas de planificación y gestión de productos de software para responder adecuadamente a nuevos requerimientos y cambios del proyecto. |
|  | **Conclusiones** | **El equipo actualizó y aplicó conocimientos relacionados con Lean UX, investigación de usuarios, análisis de requisitos y planificación del producto, integrándolos en el desarrollo de los capítulos I, II y III del proyecto.** | **El equipo reconoció la importancia del aprendizaje continuo y autónomo para fortalecer sus competencias y adaptar el desarrollo de soluciones de software a las necesidades de los usuarios y a la evolución del proyecto.** |
| **TB1** | **Loa Rojas, Jean Franck** | Investigó y aplicó conceptos de DDD, Clean Architecture y CQRS para contribuir a la estructura global de TrackTruck y a la organización inicial del backend con C# y ASP.NET Core, relacionando las decisiones de las iteraciones ADD con el desarrollo del Sprint 1. | Reconoció la necesidad de actualizar sus conocimientos sobre arquitectura y desarrollo backend mediante documentación técnica, revisión de ejemplos y comparación de alternativas, para transformar los requisitos del proyecto en una solución organizada y mantenible. |
|  | **Rocca Leon, Anhelo Rodrigo** | Amplió sus conocimientos sobre modelado de datos, Entity Framework Core y el patrón Repository para apoyar la definición de la persistencia y las relaciones de los componentes de usuarios, flota y viajes considerados en el primer incremento. | Identificó la importancia de continuar aprendiendo sobre persistencia, integridad de datos y separación de responsabilidades, utilizando ejercicios prácticos y revisión de documentación para resolver las dificultades encontradas durante el desarrollo inicial del backend. |
|  | **Fernandez Garfias, Alexander Piero** | Adquirió y aplicó conocimientos de Kotlin, Jetpack Compose y MVVM para contribuir al frontend móvil inicial de TrackTruck, organizando pantallas, navegación y estado de interfaz de acuerdo con los flujos definidos para el Sprint 1. | Reconoció que el desarrollo móvil requiere aprendizaje permanente sobre componentes de interfaz, gestión del estado y comunicación con servicios, y que la práctica autónoma permite adaptar los diseños de UX a una aplicación funcional. |
|  | **De Las Casas Latour, Sebastián** | Profundizó en el método ADD, los architectural drivers y los escenarios de calidad para relacionar las historias de usuario con decisiones de diseño. También estudió la planificación asistida por IA y su relación con las validaciones obligatorias y la aprobación humana. | Reconoció la necesidad de seguir investigando métodos de diseño, evaluación de calidad e integración de IA para sustentar las decisiones del proyecto y distinguir las capacidades diseñadas de las implementadas en cada incremento. |
|  | **Aldair Joaquin Ramos Aguirre** | Fortaleció sus conocimientos sobre planificación de Sprints, GitFlow, contratos de API y documentación técnica para contribuir a la distribución del trabajo de las cinco iteraciones ADD y al registro del avance inicial del backend y frontend durante el Sprint 1. | Identificó la importancia de actualizar sus conocimientos sobre gestión de configuración y trabajo colaborativo, recurriendo a la revisión de repositorios, tableros y documentación para mantener la relación entre las tareas, el código y los avances del informe. |
|  | **Conclusiones** | **Durante TB1, el equipo actualizó y aplicó conocimientos de arquitectura de software, modelado de datos, desarrollo backend C# y desarrollo móvil. El trabajo se distribuyó entre las cinco iteraciones ADD y el Sprint 1, que presentó el avance inicial del backend y frontend de TrackTruck.** | **El equipo reconoció que el aprendizaje autónomo, la consulta de documentación técnica, la práctica y la revisión conjunta son necesarios para convertir los requisitos en decisiones arquitectónicas y en los primeros componentes funcionales del proyecto.** |
| **AV2** | **Loa Rojas, Jean Franck** | Profundizó en la integración de componentes, la separación de responsabilidades y la mejora del backend con ASP.NET Core durante el Sprint 2, aplicando estos conocimientos a la consolidación de las funcionalidades y su relación con los contratos utilizados por la app. | Reconoció la necesidad de continuar aprendiendo sobre integración y refactorización para responder a cambios del proyecto, reducir inconsistencias y mantener la correspondencia entre el diseño arquitectónico y la implementación. |
|  | **Rocca Leon, Anhelo Rodrigo** | Actualizó sus conocimientos sobre consultas, validaciones y persistencia con Entity Framework Core para contribuir a la revisión de las operaciones del backend. Relacionó estos aprendizajes con los casos de creación, consulta y actualización incluidos en las pruebas de integración. | Identificó que el aprendizaje permanente sobre acceso a datos y pruebas de persistencia permite detectar errores y comprender cómo las decisiones de almacenamiento afectan el comportamiento de los servicios y de la aplicación móvil. |
|  | **Fernandez Garfias, Alexander Piero** | Amplió y aplicó conocimientos de Jetpack Compose, ViewModel, Coroutines, Flow y Retrofit para contribuir a la evolución de las pantallas, la navegación y el consumo de las API, fortaleciendo el manejo de sesión y de estados de carga y error durante el Sprint 2. | Reconoció la necesidad de actualizar continuamente sus conocimientos sobre programación asíncrona e integración móvil, consultando documentación y realizando pruebas para resolver diferencias entre la interfaz, los datos y las respuestas del backend. |
|  | **De Las Casas Latour, Sebastián** | Fortaleció sus conocimientos sobre xUnit, pruebas de integración y Compose UI Test mediante la revisión de las suites del backend y la app. También relacionó los escenarios Given/When/Then con las funcionalidades y los criterios de aceptación documentados en el informe. | Reconoció que la calidad del software requiere aprendizaje continuo sobre diseño de casos de prueba, aislamiento de dependencias e interpretación de resultados, para comprobar el comportamiento esperado y reconocer los límites de cada tipo de prueba. |
|  | **Aldair Joaquin Ramos Aguirre** | Profundizó en la gestión de versiones, la configuración de entornos y la trazabilidad entre historias, tareas y evidencias para contribuir a la consolidación del Sprint 2 y a la actualización del informe, los repositorios y el estado del Product Backlog. | Identificó la necesidad de seguir aprendiendo sobre integración, configuración y documentación colaborativa para mantener entregas reproducibles y comunicar con claridad las funcionalidades finalizadas y las previstas para los siguientes Sprints. |
|  | **Conclusiones** | **Durante AV2, el equipo consolidó los aprendizajes de TB1 y aplicó nuevos conocimientos de integración, validación, persistencia y pruebas. El Sprint 2 permitió alcanzar un avance cercano a la finalización del backend y de la aplicación móvil, manteniendo las funcionalidades restantes organizadas para los Sprints 3, 4 y 5.** | **El equipo reconoció que el aprendizaje continuo y autónomo es necesario durante todo el desarrollo: permite resolver problemas de integración, mejorar las funcionalidades, verificar su comportamiento y adaptar la planificación conforme evoluciona el proyecto.** |

<div style="page-break-after: always;"></div>

# Capítulo I: Introducción

## 1.1. Startup Profile

### 1.1.1. Descripción de la Startup

LogiGo es una startup tecnológica orientada a mejorar la planificación, ejecución y trazabilidad del transporte terrestre de carga. Su propuesta responde a la dispersión de información que puede existir entre clientes, envíos, almacenes, flota, jornadas de conductores, mantenimiento, viajes, entregas y cobros. Esta dispersión dificulta conocer el estado de una operación, asignar recursos adecuados y responder oportunamente ante incidencias.

LogiGo desarrolla **TrackTruck**, una solución compuesta por una aplicación móvil y servicios backend en C#. La app permite acceder a las funciones autorizadas de cada rol; el backend conserva los datos, aplica las reglas del negocio y coordina las integraciones. La arquitectura se organiza en 17 bounded contexts que abarcan el ciclo logístico completo, desde la gestión de clientes y solicitudes de transporte hasta la entrega, facturación y análisis de resultados.

La propuesta incorpora planificación asistida por inteligencia artificial dentro de **Dispatch Planning**. El componente de IA apoyará la evaluación de alternativas de conductor, vehículo y ruta mediante información operacional, mientras las reglas obligatorias de disponibilidad, jornada, descansos y mantenimiento controlarán la elegibilidad de los recursos. La decisión final se registrará con la aprobación del responsable de operaciones.

La implementación se desarrollará por incrementos. El objetivo es entregar funciones ejecutables con pruebas y evidencias verificables, manteniendo correspondencia entre requisitos, código, modelos arquitectónicos y resultados de cada Sprint.

<div style="page-break-after: always;"></div>

### 1.1.2. Perfiles de integrantes del equipo

| Foto | Información |
|---|---|
| <img src="assets/images/shared/miembro1.jpg" width="500"/> | **Nombre:** Jean Franck Loa Rojas<br><br>**Código:** U20241E406<br><br>**Carrera:** Ingeniería de Software<br><br>**Acerca de mí:**<br><br><br/>Soy Jean Franck Loa Rojas, estudiante de séptimo ciclo de Ingeniería de Software. Mi fortaleza es trabajar el producto completo: desde el modelado con Domain-Driven Design y la definición de bounded contexts hasta la construcción de servicios backend con Java y Spring Boot, aplicaciones web con Angular y soluciones móviles con Flutter. También organizo repositorios con GitFlow, documento decisiones técnicas y valido que cada componente se integre correctamente. En el equipo aporto criterio arquitectónico, capacidad para convertir requerimientos complejos en implementaciones concretas y disciplina para respaldar cada avance con evidencia.|
| <img src="assets/images/shared/miembro2.png" width="500"/> | **Nombre:** Anhelo Rodrigo Rocca Leon<br><br>**Código:** U20221C803<br><br>**Carrera:** Ingeniería de Software<br><br>**Acerca de mí:**<br><br>Soy Anhelo Rodrigo Rocca Leon, estudiante de la carrera de Ingeniería de Software en la UPC. Tengo conocimientos en C++, HTML, CSS, JavaScript, C#, Python, Java y Flutter. Me interesa el desarrollo frontend para aplicaciones web y móviles, enfocándome en crear experiencias dinámicas, funcionales y adaptadas a las necesidades de los usuarios. |
| <img src="assets/images/shared/miembro3.png" width="500"/> | **Nombre:** Alexander Piero Fernandez Garfias<br><br>**Código:** U202019498<br><br>**Carrera:** Ingeniería de Software<br><br>**Acerca de mí:**<br><br>Soy Alexander Piero Fernandez Garfias, estudiante de la carrera de Ingeniería de Software en la UPC. Poseo conocimientos en C++, HTML, CSS, JavaScript, C#, Python, Java y Flutter. Me enfoco en el diseño y desarrollo frontend para aplicaciones web y móviles, aplicando creatividad y buenas prácticas para construir soluciones tecnológicas modernas y eficientes. |
| <img src="assets/images/shared/miembro4.jpg" width="500"/> | **Nombre:** Sebastián De Las Casas Latour<br><br>**Código:** U202213553<br><br>**Carrera:** Ingeniería de Software<br><br>**Acerca de mí:**<br><br>Soy Sebastián De Las Casas Latour, estudiante de Ingeniería de Software en la UPC. En TrackTruck contribuyo a transformar las necesidades de los segmentos objetivo en User Stories claras, criterios de aceptación verificables y una priorización coherente del producto. Me interesa fortalecer mis competencias en análisis, especificación de requisitos y trabajo colaborativo para construir soluciones de software alineadas con problemas reales.|
| <img src="assets/images/shared/miembro5.jpeg" width="500"/> | **Nombre:** Aldair Joaquin Ramos Aguirre<br>**Código:** U20201f051<br><br>**Carrera:** Ingeniería de Software<br><br>**Acerca de mí:**<br><br>Soy estudiante de la carrera de Ingeniería de Software en la UPC. Tengo interés en seguir aprendiendo sobre tecnologías y metodologías relacionadas con el desarrollo de software, contribuyendo al trabajo colaborativo y al cumplimiento de los objetivos del proyecto. |


<div style="page-break-after: always;"></div>

## 1.2. Solution Profile

### 1.2.1. Nombre del producto

**TrackTruck** es el producto digital de LogiGo para gestionar y supervisar operaciones de transporte de carga. Integra la información de clientes, envíos, almacén, flota, personal, jornadas, mantenimiento, despachos, viajes, ubicaciones, incidencias, entregas, cobros e historial operacional.

El nombre representa el seguimiento del transporte como parte de una solución logística más amplia. Su frontend será una aplicación móvil Android y su backend se implementará en C# con ASP.NET Core. La planificación asistida por IA será una capacidad de Dispatch Planning, integrada con las fuentes de información operacional y las reglas obligatorias del negocio.

### 1.2.2. Antecedentes y problemática

**Who (¿Quién?) — ¿A quiénes afecta?**  
A empresas de transporte de carga y organizaciones que coordinan o contratan servicios logísticos. Los usuarios operativos incluyen administradores, coordinadores, supervisores de flota, conductores y personal de almacén; los clientes requieren visibilidad sobre sus propios envíos.

**What (¿Qué?) — ¿Cuál es el problema?**  
La información de la operación puede mantenerse separada entre hojas de cálculo, rastreo GPS, llamadas y registros manuales. Esto dificulta relacionar el envío con la carga preparada, el conductor disponible, las horas ya trabajadas, el vehículo apto, la ruta, las incidencias y la confirmación de entrega. El problema comprende tanto la visibilidad del viaje como la coordinación previa y el cierre posterior.

**Where (¿Dónde?) — ¿En qué contexto ocurre?**  
En operaciones terrestres de carga, desde la recepción de una solicitud y la preparación de la mercancía hasta su traslado, entrega y cierre administrativo. El mercado inicial considerado es el peruano.

**When (¿Cuándo?) — ¿Cuándo se manifiesta?**  
Al crear y preparar envíos, asignar recursos, iniciar viajes, supervisar el recorrido, atender interrupciones, comprobar entregas y revisar cobros o resultados. Se vuelve especialmente relevante cuando existen varias operaciones simultáneas o recursos con restricciones de jornada y mantenimiento.

**Why (¿Por qué?) — ¿Qué lo origina?**  
La fragmentación de los datos y la falta de reglas compartidas de coordinación hacen necesario consultar varias fuentes antes de decidir. La disponibilidad administrativa de un conductor o vehículo, por sí sola, no demuestra que pueda ser asignado a un nuevo despacho: también deben revisarse horarios, descansos, reservas y condición técnica.

**How (¿Cómo?) — ¿Cómo afecta al usuario?**  
El responsable de operaciones dedica tiempo a reunir información, puede detectar tarde un problema y tiene dificultades para reconstruir lo sucedido. Una asignación inadecuada puede obligar a replanificar; una entrega sin confirmación suficiente dificulta el cierre del envío; un historial incompleto limita la evaluación posterior.

**How Much (¿Cuánto?) — ¿Cuál es su magnitud?**  
El documento base recoge siete entrevistas que describen necesidades de seguimiento, comunicación, organización y seguridad de la carga. Esta muestra permite un análisis exploratorio, sin estimar pérdidas monetarias ni generalizar porcentajes al mercado. Para cuantificar la magnitud se deberá levantar una línea base de tiempos de planificación, consultas manuales, retrasos, incidencias y entregas confirmadas.

**Respuesta propuesta.** TrackTruck centralizará estas capacidades mediante una app móvil y un backend en C#, organizado en bounded contexts. La planificación incorporará recomendaciones de IA sujetas a reglas obligatorias y aprobación humana. La solución se evaluará mediante pruebas del software y validación con usuarios, comparando sus resultados con la línea base obtenida.

<div style="page-break-after: always;"></div>

### 1.2.3. Lean UX Process


#### 1.2.3.1. Lean UX Problem Statement

Las empresas de transporte y las organizaciones que utilizan servicios logísticos necesitan coordinar envíos, recursos y entregas con información actualizada. Los resúmenes de las entrevistas registradas describen uso de Excel, herramientas GPS y canales de comunicación separados, además de dificultades para conocer el avance del transporte y mantener organizada la información de la carga.

El desafío de TrackTruck es ofrecer una experiencia móvil que permita consultar y gestionar la operación con trazabilidad, apoyada por servicios backend que apliquen las reglas de acceso, jornada, mantenimiento, planificación y ejecución. La ampliación del alcance hacia almacén, gestión laboral, facturación e IA constituye una propuesta de producto que requiere validación adicional con los roles correspondientes.

Se buscará comprobar si la centralización reduce el tiempo necesario para consultar una operación y planificar un despacho, mejora la comprensión de sus estados y permite reconocer incidencias con mayor facilidad. Las mejoras se medirán durante pruebas con usuarios; las hipótesis iniciales se mantendrán abiertas hasta disponer de evidencia suficiente.

<div style="page-break-after: always;"></div>

#### 1.2.3.2. Lean UX Assumptions

Las siguientes suposiciones orientan la construcción y validación del producto. Se distinguen las necesidades descritas en los registros de entrevistas de las capacidades ampliadas que aún deben contrastarse con usuarios.

##### Business Outcomes

**Creemos que nuestros clientes necesitan:** centralizar el estado de sus envíos y viajes, coordinar conductores y vehículos y conservar evidencia del desarrollo de la operación. Como ampliación del alcance se consideran almacén, jornadas, mantenimiento, entregas, cobros y reportes.

**Estas necesidades se pueden resolver con:** una aplicación móvil conectada a servicios C# que mantengan los datos y reglas del negocio, con integraciones de mapas y una capacidad de recomendación de IA dentro de Dispatch Planning.

**Nuestros clientes iniciales serán:** empresas de transporte de carga y organizaciones que coordinan o contratan servicios logísticos, con operaciones que requieran visibilidad y trazabilidad.

**El valor principal que busca el cliente es:** tomar decisiones sobre la operación con información relacionada y actualizada, reduciendo consultas manuales entre fuentes dispersas.

**Beneficios adicionales esperados:** mayor trazabilidad, asignaciones compatibles con restricciones operativas, atención de incidencias, confirmación de entregas y revisión del desempeño.

**Adquisición de clientes:** contacto B2B, demostraciones del producto y contenido digital dirigido al sector. Estos canales constituyen una estrategia por validar, con seguimiento de contactos, demostraciones y adopción.

**Modelo de ingresos:** suscripción empresarial como hipótesis comercial. La tarifa y la unidad de cobro deberán establecerse después de analizar costos, capacidad y disposición de pago. Billing & Payments registra los cargos por los servicios logísticos; el cobro de una suscripción SaaS requerirá una definición comercial expresa.

**Competencia:** plataformas de visibilidad logística, telemática y gestión de entregas, como FourKites, Powerfleet —antes Fleet Complete— y Tookan.

**Diferenciación esperada:** una experiencia móvil en español, un flujo operativo claro y recomendaciones que muestren sus criterios. Esta propuesta se contrastará con usuarios; la presencia de IA o GPS por sí sola no demuestra una ventaja competitiva.

**Riesgos del producto:** alcance excesivo para la capacidad del equipo, información operacional incompleta, baja adopción y falta de datos adecuados para evaluar un modelo de IA.

**Reducción de riesgos:** implementar incrementos verificables, priorizar historias de mayor valor, probar el flujo móvil con usuarios, revisar la calidad de los datos y comparar la recomendación de IA con una alternativa básica.

##### User Outcomes

**Usuarios:** administrador, coordinador de operaciones, supervisor de flota, conductor, personal de almacén y cliente autorizado. Los arquetipos Carlos Mendoza y Andrea Salazar se conservan como base del análisis; los nuevos roles requieren validación específica.

**Uso cotidiano:** consultar y gestionar operaciones desde el móvil según el rol y la organización. Las acciones que requieren validación central, como aprobar un despacho, necesitan conexión con el backend.

**Problemas que se busca resolver:** información dispersa, incertidumbre sobre el viaje, dificultad para contactar al conductor, asignaciones con datos incompletos y falta de evidencia de entrega e historial.

**Momentos de uso:** preparación del envío, planificación del despacho, consulta de asignaciones, ejecución del viaje, seguimiento, registro de incidencias, confirmación de entrega y revisión posterior.

**Dificultades posibles:** permisos de ubicación, conectividad móvil, datos GPS antiguos, recomendaciones poco claras y formularios demasiado extensos. La app indicará la antigüedad de los datos y el estado de sincronización de los reportes pendientes.

**Características prioritarias:** navegación clara, autenticación y acceso por rol, gestión básica de flota y viajes, seguimiento con fecha de actualización, incidencias, historial y planificación explicable. Las funciones adicionales se incorporarán conforme al Product Backlog.

<div style="page-break-after: always;"></div>

#### 1.2.3.3. Lean UX Hypothesis

Las metas siguientes son criterios iniciales de validación y no representan resultados obtenidos. El equipo deberá registrar la línea base, el tamaño del piloto, las tareas evaluadas y los resultados antes de aceptar o rechazar cada hipótesis.

| ID | Hipótesis | Validación y criterio inicial de éxito |
|---|---|---|
| H01 | Creemos que consultar ubicación, estado y antigüedad del reporte desde la app reducirá las consultas manuales sobre un viaje. | Comparar la misma tarea con el proceso actual y con TrackTruck; meta piloto: reducir al menos 20 % el tiempo mediano de consulta. |
| H02 | Creemos que relacionar paradas e incidencias con un viaje facilitará reconocer situaciones que requieren atención. | Presentar escenarios controlados; meta: al menos 4 de 5 participantes identifican la incidencia y el viaje afectado sin ayuda. |
| H03 | Creemos que acceder a los datos de contacto desde el viaje facilitará comunicarse con el conductor. | Medir tiempo y errores al localizar el contacto; meta: al menos 4 de 5 participantes llegan al marcador telefónico correcto sin ayuda. |
| H04 | Creemos que un historial consolidado facilitará reconstruir lo ocurrido durante una operación. | Solicitar localizar conductor, vehículo, estados e incidencia de un viaje finalizado; meta: al menos 4 de 5 participantes completan la tarea. |
| H05 | Creemos que usar la información de jornada y mantenimiento antes de asignar recursos reducirá propuestas inválidas. | Ensayar casos válidos e inválidos; meta funcional: bloquear el 100 % de los casos preparados que incumplan una regla obligatoria. |
| H06 | Creemos que la recomendación asistida por IA, acompañada de criterios y aprobación humana, reducirá el esfuerzo de planificación. | Comparar planificación básica y asistida sobre casos equivalentes; meta piloto: reducir 20 % el tiempo mediano de planificación, respetando todas las reglas obligatorias. |
| H07 | Creemos que relacionar envío, entrega, comprobante e historial mejorará la comprensión del cierre de la operación. | Prueba de tareas de cierre y consulta; meta: al menos 4 de 5 participantes reconocen qué envío fue entregado y qué registro financiero está asociado. |

Las metas podrán ajustarse antes del piloto según la línea base y la disponibilidad de participantes. La evidencia deberá diferenciar pruebas de aceptación del software, evaluación técnica del modelo y validación de la experiencia del usuario.

<div style="page-break-after: always;"></div>

#### 1.2.3.4. Lean UX Canvas

El contenido actualizado del Canvas relaciona la problemática inicial con el alcance ampliado de TrackTruck. La figura del documento base deberá actualizarse con la siguiente información.

| Bloque | Contenido |
|---|---|
| Business Problem | Información dispersa y dificultades para coordinar, supervisar y reconstruir una operación de transporte. |
| Business Outcomes | Reducir tiempo de consulta y planificación; mejorar trazabilidad y cumplimiento de reglas; facilitar la confirmación y revisión del cierre. |
| Users & Customers | Empresas de transporte y organizaciones usuarias de servicios logísticos; administradores, coordinadores, supervisores, conductores, personal de almacén y clientes autorizados. |
| User Benefits | Información relacionada, acceso móvil, criterios de asignación visibles y registros consultables del viaje y la entrega. |
| Solutions | App Android, backend C#, 17 bounded contexts, integración con mapas, planificación asistida por IA y conservación del historial. |
| Hypotheses | H01–H07: consulta, atención de incidencias, contacto, historial, elegibilidad, planificación asistida y cierre. |
| Most Important Thing to Learn First | Si los usuarios pueden completar el flujo móvil y si los datos disponibles son suficientes para validar asignaciones y evaluar la recomendación. |
| Least Work to Learn | Probar un flujo operativo mínimo con API y app integradas; utilizar escenarios controlados y un conjunto de evaluación de IA claramente identificado; registrar tiempos, errores y comentarios. |

![Lean UX Canvas — actualizar con el alcance vigente](assets/images/chapter1/lean_ux_canvas.png)

<div style="page-break-after: always;"></div>

## 1.3. Segmentos objetivo

### Segmento 1: Empresas de transporte de carga

Empresas que administran vehículos y conductores y requieren organizar despachos, supervisar viajes y conservar trazabilidad. Los registros de Gianfranco Quispe, Diego Cisneros y Valeria Cardenas aportan información exploratoria sobre este segmento.

| Característica | Descripción |
|---|---|
| Tipo de cliente | Empresa, relación B2B. |
| Sector y mercado inicial | Transporte terrestre de carga en Perú. |
| Usuarios operativos | Administradores, coordinadores, supervisores de flota y conductores. |
| Necesidades identificadas | Seguimiento, organización de vehículos y viajes, puntualidad, seguridad y comunicación. |
| Ampliaciones por validar | Jornada y descansos, mantenimiento integrado y planificación asistida por IA. |
| Capacidades de interés | Fleet Management, Maintenance Management, Workforce Management, Time & Attendance, Driver Safety & Compliance, Dispatch Planning, Trip Execution, Tracking & Geolocation e Incident Management. |

<div style="page-break-after: always;"></div>

### Segmento 2: Organizaciones que coordinan o contratan servicios logísticos

Organizaciones que coordinan el traslado de mercancías o contratan transporte para sus actividades comerciales. Los registros de Rodrigo Guerra, el participante de la empresa de mobiliario, Jael Pinta y Alonso Shovl corresponden principalmente a usuarios comerciales de servicios de transporte. Sus testimonios sustentan necesidades sobre estado del envío, comunicación y seguridad de la mercancía; la experiencia de operadores internos de almacén y despacho deberá validarse con participantes de esos roles.

| Característica | Descripción |
|---|---|
| Tipo de cliente | Empresa, relación B2B. |
| Actividad | Coordinación logística, comercialización y contratación de transporte de mercancías. |
| Usuarios | Coordinadores y representantes comerciales; clientes autorizados para consultar sus propios envíos. |
| Necesidades identificadas | Conocer estado y avance de la carga, reducir incertidumbre y mantener comunicación y registros. |
| Ampliaciones por validar | Recepción y preparación de carga, confirmación digital de entrega, cobros y reportes consolidados. |
| Capacidades de interés | Customer Management, Shipment Management, Warehouse Operations, Delivery Management, Billing & Payments, Operational History y Reporting & Analytics. |

Identity & Access protege las operaciones de ambos segmentos. Los segmentos representan grupos de clientes; los roles representan las responsabilidades y permisos de las personas dentro de la app.

<div style="page-break-after: always;"></div>

# Capítulo II: Requirements Elicitation & Analysis

## 2.1. Competidores

El análisis considera soluciones que se superponen con distintas capacidades de TrackTruck. Las funciones descritas se contrastaron con páginas oficiales consultadas el 08 de octubre de 2026. Las valoraciones sobre adecuación al segmento son inferencias del equipo y se deberán comprobar mediante demostraciones y cotizaciones.

### FourKites

**Tipo: competidor directo en visibilidad logística.** Su propuesta relaciona seguimiento de envíos, información de la cadena de suministro y capacidades predictivas y de IA. Compite especialmente con Shipment Management, Tracking & Geolocation y Reporting & Analytics. [Fuente oficial: FourKites](https://www.fourkites.com/network/).

### Powerfleet — antes Fleet Complete

**Tipo: competidor directo en gestión de flotas.** La página oficial de Fleet Complete presenta la marca Powerfleet y una plataforma que reúne información de vehículos, telemática, seguridad y cumplimiento. Compite principalmente con Fleet Management, Tracking & Geolocation y las capacidades de análisis de recursos. [Fuente oficial: Powerfleet](https://www.fleetcomplete.com/product/).

### Tookan

**Tipo: competidor directo en despacho y entregas; su grado de sustitución depende de la operación.** Su propuesta incluye asignación, rutas, seguimiento y aplicaciones para actores de la entrega. Coincide con Dispatch Planning, Trip Execution y Delivery Management. [Fuente oficial: Tookan](https://jungleworks.com/tookan/).

<div style="page-break-after: always;"></div>

### 2.1.1. Análisis Competitivo

| Criterio | TrackTruck | FourKites | Powerfleet / Fleet Complete | Tookan |
|---|---|---|---|---|
| Estado | Producto académico en desarrollo. | Solución comercial. | Solución comercial. | Solución comercial. |
| Foco | Ciclo logístico con app móvil y backend C#. | Visibilidad de la cadena de suministro. | Flota y telemática. | Despacho y entregas. |
| Capacidades comparadas | 17 contextos como arquitectura objetivo; avance por Sprint. | Seguimiento, información predictiva e IA. | Datos de flota, seguridad y cumplimiento. | Asignación, rutas y seguimiento de entregas. |
| Propuesta de TrackTruck frente a la alternativa | Flujo móvil en español y criterios de asignación visibles. | Validar adaptación al tamaño y proceso de la empresa. | Validar profundidad requerida de telemática e integración. | Validar requisitos propios del transporte de carga. |
| Costos | Hipótesis de suscripción; estructura comercial pendiente de validación. | Requerir cotización vigente. | Requerir cotización vigente. | Revisar plan y cotización según uso. |
| Evidencia para decidir | Probar las mismas tareas con usuarios y registrar tiempos, errores y aceptación. | Demostración del flujo requerido. | Demostración e integración de datos requerida. | Demostración del despacho y entrega requerida. |

**SWOT de TrackTruck.**

| Dimensión | Análisis |
|---|---|
| Fortalezas previstas | Responsabilidades del negocio delimitadas; experiencia móvil; trazabilidad y planificación con criterios visibles. Su efectividad requiere implementación y validación. |
| Debilidades actuales | Producto en desarrollo; recursos limitados; evidencia operativa y datos de entrenamiento aún por completar. |
| Oportunidades | Atender tareas concretas de las empresas entrevistadas y validar adopción mediante pilotos de alcance controlado. |
| Amenazas | Competidores establecidos, cambios en servicios externos y dificultad para demostrar suficiente valor con un producto inicial. |

El uso de IA no se presenta como una capacidad exclusiva de TrackTruck. La diferenciación se medirá sobre la utilidad del flujo completo para los segmentos objetivo.

<div style="page-break-after: always;"></div>

### 2.1.2. Estrategias y tácticas frente a competidores

| Estrategia | Táctica | Forma de evaluación |
|---|---|---|
| Adecuación al proceso del cliente | Demostrar un envío y viaje completo con datos del escenario del usuario. | Tareas completadas, errores y comentarios del piloto. |
| Claridad de la experiencia móvil | Reducir pasos innecesarios y mostrar estado, última actualización y acciones por rol. | Tiempo por tarea y solicitudes de ayuda. |
| Planificación comprensible | Mostrar alternativas elegibles, criterios de recomendación y responsable de aprobación. | Tiempo de planificación y comprensión de la decisión. |
| Trazabilidad | Relacionar envío, plan, viaje, incidencias, entrega y registro financiero mediante identificadores. | Capacidad de reconstruir una operación de principio a fin. |
| Evolución gradual | Priorizar funciones verificables y revisar el backlog después de cada Sprint. | Historias aceptadas con evidencia y defectos pendientes. |
| Validación comercial | Recabar disposición de pago y costos reales de operación antes de fijar tarifas. | Entrevistas comerciales y evaluación de costos del servicio. |

<div style="page-break-after: always;"></div>

## 2.2. Entrevistas

### 2.2.1. Diseño de entrevistas

Las entrevistas tienen como objetivo conocer las necesidades, dificultades y procesos actuales de los segmentos objetivo de **TrackTruck** en relación con la supervisión de vehículos, conductores, rutas y operaciones de transporte. Asimismo, buscan identificar las herramientas que utilizan actualmente, la manera en que gestionan incidencias y el nivel de importancia que tiene para ellos disponer de información en tiempo real.

La información obtenida permitirá validar las principales suposiciones planteadas durante el proceso Lean UX y determinar qué funcionalidades de TrackTruck generan mayor valor para los usuarios.

### Segmento objetivo 1: Empresas de transporte de carga

1. ¿Cuánto tiempo lleva su empresa realizando operaciones de transporte de carga?
2. ¿Cuántos vehículos y conductores aproximadamente gestionan actualmente?
3. ¿Cómo supervisan actualmente la ubicación y el recorrido de sus vehículos durante un viaje?
4. ¿Qué herramientas o tecnologías utilizan para realizar el seguimiento de sus vehículos y conductores?
5. ¿Cuáles son los principales problemas que enfrentan al supervisar sus operaciones de transporte?
6. ¿Cómo identifican actualmente retrasos, paradas no previstas, problemas en la ruta u otras incidencias durante un recorrido?
7. ¿Cómo se comunican con los conductores cuando necesitan conocer el estado de un viaje o cuando ocurre algún problema?
8. ¿Qué procedimiento siguen cuando ocurre una incidencia o emergencia durante el transporte?
9. ¿Mantienen algún registro o historial de los viajes, rutas e incidencias ocurridas? ¿Cómo gestionan actualmente esta información?
10. ¿Qué información consideran más importante visualizar para supervisar adecuadamente un vehículo durante su recorrido?
11. ¿Qué dificultades encuentran al administrar información relacionada con vehículos, conductores, rutas y viajes?
12. ¿Qué tan útil sería para su empresa contar con una plataforma que centralice el monitoreo de vehículos, recorridos, comunicación e incidencias?
13. ¿Qué funcionalidades consideraría indispensables en una plataforma de gestión y monitoreo del transporte de carga?
14. ¿Qué factores tomaría en cuenta su empresa antes de adoptar una plataforma como TrackTruck?

<div style="page-break-after: always;"></div>

### Segmento objetivo 2: Organizaciones que coordinan o contratan servicios logísticos

1. ¿Qué tipo de operaciones logísticas y de transporte gestiona actualmente su empresa?
2. ¿Con qué frecuencia necesitan supervisar vehículos, rutas o viajes durante el transporte de mercancías?
3. ¿Cómo realizan actualmente el seguimiento de las operaciones de transporte?
4. ¿Qué herramientas o sistemas utilizan para conocer la ubicación y el estado de los vehículos o cargas?
5. ¿Cuáles son las principales dificultades que encuentran al supervisar múltiples operaciones de transporte?
6. ¿Cómo detectan actualmente retrasos, paradas, problemas de tráfico u otras incidencias que puedan afectar un viaje?
7. ¿Cómo mantienen la comunicación con los conductores o responsables del transporte durante los recorridos?
8. ¿Qué información necesitan conocer para determinar si una operación de transporte se está desarrollando correctamente?
9. ¿Cómo registran y consultan actualmente la información de rutas, recorridos e incidencias de operaciones anteriores?
10. ¿Qué dificultades tienen para mantener la trazabilidad de una operación desde su inicio hasta su finalización?
11. ¿Qué tan importante es para sus operaciones disponer de información actualizada sobre vehículos, conductores y recorridos?
12. ¿Qué tan útil sería contar con una plataforma que permita visualizar y centralizar esta información en tiempo real?
13. ¿Qué funcionalidades esperaría encontrar en una plataforma como TrackTruck?
14. ¿Qué aspectos relacionados con facilidad de uso, acceso a la información o comunicación considerarían importantes para utilizar este tipo de plataforma?


<div style="page-break-after: always;"></div>

### 2.2.2. Registro de entrevistas

En esta sección se presenta el registro de las entrevistas realizadas a los usuarios pertenecientes a los segmentos objetivo de **TrackTruck**. Para cada entrevista se registrarán los datos del entrevistado, la evidencia visual, el enlace al video, el timing correspondiente y un resumen de las principales respuestas obtenidas.

---

## Segmento objetivo 1: Empresas de transporte de carga

### Entrevista 1

| Campo | Detalle |
|---|---|
| Nombres y apellidos | Gianfranco Quispe |
| Segmento objetivo | Empresas de transporte de carga |
| Cargo / actividad | Empresario del sector de transporte y logística |
| Duración | 4:34 |
| URL del video | [Ver video](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202218899_upc_edu_pe/IQDkzObcE5ATSpmZvlKaZk58ARkz3Yp5qF9_nS_ZYSTAGaQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=QOjMzT) |

<p align="center">
  <img src="assets/images/chapter2/entrevista-segmento1-1.png" width="700">
</p>

**Resumen:**  
Gianfranco Quispe es un empresario con cinco años de experiencia en el sector logístico y de transporte. Durante la entrevista destacó la importancia de utilizar tecnología para mejorar la eficiencia y seguridad de las operaciones, especialmente en zonas rurales del Perú. Actualmente emplea herramientas GPS y medios de comunicación en tiempo real para supervisar y coordinar los viajes. También recopila información de sus clientes mediante encuestas y sistemas de calificación. Frente a incrementos de demanda, aumenta temporalmente la disponibilidad de vehículos y reorganiza sus operaciones. Sus respuestas evidencian la necesidad de contar con una aplicación como **TrackTruck**, que permita centralizar la gestión de vehículos, conductores, rutas y viajes.

---

<div style="page-break-after: always;"></div>

### Entrevista 2

| Campo | Detalle |
|---|---|
| Nombres y apellidos | Diego Cisneros |
| Segmento objetivo | Empresas de transporte de carga |
| Cargo / actividad | Personal relacionado con la gestión de transporte |
| Duración | 6:25 |
| URL del video | [Ver video](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202218899_upc_edu_pe/IQA-12ReLDzQR49ealZCQkCfATl5EcCRvhjS1SzkyXFY-xU?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=Ujrc4n) |

<p align="center">
  <img src="assets/images/chapter2/entrevista-segmento1-2.png" width="700">
</p>

**Resumen:**  
Diego Cisneros considera que una aplicación móvil permitiría automatizar y optimizar diferentes procesos relacionados con el transporte, brindando mayor control sobre las operaciones. Señala que uno de los principales problemas son los retrasos ocasionados por el mal estado de algunas carreteras. Actualmente utiliza Excel para registrar información sobre los camiones, controlar su estado y programar mantenimientos según el tiempo de uso. Esto demuestra la necesidad de una solución como **TrackTruck**, donde la información de vehículos, viajes, rutas y estados pueda mantenerse centralizada y disponible de manera más rápida.

<div style="page-break-after: always;"></div>

---

### Entrevista 3

| Campo | Detalle |
|---|---|
| Nombres y apellidos | Valeria Cardenas |
| Segmento objetivo | Empresas de transporte de carga |
| Cargo / actividad | Administradora en empresa de transporte de carga |
| Duración | 4:08 |
| URL del video | [Ver video](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202218899_upc_edu_pe/IQBtRonP6CraSJUSB36JKYOyActf48po9v-Z1ghUJw-bAgE?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=6Xlw1F) |

<p align="center">
  <img src="assets/images/chapter2/entrevista-segmento1-3.png" width="700">
</p>

**Resumen:**  
Valeria Cardenas cuenta con dos años de experiencia como administradora en el sector de transporte de carga. Menciona que las condiciones geográficas y de infraestructura del país representan dificultades importantes para las operaciones. Actualmente utiliza herramientas como Excel y rastreo satelital para gestionar los envíos y consultar su avance. También considera importantes la seguridad, puntualidad y adecuada gestión de los vehículos y conductores. La entrevista evidencia la necesidad de centralizar la información operativa y mantener un historial de vehículos, viajes y recorridos mediante una solución móvil como **TrackTruck**.

<div style="page-break-after: always;"></div>

---

## Segmento objetivo 2: Organizaciones que coordinan o contratan servicios logísticos

### Entrevista 4

| Campo | Detalle |
|---|---|
| Nombres y apellidos | Rodrigo Guerra |
| Segmento objetivo | Organizaciones que coordinan o contratan servicios logísticos |
| Cargo / actividad | Emprendedor |
| Duración | 5:49 |
| URL del video | [Ver video](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202218899_upc_edu_pe/IQAV3DQLGB33SpVkVyUbv9pQAUsYOLoLLNGkZGiAaly_qig?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=wJlceN) |

<p align="center">
  <img src="assets/images/chapter2/entrevista-segmento2-1.png" width="700">
</p>

**Resumen:**  
Rodrigo Guerra es un emprendedor que depende de servicios de transporte de mercancías para desarrollar sus actividades comerciales. Durante la entrevista destacó problemas relacionados con la falta de visibilidad de los envíos y el control de los costos. Considera importante poder consultar el estado de un traslado y conocer su avance de forma sencilla. Mostró interés en utilizar una aplicación móvil que mejore la transparencia de las operaciones y destacó que la interfaz debería ser intuitiva y contar con un diseño moderno.

<div style="page-break-after: always;"></div>

---

### Entrevista 5

| Campo | Detalle |
|---|---|
| Nombres y apellidos | Jael Pinta |
| Segmento objetivo | Organizaciones que coordinan o contratan servicios logísticos |
| Cargo / actividad | Personal de empresa de mobiliario |
| Duración | 3:35 |
| URL del video | [Ver video](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202218899_upc_edu_pe/IQCYIb0z_NwBTLbajN-6r4f9AWyuPx7pVcLQDYFiSKfXhjQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=ah7IkZ) |

<p align="center">
  <img src="assets/images/chapter2/entrevista-segmento2-2.png" width="700">
</p>

**Resumen:**  
El entrevistado trabaja en una empresa dedicada al sector mobiliario y considera fundamental el servicio de transporte para realizar las entregas de sus productos. Entre los principales problemas identifica los retrasos, los posibles daños a la mercancía y la falta de comunicación con los transportistas. Considera útil disponer de una aplicación que permita conocer el estado de los envíos y mejorar la transparencia durante el traslado. También menciona como importante conocer la ubicación y el progreso de la entrega. Sus respuestas muestran interés por una solución que facilite el seguimiento y reduzca la incertidumbre durante las operaciones de transporte.

<div style="page-break-after: always;"></div>

---

### Entrevista 6

| Campo | Detalle |
|---|---|
| Nombres y apellidos | Jael Pinta |
| Segmento objetivo | Organizaciones que coordinan o contratan servicios logísticos |
| Cargo / actividad | Comerciante mayorista de prendas |
| Duración | 4:12 |
| URL del video | [Ver video](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202218899_upc_edu_pe/IQAz-85vOfF1R46gy8UA0z54AfCV6TF7BxvrpjY63Y2yBAs?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=CS9mfl) |

<p align="center">
  <img src="assets/images/chapter2/entrevista-segmento2-3.png" width="700">
</p>

**Resumen:**  
Jael Pinta se dedica a la venta mayorista de prendas hacia diferentes zonas del interior del país y utiliza servicios de transporte para realizar sus envíos. Su principal preocupación es la seguridad de la mercancía, debido a que en algunas ocasiones los productos no llegan completos o en las mismas condiciones en las que fueron enviados. También menciona que la comunicación mediante canales tradicionales puede resultar lenta y generar pérdida de tiempo al consultar el estado de los envíos. Considera importante contar con mayor información sobre el traslado y mejorar la organización y trazabilidad de las operaciones.

<div style="page-break-after: always;"></div>

---

### Entrevista 7

| Campo | Detalle |
|---|---|
| Nombres y apellidos |  Alonso Shovl |
| Segmento objetivo | Organizaciones que coordinan o contratan servicios logísticos |
| Cargo / actividad | Comerciante de equipo de ferretería |
| Duración | 8:22 |
| URL del video | [Ver video](https://upcedupe-my.sharepoint.com/:v:/g/personal/u202213553_upc_edu_pe/IQBnolRqUlm5SoIE66MFLH98AU3jHadHbl2VdK9mHX7oo6A?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=OfYgGa) |

<p align="center">
  <img src="assets/images/chapter2/entrevista-segmento2-4.png" width="700">
</p>

**Resumen:**  
Alonso habla de las dificultades que tiene a la hora de comunicarse con los conductores de los camiones y cómo es díficil mantener organizado el estado de los mismos, igual que la carga.


<div style="page-break-after: always;"></div>

### 2.2.3. Análisis de entrevistas

El registro del documento base contiene **siete entrevistas: tres del segmento 1 y cuatro del segmento 2**. El análisis siguiente se construye a partir de los resúmenes disponibles. Para reportar frecuencias o porcentajes se deberá elaborar una matriz de codificación con preguntas, respuestas y evidencia temporal de cada video; los resúmenes actuales permiten identificar temas de forma cualitativa.

#### Segmento 1: Empresas de transporte de carga

| Registro | Hallazgo presente en el resumen | Implicación para el producto |
|---|---|---|
| Gianfranco Quispe | Utiliza GPS y comunicación en tiempo real; reorganiza recursos cuando cambia la demanda. | Relacionar seguimiento, recursos y planificación de operaciones. |
| Diego Cisneros | Registra camiones y mantenimiento en Excel; identifica retrasos asociados al estado de carreteras. | Centralizar datos de flota y mantenimiento y conservar la planificación y sus cambios. |
| Valeria Cardenas | Usa Excel y rastreo satelital; valora seguridad, puntualidad y gestión de los recursos. | Facilitar la consulta móvil del estado del envío y viaje y mantener registros operacionales. |

Los tres registros aportan necesidades sobre organización y visibilidad de la operación. La definición de reglas laborales y la utilidad de una recomendación de IA requieren entrevistas específicas y pruebas adicionales.

#### Segmento 2: Organizaciones que coordinan o contratan servicios logísticos

| Registro | Hallazgo presente en el resumen | Implicación para el producto |
|---|---|---|
| Rodrigo Guerra | Falta de visibilidad de envíos y control de costos; interés en una interfaz móvil sencilla. | Consultar estado del envío y datos del servicio con una experiencia clara. |
| Participante de empresa de mobiliario | Retrasos, posibles daños y comunicación insuficiente con transportistas. | Relacionar seguimiento, incidencias y confirmación de entrega. |
| Jael Pinta | Preocupación por mercancía incompleta o dañada y demora en consultas por canales tradicionales. | Conservar evidencia de carga, entrega e incidencias e historial de la operación. |
| Alonso Shovl | Dificultad para comunicarse con conductores y organizar el estado de la carga. | Facilitar el acceso a contacto autorizado y al estado del envío y viaje. |

Estos cuatro registros describen principalmente experiencias de empresas que utilizan servicios de transporte. Para representar a coordinadores internos, operarios de almacén y responsables de facturación se deberán incorporar entrevistas de esos perfiles.

#### Relación con el alcance ampliado

| Necesidad | Sustento disponible | Contextos relacionados |
|---|---|---|
| Seguimiento y consulta del estado | Resúmenes de los segmentos 1 y 2. | Shipment Management, Trip Execution, Tracking & Geolocation. |
| Organización de vehículos y mantenimiento | Resúmenes de Diego Cisneros y Valeria Cardenas. | Fleet Management, Maintenance Management. |
| Comunicación e incidencias | Resúmenes de participantes de ambos segmentos. | Incident Management, Trip Execution y acceso al contacto desde la app. |
| Seguridad e integridad de la mercancía | Resúmenes de mobiliario y Jael Pinta. | Warehouse Operations, Delivery Management, Operational History. |
| Costos del servicio | Resumen de Rodrigo Guerra. | Billing & Payments; detalle comercial por validar. |
| Jornadas, elegibilidad e IA | Ampliación de requisitos del proyecto. | Workforce Management, Time & Attendance, Driver Safety & Compliance, Dispatch Planning; validación de usuarios pendiente. |

La evidencia permite orientar el backlog inicial. La aceptación del alcance ampliado y de sus reglas se comprobará con investigación adicional y con pruebas de los incrementos implementados.

<div style="page-break-after: always;"></div>

## 2.3. Needfinding


### 2.3.1. User Personas

Las siguientes fichas de **User Persona** fueron elaboradas en **UXPressia** a partir del análisis de los segmentos objetivo de TrackTruck, considerando las necesidades, comportamientos, objetivos y dificultades identificadas durante el proceso de entrevistas. Cada ficha representa un arquetipo de usuario que permite comprender mejor el contexto en el que se desarrollan las operaciones de transporte y las necesidades que TrackTruck busca atender.

Para el primer segmento, correspondiente a **empresas de transporte de carga**, se identificó un perfil relacionado con la gestión y supervisión de flotas, cuyo principal objetivo es mantener control sobre los vehículos, conductores y recorridos. Este usuario necesita conocer la ubicación de sus unidades, detectar retrasos o incidencias y mantener comunicación con los conductores para responder oportunamente ante situaciones que puedan afectar el transporte.

Para el segundo segmento, correspondiente a **organizaciones que coordinan o contratan servicios logísticos**, se identificó un perfil orientado a la coordinación y seguimiento de múltiples operaciones de transporte. Este usuario valora especialmente el acceso rápido a información actualizada, la trazabilidad de los recorridos y la posibilidad de centralizar información sobre vehículos, conductores, rutas e incidencias para facilitar la supervisión y toma de decisiones.

<div style="page-break-after: always;"></div>

**1. Primer segmento: Empresas de transporte de carga**

<p align="center">
  <img
    src="assets/images/chapter2/user-persona1.png"
    alt="User Persona - Empresas de transporte de carga"
    style="max-width: 95%; max-height: 230mm; width: auto; height: auto;"
  />
</p>

<div style="page-break-after: always;"></div>

**2. Segundo segmento: Organizaciones que coordinan o contratan servicios logísticos**

<p align="center">
  <img
    src="assets/images/chapter2/user-persona2.png"
    alt="User Persona - Empresas de transporte de carga"
    style="max-width: 95%; max-height: 230mm; width: auto; height: auto;"
  />
</p>


<div style="page-break-after: always;"></div>

### 2.3.2. User Task Matrix

El **User Task Matrix** permite identificar y comparar las principales tareas que realizan los User Personas de los segmentos objetivo de TrackTruck para alcanzar sus objetivos dentro de las operaciones de transporte.

Para este análisis se consideran dos User Personas. **Carlos Mendoza** representa al segmento de empresas de transporte de carga y desempeña funciones relacionadas con la supervisión de vehículos y conductores. Por otro lado, **Andrea Salazar** representa al segmento de organizaciones que coordinan o contratan servicios logísticos y se encarga principalmente de coordinar y supervisar las operaciones de transporte.

Las tareas presentadas corresponden a actividades propias de cada usuario dentro de su contexto de trabajo, independientemente de la existencia de TrackTruck.


| **User Task** | **Carlos Mendoza** | | **Andrea Salazar** | |
|---|---|---|---|---|
| | **Frecuencia** | **Importancia** | **Frecuencia** | **Importancia** |
| Supervisar la ubicación de los vehículos durante los recorridos | Siempre | Alta | Siempre | Alta |
| Verificar el cumplimiento de las rutas planificadas | Siempre | Alta | Siempre | Alta |
| Comunicarse con los conductores durante las operaciones | Siempre | Alta | A veces | Alta |
| Identificar retrasos, paradas o problemas durante un recorrido | Siempre | Alta | Siempre | Alta |
| Atender y coordinar acciones frente a incidencias durante el transporte | A veces | Alta | A veces | Alta |
| Revisar el estado de los conductores y vehículos asignados a una operación | Siempre | Alta | A veces | Media |
| Coordinar diferentes operaciones de transporte simultáneamente | A veces | Media | Siempre | Alta |
| Registrar información relacionada con los viajes realizados | Siempre | Media | Siempre | Media |
| Consultar información de recorridos y operaciones anteriores | A veces | Media | A veces | Media |
| Informar sobre el estado y progreso de una operación de transporte | A veces | Media | Siempre | Alta |
| Evaluar el cumplimiento de una operación al finalizar el recorrido | Siempre | Alta | Siempre | Alta |

<div style="page-break-after: always;"></div>


### Análisis de la User Task Matrix

La matriz evidencia que ambos User Personas comparten como tareas de **alta importancia** la supervisión de los recorridos, la verificación del cumplimiento de las rutas, la identificación de retrasos o incidencias y la evaluación del cumplimiento de las operaciones. Esto demuestra que ambos segmentos requieren mantener visibilidad constante sobre el desarrollo del transporte.

En el caso de **Carlos Mendoza**, debido a su rol como supervisor de flota, destacan con mayor frecuencia las tareas relacionadas con la supervisión directa de vehículos y conductores, la comunicación durante los recorridos y la verificación del estado de los recursos asignados a cada operación.

Por otro lado, **Andrea Salazar**, como coordinadora de operaciones logísticas, realiza con mayor frecuencia tareas relacionadas con la coordinación simultánea de diferentes operaciones y la comunicación del estado y progreso de los transportes.

La principal coincidencia entre ambos perfiles se encuentra en la necesidad de conocer el estado de las operaciones y responder oportunamente ante situaciones que puedan afectar los recorridos. La principal diferencia radica en que el primer User Persona presenta un enfoque más orientado al **control de la flota y los conductores**, mientras que el segundo tiene un enfoque relacionado con la **coordinación y seguimiento general de las operaciones logísticas**.


<div style="page-break-after: always;"></div>


### 2.3.3. Empathy Maps

En esta sección se presentan los **Empathy Maps** elaborados en **UXPressia** para cada uno de los User Personas identificados en los segmentos objetivo de TrackTruck. Estos mapas permiten comprender con mayor profundidad las necesidades, comportamientos, pensamientos, preocupaciones y expectativas de los usuarios dentro de su contexto de trabajo.

Para su elaboración, se colocó a cada User Persona como elemento central y se analizaron las observaciones obtenidas durante las entrevistas. A partir de ello, se organizaron los principales hallazgos considerando qué necesita hacer el usuario, qué dice, qué ve, qué hace, qué escucha y qué piensa o siente. Finalmente, se identificaron sus principales **Pains** y **Gains**, los cuales permiten reconocer los problemas que enfrenta actualmente y los resultados que espera obtener.


#### 1. Empathy Map del primer segmento: Empresas de transporte de carga

El primer Empathy Map corresponde a **Carlos Mendoza**, supervisor de flota y representante del segmento de empresas de transporte de carga. Este perfil se caracteriza por la necesidad de mantener control sobre los vehículos y conductores durante los recorridos, verificar el cumplimiento de las rutas y responder oportunamente ante retrasos o incidencias.

Entre sus principales preocupaciones se encuentran la dificultad para conocer inmediatamente lo que ocurre durante un recorrido, la necesidad de comunicarse constantemente con los conductores y la falta de información centralizada sobre viajes anteriores. Como principales resultados esperados, busca disponer de mayor visibilidad sobre su flota, responder rápidamente ante problemas y mantener un mejor registro de las operaciones realizadas.

![Empathy Map - Carlos Mendoza](assets/images/chapter2/empathy-map1.png)


<div style="page-break-after: always;"></div>

#### 2. Empathy Map del segundo segmento: Organizaciones que coordinan o contratan servicios logísticos

El segundo Empathy Map corresponde a **Andrea Salazar**, coordinadora de operaciones y representante del segmento de organizaciones que coordinan o contratan servicios logísticos. Este perfil necesita coordinar y supervisar diferentes operaciones de transporte, conocer el progreso de los recorridos e identificar situaciones que puedan afectar el cumplimiento de las operaciones.

Sus principales preocupaciones están relacionadas con la dificultad para supervisar simultáneamente diferentes operaciones, la información dispersa entre distintos medios y la necesidad de obtener información actualizada cuando ocurre un retraso o incidencia. Como principales resultados esperados, busca centralizar la información de las operaciones, mejorar la trazabilidad de los recorridos y disponer de información que facilite la toma de decisiones.

![Empathy Map - Andrea Salazar](assets/images/chapter2/empathy-map2.png)

<div style="page-break-after: always;"></div>

### 2.3.4. As-Is Scenario Mapping

En esta sección se presentan los **As-Is Scenario Mapping** elaborados en **LucidChart** para los User Personas de cada segmento objetivo. Estos escenarios representan la manera en que los usuarios realizan actualmente sus actividades de supervisión y coordinación del transporte de carga **sin contar con TrackTruck**, permitiendo identificar sus acciones, pensamientos y emociones durante las diferentes etapas de una operación.

Para su elaboración, el equipo inició con una etapa de preparación tomando como referencia los User Personas, las entrevistas y los hallazgos obtenidos durante el Needfinding. Posteriormente, se realizó una lluvia de ideas individual para identificar las principales actividades, pensamientos y emociones experimentadas por cada usuario. Los resultados fueron revisados en conjunto y agrupados en diferentes fases que representan el desarrollo de una operación de transporte.

Finalmente, se identificaron las áreas positivas, negativas y **blank areas** presentes durante la experiencia. Las áreas positivas representan situaciones que actualmente funcionan de manera adecuada; las negativas corresponden a dificultades, frustraciones o problemas experimentados por los usuarios; mientras que las blank areas representan aspectos sobre los cuales todavía es necesario obtener mayor información.

Cada As-Is Scenario Mapping se encuentra organizado mediante las filas **Phases, Doing, Thinking y Feeling**.

#### 1. As-Is Scenario Mapping del primer segmento: Empresas de transporte de carga

El primer escenario corresponde a **Carlos Mendoza**, supervisor de flota y representante del segmento de empresas de transporte de carga. El escenario representa el proceso actual que realiza para preparar un viaje, supervisar el recorrido de los vehículos, atender posibles incidencias y revisar el cumplimiento de la operación.

Las fases identificadas para este escenario son **Preparación del viaje, Inicio del recorrido, Supervisión del recorrido, Gestión de incidencias y Finalización del viaje**.

Durante este proceso, Carlos debe consultar diferentes fuentes de información y mantener comunicación frecuente con los conductores para conocer el estado de las unidades. Los principales puntos negativos aparecen cuando necesita identificar rápidamente retrasos, paradas o incidencias y no dispone de toda la información de manera centralizada.

![As-Is Scenario Mapping - Carlos Mendoza](assets/images/chapter2/as-is-scenario-map1.jpg)


<div style="page-break-after: always;"></div>

#### 2. As-Is Scenario Mapping del segundo segmento: Organizaciones que coordinan o contratan servicios logísticos

El segundo escenario corresponde a **Andrea Salazar**, coordinadora de operaciones y representante del segmento de organizaciones que coordinan o contratan servicios logísticos. El escenario representa el proceso actual que realiza para coordinar diferentes operaciones de transporte, realizar seguimiento a los recorridos, gestionar problemas y verificar posteriormente el cumplimiento de las operaciones.

Las fases identificadas para este escenario son **Planificación de operaciones, Coordinación del transporte, Seguimiento de operaciones, Gestión de incidencias y Evaluación de resultados**.

Durante este proceso, Andrea necesita consultar constantemente información sobre diferentes vehículos y recorridos, además de mantener comunicación con las personas involucradas en cada operación. Los principales puntos negativos se presentan cuando debe supervisar varias operaciones simultáneamente o cuando necesita obtener rápidamente información actualizada sobre un retraso o incidencia.

![As-Is Scenario Mapping - Andrea Salazar](assets/images/chapter2/as-is-scenario-map2.jpg)


<div style="page-break-after: always;"></div>

# Capítulo III: Requirements Elicitation & Analysis

En esta sección se especifican los principales requisitos de **TrackTruck** a partir de la información obtenida durante las entrevistas y el proceso de Needfinding. Los hallazgos identificados permiten comprender las necesidades, dificultades y objetivos de los segmentos analizados y utilizarlos como base para definir las funcionalidades que deberá ofrecer la solución.

La especificación de requisitos comprende el **To-Be Scenario Mapping**, las **User Stories**, el **Impact Map** y el **Product Backlog**, permitiendo transformar las necesidades identificadas en requisitos concretos para el desarrollo de TrackTruck.


## 3.1. To-Be Scenario Mapping

Los escenarios To-Be conservan los dos arquetipos del documento base y amplían sus tareas con la planificación y trazabilidad del flujo logístico. Las nuevas experiencias son propuestas que se validarán con usuarios. Las figuras se actualizarán con el contenido siguiente.

### 1. To-Be Scenario Mapping del primer segmento: Empresas de transporte de carga

Carlos Mendoza supervisará la operación desde la app móvil. El backend aplicará las reglas y conservará los cambios, mientras la interfaz mostrará las acciones permitidas y el estado de la información.

| Phase | Doing | Thinking | Feeling |
|---|---|---|---|
| Preparar recursos | Consulta flota, mantenimiento, disponibilidad y jornada. | ¿Qué recursos cumplen las restricciones para este viaje? | Mayor claridad al reunir información relacionada. |
| Planificar despacho | Revisa alternativas de ruta, conductor y vehículo; consulta los criterios de la recomendación y aprueba el plan. | ¿La propuesta respeta disponibilidad, descansos y mantenimiento? | Confianza condicionada a los datos y explicación disponibles. |
| Iniciar y supervisar | Verifica el viaje programado y consulta ubicaciones con su fecha de captura. | ¿El vehículo sigue el plan y el reporte es reciente? | Mayor control, con aviso cuando los datos estén antiguos. |
| Atender incidencias | Consulta el reporte, accede al contacto y solicita replanificación si corresponde. | ¿Qué acción permite continuar de forma adecuada? | Atención enfocada en la situación registrada. |
| Revisar resultado | Consulta finalización del viaje, entregas e historial. | ¿Qué ocurrió y qué quedó pendiente? | Mejor comprensión del cierre y sus excepciones. |

![To-Be — Carlos Mendoza](assets/images/chapter3/to-be-scenario-map1.png)

<div style="page-break-after: always;"></div>

### 2. To-Be Scenario Mapping del segundo segmento: Organizaciones que coordinan o contratan servicios logísticos

Andrea Salazar coordinará operaciones y relacionará información del envío, preparación, viaje, entrega e historial. Las consultas financieras estarán disponibles conforme a sus permisos.

| Phase | Doing | Thinking | Feeling |
|---|---|---|---|
| Registrar operación | Relaciona cliente, solicitud de transporte y carga. | ¿La solicitud tiene información suficiente para procesarse? | Claridad sobre el envío y sus requisitos. |
| Preparar despacho | Comprueba preparación de carga y revisa prioridad y recursos elegibles. | ¿Qué puede despacharse y qué requiere atención? | Mayor organización de las operaciones. |
| Coordinar transporte | Aprueba la planificación y consulta el avance de los viajes. | ¿Qué envíos están en curso y qué información está actualizada? | Visibilidad sobre varias operaciones. |
| Resolver excepciones | Revisa incidencias, interrupciones y entregas parciales o fallidas. | ¿Qué ocurrió y quién debe actuar? | Menor incertidumbre gracias a los registros. |
| Cerrar y evaluar | Revisa confirmación de entrega, cobros, historial e indicadores. | ¿Qué operación terminó y qué registros respaldan el resultado? | Comprensión del servicio y de sus pendientes. |

![To-Be — Andrea Salazar](assets/images/chapter3/to-be-scenario-map2.png)

<div style="page-break-after: always;"></div>

## 3.2. User Stories

Las historias US01–US50 conservan sus identificadores del documento base y se ajustan a los límites del dominio vigente. Se incorporan US51–US80 para cubrir las capacidades ampliadas. Constituyen requisitos para implementar y validar; su inclusión en el informe no establece que estén terminadas.

**Condiciones comunes de aceptación:** el backend valida autenticación, rol y acceso a la organización y recurso para toda operación protegida; valida entradas; conserva auditoría de cambios sensibles; aplica idempotencia donde se requiere; y devuelve errores consistentes. El frontend muestra los estados de carga, datos vacíos y error correspondientes. Las pruebas incluyen casos válidos, inválidos y acceso ajeno conforme al riesgo de cada historia.

Los datos de perfil de acceso permanecen en Identity & Access; las fichas de cliente, empleado y conductor tienen propietarios distintos. Las llamadas utilizan el marcador nativo del móvil. Las rutas y selección de recursos pertenecen a Dispatch Planning, mientras Trip Execution conserva el plan aprobado utilizado por el viaje.

<div style="page-break-after: always;"></div>

### Primary Functionality (Primary User Stories)

| Epic / Story ID | Título | Descripción | Criterios de aceptación | Bounded context responsable | Relacionado con |
| --- | --- | --- | --- | --- | --- |
| **EP01** | **Gestión de organizaciones y clientes** | Epic del producto. | Se acepta a través de las historias relacionadas. | — | EP01 |
| US01 | Registrar empresa | Como representante de una empresa de transporte o logística, deseo registrar mi empresa para comenzar a gestionar mis operaciones de transporte en TrackTruck. | **Scenario 1: Registro exitoso** <br> **Given** que ingreso los datos obligatorios de la empresa, <br> **When** confirmo el registro, <br> **Then** el sistema registra la empresa correctamente. | Customer Management | EP01 |
| US02 | Visualizar información de la empresa | Como responsable de operaciones, deseo consultar la información de mi empresa para verificar los datos registrados. | **Scenario 1: Consulta exitosa** <br> **Given** que la empresa se encuentra registrada, <br> **When** accedo a su información, <br> **Then** el sistema muestra los datos correspondientes. | Customer Management | EP01 |
| US53 | Registrar cliente del servicio | Como responsable de operaciones, deseo registrar los clientes del servicio logístico para relacionarlos con sus envíos y cobros. | **Scenario 1:** **Given** datos válidos del cliente y organización propietaria; **When** registro el cliente; **Then** Customer Management conserva su ficha y datos de contacto.<br>**Scenario 2:** Given datos obligatorios ausentes; When guardo; Then se rechaza sin crear un cliente incompleto. | Customer Management | EP01 |
| **EP02** | **Gestión de vehículos** | Epic del producto. | Se acepta a través de las historias relacionadas. | — | EP02 |
| US03 | Registrar vehículo | Como supervisor de flota, deseo registrar un vehículo para incluirlo en las operaciones de transporte de mi empresa. | **Scenario 1:** **Given** datos válidos, placa no repetida en la organización y capacidad positiva; **When** registro el vehículo; **Then** se crea con estado administrativo ACTIVE.<br>**Scenario 2:** Given datos inválidos o placa repetida; When registro; Then se rechaza sin crear otro vehículo. La aptitud para despacho se evalúa con mantenimiento y reservas. | Fleet Management | EP02 |
| US04 | Consultar vehículos | Como supervisor de flota, deseo visualizar los vehículos registrados para conocer las unidades disponibles de la empresa. | **Scenario 1: Vehículos disponibles** <br> **Given** que existen vehículos registrados, <br> **When** accedo a la sección de vehículos, <br> **Then** el sistema muestra las unidades pertenecientes a la empresa. | Fleet Management | EP02 |
| US05 | Actualizar información de vehículo | Como supervisor de flota, deseo actualizar la información de un vehículo para mantener sus datos correctos. | **Scenario 1: Actualización exitosa** <br> **Given** que selecciono un vehículo existente, <br> **When** modifico sus datos y confirmo los cambios, <br> **Then** el sistema almacena la información actualizada. | Fleet Management | EP02 |
| US23 | Consultar detalle de vehículo | Como supervisor de flota, deseo consultar el detalle de un vehículo para conocer su información y los viajes asociados. | **Scenario 1: Consulta exitosa** <br> **Given** que existe un vehículo registrado, <br> **When** selecciono el vehículo, <br> **Then** el sistema muestra su información disponible. | Fleet Management | EP02 |
| **EP03** | **Gestión de conductores** | Epic del producto. | Se acepta a través de las historias relacionadas. | — | EP03 |
| US06 | Registrar conductor | Como supervisor de flota, deseo registrar un conductor para asignarlo posteriormente a las operaciones de transporte. | **Scenario 1:** **Given** datos de conductor válidos y licencia no repetida en la organización; **When** registro el conductor; **Then** se crea su ficha operativa.<br>**Scenario 2:** Given datos inválidos o una licencia repetida; When registro; Then se rechaza la operación. | Fleet Management | EP03 |
| US07 | Consultar conductores | Como supervisor de flota, deseo consultar las fichas de conductores para conocer sus datos y estado administrativo. | **Scenario 1:** **Given** conductores registrados en mi organización; **When** consulto la lista; **Then** se muestran sus datos y estado; la elegibilidad para un despacho se consulta por separado. | Fleet Management | EP03 |
| US08 | Actualizar información de conductor | Como supervisor de flota, deseo actualizar los datos de un conductor para mantener su información vigente. | **Scenario 1: Actualización exitosa** <br> **Given** que selecciono un conductor registrado, <br> **When** modifico y guardo sus datos, <br> **Then** el sistema actualiza la información del conductor. | Fleet Management | EP03 |
| US24 | Consultar detalle de conductor | Como supervisor de flota, deseo consultar el detalle de un conductor para conocer su información y los viajes en los que ha participado. | **Scenario 1: Consulta exitosa** <br> **Given** que existe un conductor registrado, <br> **When** selecciono al conductor, <br> **Then** el sistema muestra su información disponible. | Fleet Management | EP03 |
| **EP04** | **Ejecución de viajes** | Epic del producto. | Se acepta a través de las historias relacionadas. | — | EP04 |
| US10 | Registrar viaje programado | Como responsable de operaciones, deseo registrar un viaje a partir de un plan aprobado para ejecutar el transporte con recursos definidos. | **Scenario 1:** **Given** un plan aprobado y no utilizado para crear otro viaje; **When** confirmo el registro del viaje; **Then** Trip Execution crea un viaje SCHEDULED con referencias a plan, conductor, vehículo y envíos.<br>**Scenario 2:** Given el mismo identificador de aprobación reenviado; When se procesa; Then se recupera el mismo viaje sin duplicarlo. | Trip Execution | EP04 |
| US13 | Consultar viajes activos | Como responsable de operaciones, deseo visualizar los viajes activos para conocer qué operaciones se encuentran actualmente en ejecución. | **Scenario 1: Consulta de viajes** <br> **Given** que existen viajes activos, <br> **When** accedo a las operaciones actuales, <br> **Then** el sistema muestra los viajes que se encuentran en ejecución. | Trip Execution | EP04 |
| US26 | Consultar detalle de viaje activo | Como responsable de operaciones, deseo consultar el detalle de un viaje activo para conocer su vehículo, conductor, ruta y estado actual. | **Scenario 1: Viaje activo** <br> **Given** que existe un viaje en ejecución, <br> **When** selecciono el viaje, <br> **Then** el sistema muestra la información actual de la operación. | Trip Execution | EP04 |
| US27 | Iniciar viaje | Como conductor, deseo iniciar el viaje que me fue asignado para indicar que la operación de transporte ha comenzado. | **Scenario 1:** **Given** un viaje SCHEDULED, conductor autorizado y validaciones obligatorias vigentes; **When** confirmo el inicio; **Then** el backend cambia a IN_PROGRESS, guarda startedAt y publica TripStarted.<br>**Scenario 2:** Given un estado distinto o una restricción impeditiva; When inicio; Then se rechaza sin cambiar el viaje. | Trip Execution | EP04 |
| US28 | Finalizar viaje | Como conductor, deseo finalizar la ejecución del viaje para registrar el término del recorrido. | **Scenario 1:** **Given** un viaje IN_PROGRESS que puedo operar; **When** confirmo la finalización del recorrido; **Then** se cambia a COMPLETED, se guarda completedAt y se publica TripCompleted.<br>**Scenario 2:** Given una solicitud repetida; When se procesa; Then no se duplica el cambio. Delivery Management conserva por separado la confirmación de cada envío. | Trip Execution | EP04 |
| US29 | Visualizar estado de un viaje | Como responsable de operaciones, deseo visualizar el estado de un viaje para conocer si se encuentra pendiente, en curso o finalizado. | **Scenario 1:** **Given** un viaje que puedo consultar; **When** visualizo su detalle; **Then** se muestra SCHEDULED, IN_PROGRESS, COMPLETED o CANCELLED con su etiqueta y fechas correspondientes. | Trip Execution | EP04 |
| US71 | Cancelar viaje programado | Como responsable de operaciones, deseo cancelar un viaje programado con motivo para liberar recursos y mantener el registro de la decisión. | **Scenario 1:** **Given** un viaje SCHEDULED y permiso de cancelación; **When** confirmo el motivo; **Then** se cambia a CANCELLED y Dispatch Planning libera las reservas según el evento.<br>**Scenario 2:** Given un viaje COMPLETED; When intento cancelarlo; Then se rechaza la transición. | Trip Execution | EP04 |
| **EP05** | **Seguimiento y geolocalización** | Epic del producto. | Se acepta a través de las historias relacionadas. | — | EP05 |
| US14 | Visualizar ubicación del vehículo | Como supervisor de flota, deseo visualizar la ubicación actual de un vehículo para conocer dónde se encuentra durante el viaje. | **Scenario 1:** **Given** un viaje accesible y una ubicación válida recibida; **When** consulto el mapa; **Then** se muestra la última posición y su fecha de captura.<br>**Scenario 2:** Given que no existe ubicación; When consulto; Then se muestra el estado sin datos de posición. | Tracking & Geolocation | EP05 |
| US15 | Visualizar recorrido del viaje | Como responsable de operaciones, deseo visualizar el recorrido realizado por un vehículo para supervisar el progreso de la operación. | **Scenario 1: Recorrido disponible** <br> **Given** que existe información de geolocalización del viaje, <br> **When** visualizo el recorrido, <br> **Then** el sistema representa en el mapa el trayecto registrado. | Tracking & Geolocation | EP05 |
| US16 | Identificar paradas durante el recorrido | Como supervisor de flota, deseo identificar las paradas realizadas durante un viaje para comprender mejor el desarrollo del recorrido. | **Scenario 1:** **Given** reportes válidos que demuestran inmovilidad durante al menos 10 minutos conforme al umbral configurado; **When** el backend procesa el seguimiento; **Then** se registra una parada con ubicación e inicio.<br>**Scenario 2:** Given ausencia de reportes o inmovilidad menor al umbral; When se evalúa; Then no se confirma automáticamente una parada. | Tracking & Geolocation | EP05 |
| US17 | Identificar retrasos en el viaje | Como responsable de operaciones, deseo identificar retrasos durante un viaje para tomar decisiones oportunamente. | **Scenario 1:** **Given** un viaje con referencia de llegada estimada y datos suficientes de seguimiento; **When** se evalúa su avance; **Then** Trip Execution informa el retraso estimado, su referencia temporal y la fecha de evaluación.<br>**Scenario 2:** Given datos insuficientes; When consulto; Then se informa que la estimación no está disponible. | Trip Execution | EP05 |
| US30 | Visualizar vehículos en mapa | Como supervisor de flota, deseo visualizar los vehículos que se encuentran realizando viajes en un mapa para supervisar la flota desde una vista centralizada. | **Scenario 1: Vehículos activos** <br> **Given** que existen vehículos realizando viajes, <br> **When** accedo al mapa de monitoreo, <br> **Then** el sistema muestra sus ubicaciones disponibles. | Tracking & Geolocation | EP05 |
| US31 | Seleccionar vehículo desde el mapa | Como supervisor de flota, deseo seleccionar un vehículo desde el mapa para consultar rápidamente la información de su operación actual. | **Scenario 1: Selección de vehículo** <br> **Given** que el mapa muestra un vehículo activo, <br> **When** selecciono su marcador, <br> **Then** el sistema muestra información relacionada con el viaje. | Tracking & Geolocation | EP05 |
| US32 | Consultar última ubicación conocida | Como responsable de operaciones, deseo consultar la última ubicación conocida de un vehículo para disponer de información cuando no exista una actualización reciente. | **Scenario 1:** **Given** no hay un reporte reciente y existe una posición anterior; **When** consulto el vehículo; **Then** se muestra la última posición conocida, recordedAt y un aviso de antigüedad; no se presenta como ubicación actual confirmada. | Tracking & Geolocation | EP05 |
| US33 | Visualizar progreso del recorrido | Como responsable de operaciones, deseo visualizar el progreso de un recorrido para conocer el avance de un vehículo hacia su destino. | **Scenario 1: Viaje en curso** <br> **Given** que el vehículo se encuentra realizando un viaje, <br> **When** consulto el recorrido, <br> **Then** el sistema muestra la información disponible sobre su progreso. | Tracking & Geolocation | EP05 |
| US34 | Consultar información de una parada | Como supervisor de flota, deseo consultar una parada identificada durante un recorrido para conocer dónde ocurrió dentro del viaje. | **Scenario 1: Parada disponible** <br> **Given** que existe una parada registrada, <br> **When** selecciono la parada, <br> **Then** el sistema muestra su información asociada. | Tracking & Geolocation | EP05 |
| US72 | Sincronizar reportes de ubicación pendientes | Como conductor, deseo conservar temporalmente reportes cuando pierdo conexión y reenviarlos al recuperarla para mantener el seguimiento sin duplicaciones. | **Scenario 1:** **Given** captura autorizada y pérdida de conexión; **When** se recupera una conexión permitida por el sistema operativo; **Then** la app reenvía reportes persistidos con reportId y recordedAt originales.<br>**Scenario 2:** Given reportes repetidos o fuera de orden; When llegan; Then el backend deduplica y mantiene la posición más reciente por fecha de captura. | Tracking & Geolocation | EP05 |
| US73 | Actualizar motivo de parada | Como responsable autorizado, deseo registrar o corregir el motivo de una parada para distinguir descansos, esperas e incidencias. | **Scenario 1:** **Given** una parada existente y permiso de edición; **When** actualizo su motivo; **Then** se conserva el motivo y la auditoría del cambio sin alterar tiempos registrados.<br>**Scenario 2:** Given una parada ajena; When intento editar; Then se restringe el acceso. | Tracking & Geolocation | EP05 |
| **EP06** | **Gestión de incidencias** | Epic del producto. | Se acepta a través de las historias relacionadas. | — | EP06 |
| US18 | Registrar incidencia | Como conductor, deseo registrar una incidencia durante el recorrido para informar a la empresa sobre una situación que afecta el viaje. | **Scenario 1: Incidencia registrada** <br> **Given** que el conductor se encuentra realizando un viaje, <br> **When** registra la información de una incidencia, <br> **Then** el sistema la relaciona con la operación correspondiente. | Incident Management | EP06 |
| US19 | Consultar incidencias de un viaje | Como responsable de operaciones, deseo visualizar las incidencias de un viaje para conocer los problemas ocurridos durante el recorrido. | **Scenario 1: Consulta exitosa** <br> **Given** que existen incidencias registradas, <br> **When** consulto el viaje, <br> **Then** el sistema muestra las incidencias asociadas. | Incident Management | EP06 |
| US35 | Visualizar incidencias en el recorrido | Como responsable de operaciones, deseo visualizar las incidencias asociadas al recorrido para identificar dónde ocurrieron los problemas durante el viaje. | **Scenario 1: Incidencias disponibles** <br> **Given** que existen incidencias asociadas al viaje, <br> **When** consulto el recorrido, <br> **Then** el sistema muestra las incidencias registradas. | Incident Management | EP06 |
| US36 | Consultar detalle de incidencia | Como responsable de operaciones, deseo consultar el detalle de una incidencia para comprender la situación reportada durante el viaje. | **Scenario 1: Consulta exitosa** <br> **Given** que existe una incidencia registrada, <br> **When** selecciono la incidencia, <br> **Then** el sistema muestra su información correspondiente. | Incident Management | EP06 |
| US37 | Consultar incidencias anteriores | Como supervisor de flota, deseo consultar incidencias ocurridas en operaciones anteriores para revisar los problemas registrados durante los viajes. | **Scenario 1: Historial disponible** <br> **Given** que existen incidencias anteriores, <br> **When** accedo al historial de incidencias, <br> **Then** el sistema muestra los registros disponibles. | Incident Management | EP06 |
| **EP07** | **Contacto con conductores desde la app** | Epic del producto. | Se acepta a través de las historias relacionadas. | — | EP07 |
| US20 | Abrir marcador para contactar al conductor | Como responsable de operaciones, deseo iniciar una llamada con el conductor asignado para comunicarme rápidamente cuando necesite información sobre el viaje. | **Scenario 1:** **Given** el conductor del viaje tiene un teléfono disponible y tengo permiso para consultarlo; **When** elijo llamar; **Then** la app abre el marcador telefónico del dispositivo con ese número.<br>**Scenario 2:** Given que no hay teléfono; When consulto la acción; Then se informa su indisponibilidad. El usuario confirma la llamada en el marcador. | Trip Execution; Fleet Management; app móvil | EP07 |
| US38 | Consultar contacto desde el viaje | Como responsable de operaciones, deseo consultar los datos de contacto del conductor desde el viaje para identificar a quién comunicarme. | **Scenario 1:** **Given** un viaje con conductor y permiso de consulta; **When** abro su contacto; **Then** se muestran el nombre y teléfono disponible del conductor asignado.<br>**Scenario 2:** Given un cambio de conductor aprobado; When actualizo la consulta; Then se muestran los datos de la asignación vigente. | Trip Execution; Fleet Management; app móvil | EP07 |
| **EP08** | **Historial operacional** | Epic del producto. | Se acepta a través de las historias relacionadas. | — | EP08 |
| US21 | Consultar historial de viajes | Como responsable de operaciones, deseo consultar los viajes realizados anteriormente para revisar las operaciones de transporte de la empresa. | **Scenario 1: Historial disponible** <br> **Given** que existen viajes finalizados, <br> **When** accedo al historial, <br> **Then** el sistema muestra las operaciones anteriores. | Operational History | EP08 |
| US22 | Consultar detalle de viaje finalizado | Como responsable de operaciones, deseo consultar el detalle de un viaje finalizado para revisar el vehículo, conductor, ruta, recorrido e incidencias relacionadas. | **Scenario 1: Detalle disponible** <br> **Given** que selecciono un viaje finalizado, <br> **When** solicito visualizar sus detalles, <br> **Then** el sistema muestra la información registrada durante la operación. | Operational History | EP08 |
| US39 | Filtrar historial de viajes | Como responsable de operaciones, deseo filtrar los viajes anteriores para encontrar con mayor facilidad una operación específica. | **Scenario 1: Aplicación de filtro** <br> **Given** que existen viajes registrados, <br> **When** aplico un criterio disponible, <br> **Then** el sistema muestra los viajes que cumplen con dicho criterio. | Operational History | EP08 |
| US40 | Consultar historial de un vehículo | Como supervisor de flota, deseo consultar los viajes realizados por un vehículo para revisar su participación en operaciones anteriores. | **Scenario 1: Historial disponible** <br> **Given** que el vehículo ha participado en viajes, <br> **When** consulto su historial, <br> **Then** el sistema muestra sus operaciones anteriores. | Operational History | EP08 |
| US41 | Consultar historial de un conductor | Como supervisor de flota, deseo consultar los viajes realizados por un conductor para revisar las operaciones en las que participó. | **Scenario 1: Historial disponible** <br> **Given** que el conductor ha participado en viajes, <br> **When** consulto su historial, <br> **Then** el sistema muestra las operaciones asociadas. | Operational History | EP08 |
| US42 | Consultar historial de una ruta | Como responsable de operaciones, deseo consultar los viajes realizados sobre una ruta para revisar las operaciones asociadas a dicho recorrido. | **Scenario 1: Operaciones existentes** <br> **Given** que existen viajes asociados a la ruta, <br> **When** consulto su historial, <br> **Then** el sistema muestra las operaciones registradas. | Operational History | EP08 |
| US79 | Consultar historial consolidado | Como responsable de operaciones, deseo consultar los eventos relacionados de envío, plan, viaje, entrega y cobro para reconstruir la operación completa. | **Scenario 1:** **Given** eventos autorizados recibidos de varios contextos; **When** consulto la operación; **Then** se muestran eventId, origen, momento del hecho y correlación con fecha de actualización.<br>**Scenario 2:** Given un evento repetido; When se procesa; Then aparece una sola vez; el orden se reconstruye con origen y secuencia del agregado. | Operational History | EP08 |
| **EP09** | **Resumen e indicadores** | Epic del producto. | Se acepta a través de las historias relacionadas. | — | EP09 |
| US43 | Visualizar resumen de operaciones | Como responsable de operaciones, deseo visualizar un resumen de las operaciones para conocer rápidamente el estado general de los transportes gestionados. | **Scenario 1: Información disponible** <br> **Given** que existen operaciones registradas, <br> **When** accedo al dashboard, <br> **Then** el sistema muestra un resumen del estado de las operaciones. | Reporting & Analytics | EP09 |
| US44 | Visualizar viajes activos en dashboard | Como responsable de operaciones, deseo visualizar los viajes activos desde el dashboard para acceder rápidamente a las operaciones que requieren seguimiento. | **Scenario 1: Viajes activos** <br> **Given** que existen viajes en ejecución, <br> **When** accedo al dashboard, <br> **Then** el sistema muestra las operaciones activas. | Reporting & Analytics | EP09 |
| US45 | Visualizar incidencias actuales | Como responsable de operaciones, deseo visualizar las incidencias asociadas a operaciones activas para identificar situaciones que requieren atención. | **Scenario 1: Incidencias existentes** <br> **Given** que existen incidencias en operaciones activas, <br> **When** accedo al resumen de operaciones, <br> **Then** el sistema muestra las incidencias correspondientes. | Reporting & Analytics | EP09 |
| US80 | Consultar indicadores operacionales | Como responsable de operaciones, deseo consultar indicadores definidos sobre viajes, incidencias y entregas para evaluar los resultados del servicio. | **Scenario 1:** **Given** datos procesados del período y filtros autorizados; **When** consulto el indicador; **Then** se muestran valor, definición, período y fecha de actualización.<br>**Scenario 2:** Given un período sin datos; When consulto; Then se indica ausencia de datos sin inventar valores. | Reporting & Analytics | EP09 |
| **EP10** | **Identidad y acceso** | Epic del producto. | Se acepta a través de las historias relacionadas. | — | EP10 |
| US46 | Iniciar sesión | Como usuario registrado, deseo iniciar sesión para acceder a las funciones de TrackTruck correspondientes a mi cuenta. | **Scenario 1:** **Given** credenciales válidas y cuenta activa; **When** solicito acceso; **Then** Identity & Access entrega credenciales de sesión con expiración y organización autorizada.<br>**Scenario 2:** Given credenciales inválidas o cuenta inactiva; When solicito acceso; Then se rechaza sin revelar cuál dato fue incorrecto. | Identity & Access | EP10 |
| US47 | Cerrar sesión | Como usuario autenticado, deseo cerrar mi sesión para finalizar de forma segura mi acceso a TrackTruck. | **Scenario 1:** **Given** una sesión activa; **When** cierro sesión; **Then** se revoca la sesión de renovación y se eliminan las credenciales locales.<br>**Scenario 2:** Given un token de acceso emitido previamente; When se utiliza; Then su validez se controla hasta expiración o revocación adicional según la política documentada. | Identity & Access | EP10 |
| US48 | Recuperar contraseña | Como usuario registrado, deseo recuperar mi contraseña para volver a acceder a TrackTruck si olvido mis credenciales. | **Scenario 1:** **Given** una solicitud de recuperación; **When** se procesa el correo proporcionado; **Then** la respuesta evita revelar la existencia de la cuenta y, si procede, se envía un token de un solo uso con expiración.<br>**Scenario 2:** Given un token vencido o ya utilizado; When intento cambiar la contraseña; Then se rechaza. | Identity & Access | EP10 |
| US49 | Consultar perfil | Como usuario autenticado, deseo consultar los datos básicos de mi cuenta para revisar mi información de acceso y contacto. | **Scenario 1: Perfil disponible** <br> **Given** que tengo una sesión activa, <br> **When** accedo a mi perfil, <br> **Then** el sistema muestra la información correspondiente a mi cuenta. | Identity & Access | EP10 |
| US50 | Actualizar perfil | Como usuario autenticado, deseo actualizar los datos básicos permitidos de mi cuenta para mantener vigente mi información de contacto. | **Scenario 1:** **Given** datos válidos de mi propia cuenta; **When** guardo los cambios permitidos; **Then** Identity & Access actualiza esos campos.<br>**Scenario 2:** Given un intento de cambiar mis roles, organización o datos laborales desde el perfil; When guardo; Then se rechaza la modificación no autorizada. | Identity & Access | EP10 |
| US51 | Gestionar roles y permisos | Como administrador, deseo administrar roles y permisos de la organización para controlar las operaciones autorizadas. | **Scenario 1:** **Given** un administrador autorizado; **When** asigno o retiro un permiso; **Then** el backend aplica la política a las operaciones protegidas.<br>**Scenario 2:** Given un usuario sin permiso; When intenta modificar roles; Then se rechaza con 403. | Identity & Access | EP10 |
| US52 | Habilitar cuenta de usuario | Como administrador, deseo habilitar una cuenta y su pertenencia a la organización para dar acceso al personal autorizado. | **Scenario 1:** **Given** un administrador autorizado y datos de cuenta válidos; **When** habilito la cuenta; **Then** se registra una identidad vinculada a la organización y a roles permitidos.<br>**Scenario 2:** Given una invitación o correo duplicado según la política; When registro; Then se evita una cuenta duplicada. | Identity & Access | EP10 |
| **EP11** | **Gestión de envíos** | Epic del producto. | Se acepta a través de las historias relacionadas. | — | EP11 |
| US54 | Crear solicitud de envío | Como responsable de operaciones, deseo registrar un envío con cliente, carga, origen y destino para iniciar el servicio de transporte. | **Scenario 1:** **Given** cliente accesible y carga con cantidades y unidades válidas; **When** creo el envío; **Then** se registra con estado CREATED e identificador único.<br>**Scenario 2:** Given cantidades no positivas o referencias no válidas; When creo; Then se rechaza. | Shipment Management | EP11 |
| US55 | Consultar estado del envío | Como cliente autorizado, deseo consultar el estado de mis envíos para conocer su avance hasta la entrega. | **Scenario 1:** **Given** un envío vinculado al cliente y organización autorizados; **When** consulto su estado; **Then** se muestra su estado consolidado y fecha de actualización.<br>**Scenario 2:** Given un envío ajeno; When intento consultarlo; Then se restringe el acceso sin revelar información. | Shipment Management | EP11 |
| **EP12** | **Operaciones de almacén** | Epic del producto. | Se acepta a través de las historias relacionadas. | — | EP12 |
| US56 | Registrar recepción de carga | Como personal de almacén, deseo registrar la recepción y ubicación de mercancía asociada a un envío para mantener control de la carga recibida. | **Scenario 1:** **Given** un envío válido y unidades verificadas; **When** registro la recepción; **Then** Warehouse Operations conserva cantidades, ubicación y recepción identificada.<br>**Scenario 2:** Given la misma solicitud repetida; When se procesa; Then se conserva una sola recepción. | Warehouse Operations | EP12 |
| US57 | Preparar carga para despacho | Como personal de almacén, deseo preparar y liberar la carga para despacho para informar que el envío puede planificarse. | **Scenario 1:** **Given** carga recibida y cantidades suficientes; **When** confirmo la preparación; **Then** se publica CargoPrepared; Shipment Management actualiza su estado y publica ShipmentReadyForDispatch.<br>**Scenario 2:** Given diferencias de cantidad o carga no recibida; When libero; Then se rechaza y se registra el motivo. | Warehouse Operations | EP12 |
| **EP13** | **Mantenimiento** | Epic del producto. | Se acepta a través de las historias relacionadas. | — | EP13 |
| US58 | Programar y cerrar mantenimiento | Como responsable de mantenimiento, deseo registrar mantenimientos preventivos y correctivos para conocer la condición técnica y restricciones del vehículo. | **Scenario 1:** **Given** un vehículo accesible; **When** registro el mantenimiento y su condición; **Then** Maintenance Management conserva el trabajo y comunica restricciones vigentes.<br>**Scenario 2:** Given una restricción crítica abierta; When se solicita aptitud; Then el vehículo no se considera apto. | Maintenance Management | EP13 |
| US59 | Registrar kilometraje | Como responsable de mantenimiento, deseo registrar lecturas de kilometraje y su fecha para evaluar intervalos de mantenimiento. | **Scenario 1:** **Given** una lectura con vehículo, fecha y procedencia; **When** registro kilometraje; **Then** se conserva la lectura válida y se revisa el umbral de mantenimiento.<br>**Scenario 2:** Given una lectura inconsistente o un reinicio de odómetro sin justificar; When guardo; Then se rechaza o requiere corrección auditada. | Maintenance Management | EP13 |
| **EP14** | **Gestión de personal** | Epic del producto. | Se acepta a través de las historias relacionadas. | — | EP14 |
| US60 | Registrar empleado | Como responsable de personal, deseo registrar empleados y su relación operativa para organizar el personal de la empresa. | **Scenario 1:** **Given** datos válidos y permiso de gestión; **When** registro al empleado; **Then** se conserva su ficha laboral; la cuenta de acceso y ficha de conductor se relacionan por referencia.<br>**Scenario 2:** Given un registro duplicado; When guardo; Then se evita duplicación. | Workforce Management | EP14 |
| US61 | Gestionar disponibilidad laboral | Como responsable de personal, deseo registrar disponibilidad y asignaciones laborales para planificar recursos sin conflictos de horario. | **Scenario 1:** **Given** empleado e intervalo válidos; **When** registro disponibilidad o ausencia; **Then** se conserva el intervalo y su motivo para consulta de planificación.<br>**Scenario 2:** Given intervalos incompatibles; When guardo; Then se identifica y resuelve el conflicto antes de confirmar. | Workforce Management | EP14 |
| **EP15** | **Jornadas y asistencia** | Epic del producto. | Se acepta a través de las historias relacionadas. | — | EP15 |
| US62 | Registrar jornada trabajada | Como empleado autorizado, deseo registrar el inicio y cierre de mi jornada para mantener las horas de trabajo disponibles para validación. | **Scenario 1:** **Given** empleado autorizado e intervalo válido; **When** registro o cierro la jornada; **Then** se conservan horas y fecha sin intervalos superpuestos.<br>**Scenario 2:** Given cierre anterior al inicio o doble jornada incompatible; When guardo; Then se rechaza. | Time & Attendance | EP15 |
| US63 | Registrar descansos | Como empleado autorizado, deseo registrar descansos dentro de la jornada para permitir la evaluación de mis restricciones operativas. | **Scenario 1:** **Given** una jornada y un intervalo de descanso válidos; **When** registro el descanso; **Then** queda separado del tiempo trabajado y disponible para Compliance.<br>**Scenario 2:** Given intervalos superpuestos o fuera de la jornada; When guardo; Then se rechaza. | Time & Attendance | EP15 |
| US64 | Registrar horas adicionales | Como responsable de personal, deseo registrar horas adicionales separadas de las ordinarias para consultarlas y preparar su liquidación al cierre de mes. | **Scenario 1:** **Given** horas adicionales justificadas y aprobadas conforme a la política; **When** registro su clasificación; **Then** las horas ordinarias y adicionales se muestran por separado y ambas se consideran en el total para elegibilidad.<br>**Scenario 2:** Given doble contabilización del mismo intervalo; When proceso; Then se rechaza. La liquidación se exporta al proceso de planilla definido por la empresa. | Time & Attendance | EP15 |
| **EP16** | **Seguridad y elegibilidad del conductor** | Epic del producto. | Se acepta a través de las historias relacionadas. | — | EP16 |
| US65 | Evaluar elegibilidad del conductor | Como coordinador, deseo evaluar disponibilidad, jornada, descansos y restricciones del conductor para considerar únicamente recursos válidos para un despacho. | **Scenario 1:** **Given** datos vigentes del conductor y del intervalo propuesto; **When** solicito elegibilidad; **Then** se entrega decisión, motivos, versión de reglas y fecha de evaluación.<br>**Scenario 2:** Given ausencia de datos obligatorios o incumplimiento; When se evalúa; Then se informa no elegible o no evaluable sin autorizar el despacho. | Driver Safety & Compliance | EP16 |
| **EP17** | **Planificación de despachos** | Epic del producto. | Se acepta a través de las historias relacionadas. | — | EP17 |
| US09 | Registrar alternativa de ruta | Como responsable de operaciones, deseo registrar origen, destino y una alternativa de ruta dentro de la planificación para organizar el transporte. | **Scenario 1:** **Given** ubicaciones válidas; **When** solicito una alternativa de ruta; **Then** Dispatch Planning conserva su distancia, duración, fuente y fecha de cálculo.<br>**Scenario 2:** Given que el proveedor no responde; When solicito la ruta; Then se informa la indisponibilidad y un borrador manual queda identificado como tal. | Dispatch Planning | EP17 |
| US11 | Seleccionar vehículo para el despacho | Como responsable de operaciones, deseo seleccionar un vehículo para el plan de despacho para utilizar una unidad apta y sin reservas superpuestas. | **Scenario 1:** **Given** un plan en preparación y un vehículo activo, apto y de capacidad suficiente; **When** selecciono la unidad; **Then** Dispatch Planning incluye y reserva el vehículo según el proceso de aprobación.<br>**Scenario 2:** Given una restricción crítica o reserva superpuesta; When confirmo; Then el backend rechaza la asignación. | Dispatch Planning | EP17 |
| US12 | Seleccionar conductor para el despacho | Como responsable de operaciones, deseo seleccionar un conductor elegible para el plan de despacho para asignar el recorrido respetando su jornada y disponibilidad. | **Scenario 1:** **Given** un conductor elegible, disponible para el intervalo y sin reserva superpuesta; **When** selecciono al conductor; **Then** Dispatch Planning incorpora la propuesta y valida su elegibilidad al aprobar.<br>**Scenario 2:** Given jornada excedida, descanso incumplido o datos obligatorios ausentes; When apruebo; Then se rechaza la asignación. | Dispatch Planning | EP17 |
| US25 | Consultar rutas registradas | Como responsable de operaciones, deseo consultar las rutas registradas para seleccionar o revisar los recorridos utilizados por la empresa. | **Scenario 1: Rutas disponibles** <br> **Given** que existen rutas registradas, <br> **When** accedo a la sección de rutas, <br> **Then** el sistema muestra las rutas disponibles. | Dispatch Planning | EP17 |
| US66 | Solicitar recomendación asistida por IA | Como coordinador, deseo obtener alternativas de conductor, vehículo y ruta con una recomendación asistida por IA para reducir el esfuerzo de planificación. | **Scenario 1:** **Given** envío listo, datos suficientes y recursos previamente elegibles; **When** solicito recomendación; **Then** se muestran alternativas, estimación y criterios; el backend registra el resultado y la versión del modelo.<br>**Scenario 2:** Given una alternativa inválida; When el motor recomienda; Then se descarta antes de presentarla como aprobable. | Dispatch Planning | EP17 |
| US67 | Aprobar plan de despacho | Como coordinador autorizado, deseo aprobar una alternativa de despacho para confirmar los recursos y permitir el registro del viaje. | **Scenario 1:** **Given** plan vigente y recursos nuevamente validados; **When** apruebo la alternativa; **Then** se confirman las reservas, se registra el responsable y se publica DispatchPlanApproved.<br>**Scenario 2:** Given cambios de elegibilidad o conflicto de reservas; When apruebo; Then se rechaza y solicita actualizar el plan. | Dispatch Planning | EP17 |
| US68 | Continuar con planificación básica | Como coordinador, deseo usar una estrategia básica cuando la IA no está disponible para mantener la planificación con las mismas reglas obligatorias. | **Scenario 1:** **Given** la IA falla y hay datos obligatorios suficientes; **When** solicito alternativas; **Then** se muestra una propuesta basada en reglas e identificada como modo básico.<br>**Scenario 2:** Given datos críticos ausentes; When se solicita fallback; Then no se confirma una asignación. | Dispatch Planning | EP17 |
| US69 | Evitar reservas superpuestas | Como coordinador, deseo reservar conductor y vehículo por intervalo para evitar asignarlos a viajes simultáneos incompatibles. | **Scenario 1:** **Given** dos solicitudes concurrentes para un recurso en intervalos superpuestos; **When** se aprueban los planes; **Then** una reserva se confirma y la otra devuelve conflicto sin duplicar asignaciones.<br>**Scenario 2:** Given un reintento con la misma clave; When se procesa; Then se recupera el resultado existente. | Dispatch Planning | EP17 |
| US70 | Replanificar ante una excepción | Como coordinador, deseo solicitar una nueva planificación cuando exista una interrupción justificada para continuar la operación conservando el historial. | **Scenario 1:** **Given** una incidencia o interrupción documentada; **When** apruebo la sustitución; **Then** se valida el nuevo recurso y se registra la revisión del plan y el cambio operativo.<br>**Scenario 2:** Given una propuesta que incumple jornada o mantenimiento; When apruebo; Then se rechaza. | Dispatch Planning | EP17 |
| **EP18** | **Gestión de entregas** | Epic del producto. | Se acepta a través de las historias relacionadas. | — | EP18 |
| US74 | Confirmar entrega | Como responsable de entrega, deseo registrar recepción, cantidades y evidencia de entrega para confirmar el resultado del envío. | **Scenario 1:** **Given** envío en transporte y datos válidos de recepción; **When** confirmo la entrega; **Then** Delivery Management conserva evidencia y publica DeliveryConfirmed para que Shipment Management actualice su estado.<br>**Scenario 2:** Given una solicitud repetida; When se procesa; Then no se duplica la entrega. | Delivery Management | EP18 |
| US75 | Registrar entrega parcial o fallida | Como responsable de entrega, deseo registrar cantidades entregadas y motivo de una excepción para mantener el estado real de la mercancía. | **Scenario 1:** **Given** entrega con diferencia o rechazo; **When** registro el resultado y su motivo; **Then** se conserva la excepción y se comunica el resultado a Shipment Management.<br>**Scenario 2:** Given cantidades superiores a la carga pendiente; When guardo; Then se rechaza. | Delivery Management | EP18 |
| **EP19** | **Facturación y pagos** | Epic del producto. | Se acepta a través de las historias relacionadas. | — | EP19 |
| US76 | Cotizar servicio logístico | Como responsable de facturación, deseo registrar precio y condiciones del servicio para conocer el importe antes del cobro. | **Scenario 1:** **Given** un servicio, moneda y condiciones válidas; **When** registro la cotización; **Then** se conserva el importe y su relación con el cliente y envío.<br>**Scenario 2:** Given un importe negativo o moneda ausente; When guardo; Then se rechaza. | Billing & Payments | EP19 |
| US77 | Emitir comprobante del servicio | Como responsable de facturación, deseo solicitar boleta o factura con los datos de la operación para documentar el cobro del servicio. | **Scenario 1:** **Given** datos de facturación completos y condición contractual cumplida; **When** solicito el comprobante; **Then** se registra solicitud, estado y referencia devuelta por el proveedor configurado.<br>**Scenario 2:** Given timeout o respuesta incierta; When se reintenta; Then se consulta y usa la misma clave para evitar duplicación; un sandbox se identifica como evidencia de prueba. | Billing & Payments | EP19 |
| US78 | Registrar pago del servicio | Como responsable de facturación, deseo registrar o confirmar un pago para mantener el estado financiero de la operación. | **Scenario 1:** **Given** un cargo válido y confirmación autorizada; **When** registro el pago o verifico el callback del proveedor; **Then** se actualiza el estado una sola vez y se conserva su referencia.<br>**Scenario 2:** Given callback duplicado o firma inválida; When llega; Then se deduplica o rechaza según el caso. | Billing & Payments | EP19 |

<div style="page-break-after: always;"></div>

### Requisitos de calidad y técnicos

| ID | Requisito | Escenario o restricción relacionada | Criterio de comprobación |
|---|---|---|---|
| NFR01 | Mantener seguimiento básico ante falla del proveedor de mapas. | QAS01. | Prueba de interrupción y conservación de reportes recibidos. |
| NFR02 | Procesar la carga de ubicaciones definida para el piloto. | QAS02. | Informe de carga con volumen, duración y percentil 95. |
| NFR03 | Aplicar autorización por rol, organización y recurso. | QAS03. | Casos 401/403 y acceso cruzado con datos de prueba controlados. |
| NFR04 | Mantener contratos de API y eventos documentados y versionados. | QAS04. | Pruebas de contrato y comparación de campos y errores. |
| NFR05 | Respetar reglas obligatorias en modo IA y básico, mostrando su procedencia. | QAS05, QAS06. | Casos de recursos inválidos, fallo de IA, explicación y auditoría del plan. |
| NFR06 | Evitar efectos duplicados y reservas incompatibles. | QAS07. | Pruebas de reintentos, eventos repetidos y aprobación concurrente. |
| NFR07 | Conservar reportes móviles autorizados pendientes de sincronización. | QAS08. | Prueba en dispositivo de pérdida y recuperación de conexión. |
| NFR08 | Permitir correlacionar solicitudes, eventos y resultados operacionales. | QAS09. | Reconstrucción de una operación por correlationId sin exponer credenciales. |
| NFR09 | Implementar y probar backend C# y app móvil con evidencia por incremento. | CON01–CON04. | Compilación, suites ejecutadas, flujo integrado y artefactos identificables. |

<div style="page-break-after: always;"></div>

## 3.3. Impact Map

El Impact Map relaciona el objetivo de negocio con cambios esperados en las tareas de los usuarios y los incrementos que los habilitan. La figura del documento base se actualizará con esta relación.

**Objetivo de negocio:** mejorar la coordinación, visibilidad y trazabilidad del transporte de carga, reduciendo el tiempo de consulta y planificación y evitando asignaciones que incumplan las reglas operativas. Las metas de H01–H07 se evaluarán durante el piloto.

| Actor | Impacto esperado | Entregable | Historias relacionadas |
|---|---|---|---|
| Administrador | Mantener acceso acorde con responsabilidades y organización. | Gestión de cuentas, roles y autorización en API y app. | US46–US52. |
| Carlos Mendoza — supervisor de flota | Revisar recursos, seguimiento e incidencias con información relacionada. | Flota, mantenimiento, mapa con fecha de actualización y detalle del viaje. | US03–US08, US14–US19, US23–US24, US58–US59. |
| Andrea Salazar — coordinadora | Planificar con recursos válidos y comprender la recomendación. | Envíos listos, consulta de elegibilidad, alternativas de despacho y aprobación. | US09–US12, US54–US57, US65–US70. |
| Conductor — rol adicional por validar | Consultar asignaciones, registrar incidencias y mantener reportes pendientes. | Viajes, registro móvil de incidencias y sincronización autorizada. | US18, US27–US28, US62–US64, US72–US73. |
| Personal de almacén — rol adicional por validar | Relacionar preparación de carga con envío y despacho. | Recepción, preparación y liberación de carga. | US56–US57. |
| Cliente autorizado — rol adicional por validar | Consultar sus envíos y reconocer la evidencia de entrega. | Consulta de envío y resultado de entrega. | US53–US55, US74–US75. |
| Responsable de facturación — rol adicional por validar | Relacionar servicio, importe, documento y pago. | Cotización, comprobante y registro de pago. | US76–US78. |
| Responsable de operaciones | Reconstruir el flujo y revisar resultados. | Historial consolidado e indicadores con definiciones y fecha de actualización. | US21–US22, US39–US45, US79–US80. |

<div style="page-break-after: always;"></div>

![Impact Map](assets/images/chapter3/impact-map.png)

<div style="page-break-after: always;"></div>

## 3.4. Product Backlog

El Product Backlog reúne las **80 historias** especificadas en 3.2 y organiza su desarrollo en cinco Sprints. Se conservan las estimaciones de las historias; los Story Points expresan complejidad relativa y no equivalen directamente a horas.

Las historias de los **Sprints 1 y 2** se encuentran **finalizadas**. Las restantes se distribuyen entre el **Sprint 3**, para entregas e historial de viajes; el **Sprint 4**, para facturación, pagos e historial consolidado; y el **Sprint 5**, para dashboard e indicadores operacionales.

| **Orden** | **Story ID** | **Título**                                   | **Contexto responsable**                    | **Prioridad** | **Story Points** | **Sprint** | **Estado**                  |
| --------- | ------------ | -------------------------------------------- | ------------------------------------------- | ------------- | ---------------- | ---------- | --------------------------- |
| 1         | US46         | Iniciar sesión                               | Identity & Access                           | Alta          | 3                | Sprint 1   | Finalizado                  |
| 2         | US52         | Habilitar cuenta de usuario                  | Identity & Access                           | Alta          | 5                | Sprint 1   | Finalizado                  |
| 3         | US51         | Gestionar roles y permisos                   | Identity & Access                           | Alta          | 5                | Sprint 1   | Finalizado                  |
| 4         | US01         | Registrar empresa                            | Customer Management                         | Alta          | 5                | Sprint 1   | Finalizado                  |
| 5         | US02         | Visualizar información de la empresa         | Customer Management                         | Alta          | 2                | Sprint 1   | Finalizado                  |
| 6         | US03         | Registrar vehículo                           | Fleet Management                            | Alta          | 3                | Sprint 1   | Finalizado                  |
| 7         | US04         | Consultar vehículos                          | Fleet Management                            | Alta          | 2                | Sprint 1   | Finalizado                  |
| 8         | US06         | Registrar conductor                          | Fleet Management                            | Alta          | 3                | Sprint 1   | Finalizado                  |
| 9         | US07         | Consultar conductores                        | Fleet Management                            | Alta          | 2                | Sprint 1   | Finalizado                  |
| 10        | US09         | Registrar alternativa de ruta                | Dispatch Planning                           | Alta          | 3                | Sprint 1   | Finalizado                  |
| 11        | US65         | Evaluar elegibilidad del conductor           | Driver Safety & Compliance                  | Alta          | 8                | Sprint 1   | Finalizado                  |
| 12        | US11         | Seleccionar vehículo para el despacho        | Dispatch Planning                           | Alta          | 3                | Sprint 1   | Finalizado                  |
| 13        | US12         | Seleccionar conductor para el despacho       | Dispatch Planning                           | Alta          | 3                | Sprint 1   | Finalizado                  |
| 14        | US69         | Evitar reservas superpuestas                 | Dispatch Planning                           | Alta          | 8                | Sprint 1   | Finalizado                  |
| 15        | US67         | Aprobar plan de despacho                     | Dispatch Planning                           | Alta          | 5                | Sprint 1   | Finalizado                  |
| 16        | US10         | Registrar viaje programado                   | Trip Execution                              | Alta          | 5                | Sprint 1   | Finalizado                  |
| 17        | US26         | Consultar detalle de viaje activo            | Trip Execution                              | Alta          | 5                | Sprint 1   | Finalizado                  |
| 18        | US27         | Iniciar viaje                                | Trip Execution                              | Alta          | 3                | Sprint 1   | Finalizado                  |
| 19        | US14         | Visualizar ubicación del vehículo            | Tracking & Geolocation                      | Alta          | 8                | Sprint 1   | Finalizado                  |
| 20        | US13         | Consultar viajes activos                     | Trip Execution                              | Alta          | 5                | Sprint 1   | Finalizado                  |
| 21        | US18         | Registrar incidencia                         | Incident Management                         | Alta          | 5                | Sprint 1   | Finalizado                  |
| 22        | US19         | Consultar incidencias de un viaje            | Incident Management                         | Alta          | 3                | Sprint 1   | Finalizado                  |
| 23        | US20         | Abrir marcador para contactar al conductor   | Trip Execution; Fleet Management; app móvil | Alta          | 5                | Sprint 1   | Finalizado                  |
| 24        | US29         | Visualizar estado de un viaje                | Trip Execution                              | Alta          | 2                | Sprint 1   | Finalizado                  |
| 25        | US28         | Finalizar viaje                              | Trip Execution                              | Alta          | 3                | Sprint 1   | Finalizado                  |
| 26        | US47         | Cerrar sesión                                | Identity & Access                           | Alta          | 1                | Sprint 1   | Finalizado                  |
| 27        | US49         | Consultar perfil                             | Identity & Access                           | Alta          | 2                | Sprint 1   | Finalizado                  |
| 28        | US05         | Actualizar información de vehículo           | Fleet Management                            | Media         | 2                | Sprint 2   | Finalizado                  |
| 29        | US08         | Actualizar información de conductor          | Fleet Management                            | Media         | 2                | Sprint 2   | Finalizado                  |
| 30        | US15         | Visualizar recorrido del viaje               | Tracking & Geolocation                      | Media         | 8                | Sprint 2   | Finalizado                  |
| 31        | US16         | Identificar paradas durante el recorrido     | Tracking & Geolocation                      | Media         | 5                | Sprint 2   | Finalizado                  |
| 32        | US17         | Identificar retrasos en el viaje             | Trip Execution                              | Media         | 5                | Sprint 2   | Finalizado                  |
| 33        | US23         | Consultar detalle de vehículo                | Fleet Management                            | Media         | 3                | Sprint 2   | Finalizado                  |
| 34        | US24         | Consultar detalle de conductor               | Fleet Management                            | Media         | 3                | Sprint 2   | Finalizado                  |
| 35        | US25         | Consultar rutas registradas                  | Dispatch Planning                           | Media         | 2                | Sprint 2   | Finalizado                  |
| 36        | US30         | Visualizar vehículos en mapa                 | Tracking & Geolocation                      | Media         | 8                | Sprint 2   | Finalizado                  |
| 37        | US31         | Seleccionar vehículo desde el mapa           | Tracking & Geolocation                      | Media         | 3                | Sprint 2   | Finalizado                  |
| 38        | US32         | Consultar última ubicación conocida          | Tracking & Geolocation                      | Media         | 3                | Sprint 2   | Finalizado                  |
| 39        | US33         | Visualizar progreso del recorrido            | Tracking & Geolocation                      | Media         | 5                | Sprint 2   | Finalizado                  |
| 40        | US34         | Consultar información de una parada          | Tracking & Geolocation                      | Media         | 3                | Sprint 2   | Finalizado                  |
| 41        | US35         | Visualizar incidencias en el recorrido       | Incident Management                         | Media         | 5                | Sprint 2   | Finalizado                  |
| 42        | US36         | Consultar detalle de incidencia              | Incident Management                         | Media         | 2                | Sprint 2   | Finalizado                  |
| 43        | US38         | Consultar contacto desde el viaje            | Trip Execution; Fleet Management; app móvil | Media         | 3                | Sprint 2   | Finalizado                  |
| 44        | US48         | Recuperar contraseña                         | Identity & Access                           | Media         | 3                | Sprint 2   | Finalizado                  |
| 45        | US50         | Actualizar perfil                            | Identity & Access                           | Media         | 2                | Sprint 2   | Finalizado                  |
| 46        | US53         | Registrar cliente del servicio               | Customer Management                         | Media         | 3                | Sprint 2   | Finalizado                  |
| 47        | US54         | Crear solicitud de envío                     | Shipment Management                         | Media         | 5                | Sprint 2   | Finalizado                  |
| 48        | US55         | Consultar estado del envío                   | Shipment Management                         | Media         | 3                | Sprint 2   | Finalizado                  |
| 49        | US56         | Registrar recepción de carga                 | Warehouse Operations                        | Alta          | 5                | Sprint 2   | Finalizado                  |
| 50        | US57         | Preparar carga para despacho                 | Warehouse Operations                        | Alta          | 5                | Sprint 2   | Finalizado                  |
| 51        | US58         | Programar y cerrar mantenimiento             | Maintenance Management                      | Alta          | 5                | Sprint 2   | Finalizado                  |
| 52        | US59         | Registrar kilometraje                        | Maintenance Management                      | Media         | 3                | Sprint 2   | Finalizado                  |
| 53        | US60         | Registrar empleado                           | Workforce Management                        | Media         | 3                | Sprint 2   | Finalizado                  |
| 54        | US61         | Gestionar disponibilidad laboral             | Workforce Management                        | Media         | 5                | Sprint 2   | Finalizado                  |
| 55        | US62         | Registrar jornada trabajada                  | Time & Attendance                           | Alta          | 5                | Sprint 2   | Finalizado                  |
| 56        | US63         | Registrar descansos                          | Time & Attendance                           | Alta          | 3                | Sprint 2   | Finalizado                  |
| 57        | US64         | Registrar horas adicionales                  | Time & Attendance                           | Alta          | 5                | Sprint 2   | Finalizado                  |
| 58        | US66         | Solicitar recomendación asistida por IA      | Dispatch Planning                           | Alta          | 8                | Sprint 2   | Finalizado                  |
| 59        | US68         | Continuar con planificación básica           | Dispatch Planning                           | Alta          | 5                | Sprint 2   | Finalizado                  |
| 60        | US70         | Replanificar ante una excepción              | Dispatch Planning                           | Media         | 8                | Sprint 2   | Finalizado                  |
| 61        | US71         | Cancelar viaje programado                    | Trip Execution                              | Media         | 3                | Sprint 2   | Finalizado                  |
| 62        | US72         | Sincronizar reportes de ubicación pendientes | Tracking & Geolocation                      | Alta          | 8                | Sprint 2   | Finalizado                  |
| 63        | US73         | Actualizar motivo de parada                  | Tracking & Geolocation                      | Media         | 3                | Sprint 2   | Finalizado                  |
| 64        | US21         | Consultar historial de viajes                | Operational History                         | Media         | 5                | Sprint 3   | Se realizará en el Sprint 3 |
| 65        | US22         | Consultar detalle de viaje finalizado        | Operational History                         | Media         | 5                | Sprint 3   | Se realizará en el Sprint 3 |
| 66        | US37         | Consultar incidencias anteriores             | Incident Management                         | Media         | 3                | Sprint 3   | Se realizará en el Sprint 3 |
| 67        | US39         | Filtrar historial de viajes                  | Operational History                         | Media         | 3                | Sprint 3   | Se realizará en el Sprint 3 |
| 68        | US40         | Consultar historial de un vehículo           | Operational History                         | Media         | 3                | Sprint 3   | Se realizará en el Sprint 3 |
| 69        | US41         | Consultar historial de un conductor          | Operational History                         | Media         | 3                | Sprint 3   | Se realizará en el Sprint 3 |
| 70        | US42         | Consultar historial de una ruta              | Operational History                         | Media         | 3                | Sprint 3   | Se realizará en el Sprint 3 |
| 71        | US43         | Visualizar resumen de operaciones            | Reporting & Analytics                       | Media         | 5                | Sprint 5   | Se realizará en el Sprint 5 |
| 72        | US44         | Visualizar viajes activos en dashboard       | Reporting & Analytics                       | Media         | 3                | Sprint 5   | Se realizará en el Sprint 5 |
| 73        | US45         | Visualizar incidencias actuales              | Reporting & Analytics                       | Media         | 3                | Sprint 5   | Se realizará en el Sprint 5 |
| 74        | US74         | Confirmar entrega                            | Delivery Management                         | Alta          | 5                | Sprint 3   | Se realizará en el Sprint 3 |
| 75        | US75         | Registrar entrega parcial o fallida          | Delivery Management                         | Media         | 5                | Sprint 3   | Se realizará en el Sprint 3 |
| 76        | US76         | Cotizar servicio logístico                   | Billing & Payments                          | Media         | 5                | Sprint 4   | Se realizará en el Sprint 4 |
| 77        | US77         | Emitir comprobante del servicio              | Billing & Payments                          | Media         | 8                | Sprint 4   | Se realizará en el Sprint 4 |
| 78        | US78         | Registrar pago del servicio                  | Billing & Payments                          | Media         | 8                | Sprint 4   | Se realizará en el Sprint 4 |
| 79        | US79         | Consultar historial consolidado              | Operational History                         | Alta          | 8                | Sprint 4   | Se realizará en el Sprint 4 |
| 80        | US80         | Consultar indicadores operacionales          | Reporting & Analytics                       | Media         | 5                | Sprint 5   | Se realizará en el Sprint 5 |

<div style="page-break-after: always;"></div>

### Plan de tres Sprints

| Sprint | Objetivo propuesto | Incremento esperado y evidencia |
|---|---|---|
| Sprint 1 | Construir el flujo operativo mínimo protegido: acceso, flota, selección y aprobación de recursos, viaje, seguimiento e incidencia. | Servicios C# ejecutables, primer flujo Android integrado y pruebas de las reglas y endpoints implementados. Las fuentes auxiliares simuladas se identificarán expresamente y no se contarán como contextos implementados. |
| Sprint 2 | Ampliar envíos, almacén, mantenimiento, personal y jornada; incorporar IA en Dispatch Planning y mayor cobertura móvil. | Datos y validaciones de recursos integradas con servicios reales del incremento; componente IA evaluado, fallback comprobado y pruebas de integración y sincronización. |
| Sprint 3 | Completar el cierre de operación, historial e indicadores comprometidos; integrar, probar y desplegar la versión final. | APK final, backend integrado, entrega y registros financieros del alcance acordado, pruebas de calidad, documentación y evidencia de despliegue. |

Las historias sugeridas no constituyen compromisos automáticos de capacidad. En el Sprint Planning se fijarán fechas, duración, capacidad disponible, historias seleccionadas y dependencias. Cualquier porcentaje de avance debe indicar el conjunto de historias evaluadas y la evidencia de aceptación correspondiente a la versión C# y a la app móvil.


<div style="page-break-after: always;"></div>

### Product Backlog en Trello

El tablero existente deberá actualizarse con la revisión de historias, sus estimaciones, dependencias y estado real. El enlace proporcionado en el documento base es una invitación; su acceso debe revisarse antes de usarlo como evidencia de consulta del informe.

![Product Backlog](assets/images/chapter3/product-backlog.png)

[Tablero registrado en el documento base](https://trello.com/invite/b/6a9f35b637f25ac414075cf7/ATTIf84a9d213de599cd378224b9c2fa3fe4F4197A6F/mi-tablero-de-trello)

<div style="page-break-after: always;"></div>

# Capítulo IV: Product Architecture Design

## 4.1. Design Concepts, ViewPoints & ER Diagrams

### 4.1.1. Principles Statements

Los principios orientan la arquitectura objetivo y su implementación incremental. Los atributos prioritarios son disponibilidad, interoperabilidad, rendimiento y seguridad; la mantenibilidad, integridad y trazabilidad apoyan su realización.

| Principio | Aplicación |
|---|---|
| Separar responsabilidades del negocio | Mantener los 17 bounded contexts con modelos y reglas propios y una terminología consistente. |
| Mantener un propietario para cada dato | Cada servicio modifica sus datos y publica resultados mediante contratos; las referencias externas no se convierten en relaciones físicas entre bases. |
| Validar las decisiones en el backend | La app orienta al usuario; C# aplica permisos, estados, restricciones y consistencia. |
| Mantener el dominio independiente | Entidades, agregados y Value Objects conservan reglas del negocio; HTTP, EF Core y proveedores se sitúan en capas externas. |
| Aplicar restricciones antes de recomendar | Jornada, descanso, disponibilidad y mantenimiento delimitan las opciones que la IA puede evaluar y que el usuario puede aprobar. |
| Diseñar con acceso limitado por rol y organización | Las API verifican identidad, permiso y pertenencia del recurso para cada operación protegida. |
| Tolerar fallas delimitadas | Timeouts, reintentos seguros, Circuit Breaker, almacenamiento de reportes pendientes y fallback mantienen las capacidades que puedan continuar. |
| Conservar trazabilidad | Identificar solicitudes, eventos, cambios de estado, aprobaciones y resultados del modelo con fechas y correlación. |
| Implementar y comprobar por incrementos | Relacionar requisitos con código, pruebas, ejecución móvil y artefactos de cada Sprint. |

<div style="page-break-after: always;"></div>

### 4.1.2. Approaches Statements Architectural Styles & Patterns

**Domain-Driven Design (DDD).**

Se adopta la delimitación de los 17 bounded contexts definidos en el apartado 4.3.1.3. Cada contexto mantiene su propio lenguaje, agregados, reglas de negocio y propiedad de datos. La arquitectura objetivo contempla servicios asociados a estas capacidades, cuya implementación debe reflejarse en el código, la configuración y las vistas C4 del incremento.

**Backend en C# con ASP.NET Core.**

El backend se organiza mediante Clean Architecture, separando las responsabilidades en cuatro capas:

- **Domain:** contiene los agregados, las entidades, los Value Objects y las reglas de negocio.
- **Application:** define los casos de uso, commands, queries, handlers y puertos.
- **Infrastructure:** implementa la persistencia y los adaptadores de servicios externos.
- **API:** expone los endpoints y valida los contratos HTTP.

Las dependencias de negocio apuntan hacia Domain. La configuración y composición de las implementaciones se realizan durante el arranque de la API.

**Command Query Responsibility Segregation (CQRS).**

Se separan las operaciones que modifican información de aquellas que permiten consultarla. Los commands y sus handlers pertenecen a Application y ejecutan los cambios mediante el modelo de dominio. Las queries proporcionan consultas sujetas a los permisos correspondientes.

Esta separación puede utilizar una misma base de datos dentro del servicio. Las bases de lectura adicionales se incorporarán cuando exista una necesidad que lo justifique.

**Microservicios y eventos.**

REST se utiliza para las consultas y operaciones que requieren una respuesta inmediata. Los eventos de integración comunican hechos que ya fueron persistidos, permitiendo que otros servicios actualicen sus propios datos y proyecciones.

Los eventos de dominio representan hechos internos de un contexto, mientras que los eventos de integración permiten la comunicación entre servicios. Para una publicación confiable se contempla Outbox y, en los consumidores, mecanismos de deduplicación que eviten efectos repetidos ante una entrega de mensajes al menos una vez.

**Persistencia.**

Se propone PostgreSQL con Entity Framework Core para los servicios transaccionales. Cada servicio mantiene su almacenamiento privado y sus propias migraciones.

La integración entre servicios se realiza mediante identificadores, contratos y eventos. No se establecen claves foráneas ni se ejecutan joins entre bases de datos de servicios diferentes.

**Aplicación móvil Android.**

La aplicación utiliza Kotlin, Jetpack Compose y Material 3. Su organización sigue MVVM y un flujo de estado unidireccional, separando la presentación, los casos de uso y el acceso a datos.

Los ViewModels exponen los estados de carga, datos disponibles, contenido vacío y error. Los repositorios gestionan la comunicación con las API y el almacenamiento local. Para conservar los reportes de ubicación que esperan sincronización, se propone utilizar Room.

**Inteligencia artificial en Dispatch Planning.**

Se contempla un componente interno de recomendación asistida por IA, ubicado detrás de una interfaz de Application. ML.NET se propone como una opción compatible con C#.

Su incorporación requiere identificar los datos utilizados, entrenar el modelo y evaluar sus resultados. Las reglas obligatorias de elegibilidad y la aprobación del responsable determinan la decisión final sobre el plan de despacho.

**Patrones de apoyo.**

Se contemplan Repository, Adapter, Anti-Corruption Layer, Strategy, Publish–Subscribe, Outbox/Inbox, idempotencia y Circuit Breaker, según las necesidades de las interacciones documentadas.

Una biblioteca técnica denominada **BuildingBlocks** reunirá los componentes comunes y estables. Los modelos y las reglas de negocio permanecerán dentro de sus respectivos bounded contexts.


<div style="page-break-after: always;"></div>

### 4.1.3. Context Diagram

El contexto C4 nivel 1 representa TrackTruck como un solo sistema, sus personas usuarias y sus dependencias externas. El detalle de app, gateway, servicios, broker y datos se representa en el nivel de contenedores.

| Actor o sistema externo | Interacción con TrackTruck |
|---|---|
| Administrador | Habilita usuarios, pertenencia a organización y permisos. |
| Coordinador y supervisor de flota | Gestionan recursos, envíos, despachos, viajes e incidencias y consultan historial. |
| Conductor | Consulta asignaciones, opera su viaje y registra reportes e incidencias autorizados. |
| Personal de almacén, mantenimiento y gestión laboral | Registra operaciones de sus áreas conforme a permisos. |
| Cliente autorizado | Consulta sus envíos y resultados de entrega. |
| Responsable de entrega y facturación | Registra entrega, excepciones y operaciones financieras permitidas. |
| Proveedor de mapas y rutas | Proporciona mapa, alternativas de ruta, distancia y duración según su contrato. |
| Fuente externa de posicionamiento, cuando se integre | Envía telemetría identificada de vehículos. La captura móvil es otra fuente prevista. |
| Proveedor de pagos | Procesa pagos y comunica estados verificados mediante contrato. |
| Proveedor de facturación electrónica | Procesa solicitudes de comprobante y devuelve estado y referencias. |
| Servicio de correo, si se utiliza | Entrega mensajes de habilitación o recuperación de acceso. |

<div style="page-break-after: always;"></div>

![C4 Context Diagram](assets/images/chapter4/context-diagram.png)

<div style="page-break-after: always;"></div>

### 4.1.4. Approach Driven ViewPoints Diagrams

Las vistas se organizan según la pregunta que responde cada una y se mantendrán consistentes con los contratos y el código del incremento.

| Vista | Elementos que representa | Criterio de revisión |
|---|---|---|
| C4 Context | TrackTruck, personas y sistemas externos. | Límite del sistema y accesos por actor. |
| C4 Containers | App Android, gateway, servicios C#, broker y almacenamiento por servicio. | Distinguir arquitectura objetivo y componentes realmente ejecutables del Sprint. |
| C4 Components | Componentes de un servicio: endpoints, handlers, agregados, repositorios y adaptadores. | Coherencia con las capas y dependencias del código. |
| UML Activity | Recepción, preparación, planificación, viaje y entrega, con alternativas y rechazos. | Las decisiones utilizan las reglas del propietario correspondiente. |
| UML State | Estados y transiciones de un agregado, especialmente Trip y Shipment. | No confundir fin del recorrido con confirmación de entrega. |
| UML Class | Agregados y Value Objects de cada contexto. | Los agregados de otros contextos se representan como referencias. |
| UML Sequence | Aprobación de despacho, inicio de viaje, ingestión de ubicación y cierre de entrega. | Separar llamadas síncronas, eventos, validación y reintentos. |
| Deployment | APK, APIs, contenedores, broker, datos y acceso a proveedores. | Puertos, configuración y endpoints coinciden con el entorno probado. |

<div style="page-break-after: always;"></div>

**Estados de Trip Execution:**

```mermaid
stateDiagram-v2
    [*] --> SCHEDULED
    SCHEDULED --> IN_PROGRESS: StartTrip
    SCHEDULED --> CANCELLED: CancelTrip
    IN_PROGRESS --> COMPLETED: CompleteTrip
    COMPLETED --> [*]
    CANCELLED --> [*]
```

Una interrupción durante IN_PROGRESS se registra como hecho operacional y puede solicitar una revisión del plan. La sustitución autorizada conserva el historial de asignación. Las restricciones y efectos de cada comando se comprueban en el backend.

<div style="page-break-after: always;"></div>

**Figuras del documento base que deben actualizarse:**

![UML Activity](assets/images/chapter4/activity-diagram.png)

![UML State ](assets/images/chapter4/state-diagram.png)

![UML Class](assets/images/chapter4/class-diagram.png)

<div style="page-break-after: always;"></div>

### 4.1.5. Relational/Non Relational Database Diagram

Se propone persistencia relacional con PostgreSQL y EF Core para los servicios transaccionales. El modelo siguiente es un diseño inicial que se refinará mediante migraciones del servicio correspondiente. No se requiere una base no relacional para el incremento inicial; la necesidad de otra tecnología se justificará con carga y consultas observadas.

**Propiedad y referencias.** Cada servicio mantiene almacenamiento privado. Una clave foránea física se utiliza únicamente entre tablas del mismo servicio. Campos terminados en `_ref` representan identificadores de otro contexto: se validan mediante contratos y procesos de integración, sin claves foráneas ni acceso directo a su base. El mismo identificador de organización se propaga para aplicar aislamiento y autorización.

| Bounded context | Tablas propuestas | Campos principales y relaciones locales |
| --- | --- | --- |
| Identity & Access | users; roles; user_roles; refresh_sessions | users: id, organization_id_ref, email, password_hash, status. refresh_sessions: id, user_id FK local, token_hash, expires_at, revoked_at. |
| Customer Management | organizations; customers; customer_contacts | organization: id, name, contact. customer: id, organization_id FK local, name, document_reference, status. |
| Shipment Management | shipments; shipment_items | shipment: id, organization_id_ref, customer_id_ref, origin, destination, priority, status. item: id, shipment_id FK local, description, quantity, unit, weight_kg. |
| Warehouse Operations | warehouse_receipts; receipt_items; storage_locations; cargo_preparations | receipt: id, organization_id_ref, shipment_id_ref, received_at. item: id, receipt_id FK local, quantity, unit, location_id FK local. preparation: id, shipment_id_ref, status. |
| Fleet Management | drivers; vehicles | driver: id, organization_id_ref, employee_id_ref, user_id_ref opcional, full_name, license_number, phone, status. vehicle: id, organization_id_ref, plate, capacity_kg, status. |
| Maintenance Management | maintenance_orders; mileage_readings; vehicle_restrictions | order: id, vehicle_id_ref, type, status, scheduled_at, completed_at. reading: id, vehicle_id_ref, kilometers, recorded_at, source. restriction: id, vehicle_id_ref, reason, active. |
| Workforce Management | employees; labor_availability; labor_assignments | employee: id, organization_id_ref, user_id_ref opcional, name, status. availability: id, employee_id FK local, starts_at, ends_at, type. |
| Time & Attendance | work_sessions; work_intervals; break_intervals; overtime_entries | session: id, employee_id_ref, local_work_date, started_at, ended_at. interval: id, session_id FK local, starts_at, ends_at, classification. break: id, session_id FK local, starts_at, ends_at. overtime: intervalo local referenciado y estado de aprobación. |
| Driver Safety & Compliance | compliance_policies; driver_eligibility_evaluations | policy: id, organization_id_ref, version, parameters, effective_from. evaluation: id, driver_id_ref, requested_interval, eligible, reasons, evaluated_at, policy_version, inputs_version. |
| Dispatch Planning | dispatch_plans; plan_alternatives; resource_reservations; recommendation_evaluations | plan: id, shipment_id_ref, status, revision, approved_by_ref, approved_at. alternative: id, plan_id FK local, driver_id_ref, vehicle_id_ref, route_snapshot. reservation: recurso, intervalo y estado. evaluation: model_version, input_snapshot, predicted_value, explanation, mode. |
| Trip Execution | trips; trip_shipment_refs; trip_assignment_changes | trip: id, organization_id_ref, plan_id_ref, driver_id_ref, vehicle_id_ref, status, scheduled_at, started_at, completed_at, concurrency_version. shipment_ref: trip_id FK local y shipment_id_ref externo. |
| Tracking & Geolocation | trip_trackings; position_reports; tracking_stops | tracking: id, trip_id_ref, vehicle_id_ref, started_at, ended_at. report: id, tracking_id FK local, report_id, latitude, longitude, recorded_at, received_at, accuracy_m opcional. stop: id, tracking_id FK local, started_at, ended_at, reason. |
| Incident Management | incidents; incident_actions | incident: id, trip_id_ref, organization_id_ref, type, description, status, reported_at. action: id, incident_id FK local, action, recorded_at, actor_id_ref. |
| Delivery Management | deliveries; delivery_items; delivery_evidence | delivery: id, shipment_id_ref, trip_id_ref, status, delivered_at, receiver_reference. item: id, delivery_id FK local, quantity. evidence: id, delivery_id FK local, storage_reference, checksum. |
| Billing & Payments | quotes; charges; invoices; payment_transactions | quote: id, customer_id_ref, shipment_id_ref, amount, currency. invoice: id, charge_id FK local, type, provider_reference, status. payment: id, charge_id FK local, idempotency_key, provider_reference, status, amount. |
| Operational History | operational_events; operation_timelines | event: event_id, source, aggregate_id_ref, aggregate_version, occurred_at, received_at, correlation_id, organization_id_ref, payload. timeline: operación, última actualización y referencias. |
| Reporting & Analytics | operation_read_models; indicator_snapshots | read_model: organización, operación y campos proyectados. indicator: definición, período, value, calculated_at, source_checkpoint. |

<div style="page-break-after: always;"></div>

#### Relaciones y restricciones

- Identificadores UUID para entidades y referencias; cantidades y valores monetarios con precisión decimal y unidad o moneda explícita.
- Índices y unicidad según el propietario: placa y licencia por organización en Fleet; reportId por fuente/seguimiento en Tracking; eventId por consumidor; idempotencyKey en las operaciones definidas.
- Latitud entre −90 y 90, longitud entre −180 y 180 y tiempos de cierre mayores o iguales al inicio. Se conserva la precisión disponible del origen.
- Instantes en UTC mediante columnas compatibles; la jornada utiliza además fecha laboral y zona horaria de la organización para evaluar los límites por día.
- Las referencias entre Trip, Fleet, Shipment y Delivery no producen relaciones físicas entre sus bases. La aplicación valida referencias y conserva snapshots cuando necesita reconstruir decisiones históricas.
- Dispatch Planning aplica control transaccional de reservas en su propio almacenamiento para impedir intervalos incompatibles. Se revalida la información obligatoria al confirmar el plan y al iniciar el viaje.
- Cada servicio que publica eventos persiste el cambio y la salida Outbox en su misma transacción. Los consumidores registran Inbox o una clave deduplicadora propia antes de aplicar nuevamente un efecto.
- Concurrency tokens permiten detectar cambios simultáneos de agregados. Los conflictos se traducen a una respuesta controlada, sin sobrescribir silenciosamente cambios previos.
- El historial conserva los eventos relevantes para trazabilidad. Esto no exige reconstruir todos los agregados mediante Event Sourcing.

<div style="page-break-after: always;"></div>

#### Diagrama de base de datos

El diagrama se elaborará por contexto para que puedan identificarse claves locales y referencias externas. Las vistas de la arquitectura objetivo deberán coincidir con las migraciones de los servicios implementados. El diagrama anterior de tres áreas deberá actualizarse para retirar claves foráneas entre servicios y separar Incident Management de Tracking & Geolocation.

![Database Diagram ](assets/images/chapter4/database-diagram.png)

<div style="page-break-after: always;"></div>

### 4.1.6. Design Patterns

| Patrón | Aplicación y límite |
|---|---|
| Repository | Interfaces de persistencia de agregados; EF Core implementa el acceso sin trasladar entidades de base de otros contextos al dominio. |
| Adapter / Anti-Corruption Layer | Convierte contratos de mapas, pagos, facturación, IA y otros servicios a modelos propios. |
| Strategy | Intercambia recomendación asistida por IA y selección básica manteniendo el mismo filtro de elegibilidad. |
| Publish–Subscribe | Distribuye hechos de integración a los consumidores interesados. |
| Outbox / Inbox | Mantiene publicación recuperable y deduplicación en la integración asíncrona. |
| Idempotencia | Conserva el resultado de solicitudes repetidas y evita duplicar viajes, reservas, pagos o entregas. |
| Circuit Breaker y timeout | Limita fallas repetidas y espera máxima de proveedores; sus valores se registran en configuración. |
| Máquina de estados | Controla transiciones de Trip, Shipment, cargo y documentos según el agregado propietario. Su implementación se mantiene tan simple como permitan las reglas. |
| Modelos de lectura | Reporting y Operational History mantienen proyecciones autorizadas sin consultar bases ajenas. |

CQRS y Clean Architecture se utilizan para organizar responsabilidades y dependencias. Se reportarán como aplicados en código únicamente cuando existan las clases, configuraciones y pruebas que lo demuestren.

<div style="page-break-after: always;"></div>

### 4.1.7. Tactics

| Atributo | Táctica | Realización prevista | Evidencia necesaria |
|---|---|---|---|
| Disponibilidad | Detectar y aislar fallas | Health checks, timeouts y Circuit Breaker en adaptadores. | Falla controlada y recuperación registrada. |
| Disponibilidad | Mantener funciones degradadas | Tracking conserva reportes sin mapas; Dispatch usa fallback cuando hay datos obligatorios suficientes. | QAS01 y QAS05. |
| Rendimiento | Reducir trabajo de consultas | Paginación, índices por organización/viaje/fecha y proyecciones de lectura. | Medición de consulta y carga. |
| Rendimiento | Controlar recursos | Concurrencia y tamaño de lotes limitados en ingestión y consumidores. | QAS02 con parámetros de entorno. |
| Seguridad | Autenticar y autorizar | Validación de token, permisos, organización y pertenencia del recurso en cada servicio. | Casos 401/403 y acceso cruzado. |
| Seguridad | Reducir exposición | TLS, credenciales por entorno, hashing de secretos persistidos y registros sin tokens. | Revisión de configuración y pruebas pertinentes. |
| Interoperabilidad | Mantener contratos explícitos | OpenAPI para API; esquemas de eventos con versión, identificador, origen y correlación. | QAS04 y compatibilidad de consumidores. |
| Interoperabilidad | Aislar traducciones | ACL y Adapter para proveedores y modelos externos. | Pruebas de adaptador con respuestas válidas e inválidas. |
| Integridad y trazabilidad | Detectar duplicación y concurrencia | Outbox/Inbox, idempotencia, reservas y concurrency tokens. | QAS07 y reconstrucción por correlationId. |
| Explicabilidad y control de IA | Registrar entradas y procedencia | Versiones del modelo y reglas, criterios y responsable de aprobación. | QAS06 y evaluación del conjunto de prueba. |

<div style="page-break-after: always;"></div>


### 4.1.8. Product UI/UX Design Guidelines

Esta sección complementa el diseño arquitectónico con las guías de la landing page y de la aplicación móvil. Se adapta la organización de estilos, arquitectura de información, wireframes, wireflows, mock-ups y prototipado del documento de referencia [R14]. Las pantallas, permisos y flujos corresponden a TrackTruck y a sus 17 bounded contexts. La marca del producto es TrackTruck y la startup es LogiGo.

Los elementos siguientes constituyen la guía de diseño y los entregables previstos. Los wireframes, mock-ups, prototipos y capturas de implementación se incorporarán cuando estén disponibles; su descripción no acredita que ya hayan sido construidos o validados.

#### 4.1.8.1. General Style Guidelines

**Color.** Se adopta la paleta de la referencia para las interfaces de TrackTruck. Los colores se implementarán como tokens compartidos dentro de cada frontend, para mantener consistencia entre pantallas.

| Token | Color | Aplicación |
|---|---|---|
| Primary | `#F1F504` | Acciones principales, acentos e identificación de la sección activa. |
| PrimaryVariant | `#E0E200` | Variante para interacción y fondos de énfasis moderado. |
| TextPrimary | `#000000` | Texto, iconos principales y contraste sobre el amarillo. |
| Background | `#FFFFFF` | Fondo principal y superficies de lectura. |
| Neutral | `#D3D3D3` | Bordes, divisores y superficies secundarias; evitarlo para texto de lectura. |

Las confirmaciones, advertencias y errores combinarán texto, icono y color semántico. Cada combinación deberá comprobar su contraste. Un botón amarillo utilizará texto negro; el estado de un viaje o de un envío se expresará también con su nombre, de forma que pueda comprenderse sin distinguir colores.

**Typography.** Se conserva la distribución de familias de la referencia. Las fuentes se declararán en el tema de Compose y en los estilos de la landing; los tamaños móviles se expresarán en `sp` y los web en unidades relativas.

| Elemento | Familia y peso | Criterio de aplicación |
|---|---|---|
| Titulares | Roboto Regular / Light | Jerarquía clara; Light se reservará para titulares grandes con contraste suficiente. |
| Párrafos | Rubik Regular | Lectura de descripciones, instrucciones y detalles operativos. |
| Enlaces | Rubik Light Italic | Enlaces identificados también mediante subrayado o señal visual equivalente. |
| Campos de entrada | Open Sans Regular | Etiquetas visibles, valores y mensajes de ayuda. |
| Botones | Rubik Medium | Acciones con verbos claros y consistentes. |

<div style="page-break-after: always;"></div>

**Branding.** Se utilizarán el nombre y los recursos gráficos propios de TrackTruck/LogiGo. Las secciones de equipo mostrarán a los cinco integrantes registrados en 1.1.2. El logo, sus variantes y los archivos de fuente deberán quedar identificados en los recursos del proyecto.

**Spacing y Grid System.** Se toma el espaciado de referencia como base, adaptando `px/rem` a la web y `dp` a Android. La app admitirá desplazamiento vertical y crecimiento de texto; las fichas operativas no dependerán de una anchura fija.

| Elemento | Espaciado base |
|---|---|
| Padding vertical de botones | 12–16. |
| Padding horizontal de botones | 24–32. |
| Separación entre textos relacionados | 8–12. |
| Separación entre elementos | 16–20. |
| Separación entre secciones | 48–64 en landing; ajustar a la densidad de información de la app. |

La landing utilizará una grilla adaptable que pase de varias columnas a una columna en pantallas estrechas. La app agrupará información mediante tarjetas y listas; las acciones importantes deberán permanecer accesibles al abrir el teclado o ampliar el texto.

**Buttons.** El botón primario resalta la acción principal; el secundario permite cancelar, volver o consultar. Se representarán los estados habilitado, deshabilitado, foco, interacción y procesamiento. Durante una operación en curso se mostrará progreso y se evitarán envíos repetidos accidentales. La API seguirá aplicando idempotencia cuando corresponda.

**Input System.** Los formularios tendrán etiqueta, ayuda, valor y error identificables. Se utilizará el tipo de teclado apropiado para correo, teléfono, cantidades y números. La validación local ayuda al usuario; el backend conserva la validación definitiva y la autorización. Ante un error recuperable se preservarán los valores ingresados y se mostrará cómo continuar.

<div style="page-break-after: always;"></div>

#### 4.1.8.2. Information Architecture

La información se organiza de forma jerárquica para localizar funciones, secuencial para completar operaciones y tabular para comparar alternativas cuando el tamaño de pantalla lo permita. Los historiales se presentan cronológicamente; los recursos y clientes permiten orden alfabético y filtros por estado, fecha o identificación.

| Rol o función operativa | Agrupación de navegación | Contextos que respaldan las operaciones |
|---|---|---|
| Cliente autorizado | Mis envíos, seguimiento, entregas, documentos y pagos. | Customer, Shipment, Tracking, Delivery, Billing. |
| Coordinación logística | Envíos, almacén, planificación, viajes e incidencias. | Shipment, Warehouse, Dispatch, Trip, Incident. |
| Conductor | Viaje asignado, ruta, jornada, incidencias y confirmación de entrega. | Trip, Tracking, Time & Attendance, Incident, Delivery. |
| Administración operativa | Flota, mantenimiento, personal, jornadas y elegibilidad. | Fleet, Maintenance, Workforce, Time & Attendance, Compliance. |
| Administración comercial | Clientes, comprobantes, pagos e indicadores autorizados. | Customer, Billing, Reporting. |
| Funciones transversales | Cuenta, permisos, historial y reportes autorizados. | Identity, Operational History, Reporting. |

Estas agrupaciones sirven para diseñar pantallas; la autorización concreta se define en Identity & Access y se aplica en las APIs. Un usuario puede recibir varios permisos. Ocultar una opción en la app no reemplaza el control de acceso del backend.

**Labeling Systems.** Se utilizarán nombres de negocio comprensibles: “Envíos”, “Almacén”, “Flota”, “Mantenimiento”, “Jornada”, “Planificar despacho”, “Viajes”, “Incidencias”, “Entregas”, “Comprobantes” e “Historial”. Los nombres técnicos de microservicios, eventos o modelos permanecerán en la documentación de desarrollo.

**Searching Systems.** Las listas operativas incorporarán búsqueda y filtros pertinentes: envío o viaje por identificador; vehículo por placa; conductor por nombre; historial por fecha y estado. Cada consulta mostrará resultados, estado vacío, carga y error. Se conservarán los filtros al regresar desde un detalle. El mapa y la última ubicación incluirán fecha de captura y estado de actualización.

**Navigation Systems.** La landing enlaza sus secciones mediante navegación visible. La app presenta las funciones de mayor frecuencia según permisos y mantiene una ruta clara de regreso. Las operaciones extensas separan consulta, edición y confirmación; los errores recuperables permitirán continuar sin perder información.

**SEO y metadatos.** El título HTML, la descripción, la jerarquía de encabezados y los textos alternativos se aplican a la landing. La app nativa utiliza nombre, descripción, recursos de publicación y etiquetas de accesibilidad; su navegación no depende de etiquetas HTML.

<div style="page-break-after: always;"></div>

#### 4.1.8.3. Landing Page UI Design

El diseño de la landing page de **TrackTruck** se encuentra elaborado en Figma e incluye **wireframes, mock-ups y un prototipo de navegación**. Estos artefactos definen la organización del contenido, la apariencia visual y el recorrido del visitante, y sirven como referencia para la implementación de la página.

**Landing Page Wireframe.** Se elaboraron los wireframes para organizar la cabecera, el menú de navegación, las secciones principales y el pie de página. La estructura comprende cinco secciones:

| **Sección** | **Contenido de TrackTruck** | **Acción o propósito** |
| --- | --- | --- |
| Inicio | Nombre del producto y propuesta de valor para coordinar el transporte de carga. | Presentar TrackTruck y orientar al visitante hacia la información del servicio. |
| Servicio | Presentación de las funcionalidades de envíos, planificación, seguimiento, incidencias y entrega. | Explicar el alcance del producto y sus beneficios. |
| Sobre nosotros | Descripción de LogiGo, la problemática identificada y el objetivo del proyecto. | Dar a conocer la startup y la motivación de la solución. |
| Integrantes | Presentación de los cinco integrantes del equipo. | Identificar a los responsables del proyecto. |
| Contáctanos | Diseño de la sección de contacto y de los elementos destinados a solicitar información. | Facilitar el contacto con el equipo y las consultas sobre el servicio. |

**Landing Page Mock-up.** Se elaboraron los mock-ups que representan la apariencia visual de la landing page. Estos diseños concretan la distribución de los elementos, la jerarquía de los textos, los colores, las tipografías, las imágenes y los componentes de interfaz, tomando como referencia las guías de estilo del apartado 4.1.8.1.

**Landing Page Prototype.** Se elaboró el prototipo en Figma para representar el recorrido del visitante y la navegación entre las secciones de la página. El prototipo permite presentar la experiencia propuesta y revisar la relación entre los elementos de navegación y el contenido.

**Estado del diseño:** wireframes, mock-ups y prototipo elaborados y disponibles en el archivo de Figma.

**Enlace al diseño y prototipo:** [Ver Landing Page de TrackTruck en Figma](https://www.figma.com/design/vCqC47s66ZJhjitxluqHvS/Untitled?node-id=0-1&t=lRQvaAVcNTiV4ONG-1).

<div style="page-break-after: always;"></div>

#### 4.1.8.4. Mobile Applications UX/UI Design

El diseño UX/UI de la aplicación móvil de **TrackTruck** se encuentra elaborado en Figma e incluye **wireframes, wireflow diagrams, mock-ups y user flow diagrams**. Estos artefactos organizan las pantallas de acceso, operación y consulta, y relacionan la experiencia del usuario con las historias y responsabilidades arquitectónicas del proyecto.

**Mobile Applications Wireframes.** Se elaboraron los wireframes para definir la estructura de las pantallas, la distribución de los elementos, las acciones principales y la navegación. El catálogo de diseño se organiza en los siguientes grupos:

| **Grupo de pantallas** | **Contenido del diseño** | **Relación con la arquitectura** |
| --- | --- | --- |
| Acceso y cuenta | Inicio de sesión, recuperación y gestión de cuenta según el alcance; mensajes de credenciales inválidas y sesión vencida. | Identity & Access. |
| Clientes y envíos | Datos del cliente, creación y consulta del envío, carga y estado. | Customer Management y Shipment Management. |
| Almacén | Recepción, preparación y salida de carga, con cantidades y estados visibles. | Warehouse Operations. |
| Recursos | Conductores, vehículos, mantenimiento, personal y disponibilidad. | Fleet Management, Maintenance Management y Workforce Management. |
| Jornada y elegibilidad | Horas registradas, descansos y presentación de restricciones operativas. | Time & Attendance y Driver Safety & Compliance. |
| Planificación | Alternativas de conductor, vehículo y ruta; prioridad, duración estimada, motivos y aprobación autorizada. | Dispatch Planning. |
| Viaje y mapa | Viaje asignado, inicio, estado, ubicación y reportes pendientes de sincronización. | Trip Execution y Tracking & Geolocation. |
| Incidencia y entrega | Registro de incidencias, atención, cantidades entregadas, resultado y evidencia. | Incident Management y Delivery Management. |
| Documentos y consulta | Comprobantes, pagos, historial e indicadores, según los permisos del usuario. | Billing & Payments, Operational History y Reporting & Analytics. |

**Mobile Applications Wireflow Diagrams.** Se elaboraron los wireflows para relacionar las pantallas con las acciones y decisiones de cada actor. Los recorridos contemplados son:

| **Actor** | **Recorrido representado** |
| --- | --- |
| Coordinación | Envío preparado → solicitud de alternativas → revisión → aprobación o ajuste → viaje programado. |
| Conductor | Viaje asignado → inicio → seguimiento y posibles incidencias → finalización del recorrido y registro de la entrega correspondiente. |
| Cliente | Consulta del envío → detalle → seguimiento → consulta de evidencias y documentos autorizados. |

Los wireflows contemplan situaciones que afectan la continuidad de la operación, como falta de recursos aptos, conflictos de reserva, sesión vencida y desconexión.

**Mobile Applications Mock-ups.** Se elaboraron los mock-ups de las pantallas priorizadas, aplicando la identidad visual de TrackTruck y las guías de estilo del apartado 4.1.8.1. Estos diseños concretan la jerarquía visual, los colores, las tipografías, los formularios, los botones y los componentes de navegación.

El diseño contempla los estados normal, carga, vacío, validación, error, procesamiento y sin conexión. La presentación del seguimiento diferencia la última ubicación registrada de una lectura actualizada. Las recomendaciones de planificación asistida se representan como alternativas sujetas a aprobación.

**Mobile Applications User Flow Diagrams.** Se elaboraron los diagramas de flujo de usuario para describir los objetivos, actores, precondiciones, decisiones y resultados de los recorridos principales. Los flujos incluyen las acciones de inicio y finalización de viaje, aprobación del despacho y confirmación de entrega, manteniendo diferenciados el cierre del recorrido y el resultado de la entrega.

**Estado del diseño:** wireframes, wireflows, mock-ups y user flows elaborados y disponibles en Figma. Las pantallas organizan la interacción del usuario y mantienen las responsabilidades de los bounded contexts definidos en la arquitectura.

**Enlace al diseño móvil:** [Ver diseños de TrackTruck en Figma](https://www.figma.com/design/vCqC47s66ZJhjitxluqHvS/Untitled?node-id=0-1&t=lRQvaAVcNTiV4ONG-1).

<div style="page-break-after: always;"></div>

#### 4.1.8.5. Mobile Applications Prototyping

Se elaboró un **prototipo navegable de la aplicación móvil de TrackTruck en Figma**, a partir de los wireframes, mock-ups y flujos de usuario definidos en el apartado anterior.

El prototipo representa la navegación entre las pantallas priorizadas y permite recorrer la experiencia propuesta para los distintos actores. Su propósito es facilitar la revisión de la organización del contenido, la identificación de las acciones principales y la continuidad de los flujos antes de trasladar los ajustes a la aplicación.

| **Aspecto** | **Descripción** |
| --- | --- |
| Herramienta | Figma. |
| Artefacto | Prototipo navegable de la aplicación móvil de TrackTruck. |
| Base del prototipo | Wireframes, wireflow diagrams, mock-ups y user flow diagrams elaborados para el proyecto. |
| Alcance | Pantallas y recorridos priorizados de acceso, operación y consulta, según el rol del usuario y el incremento. |
| Propósito de revisión | Recorrer la navegación, reconocer las acciones principales, comprender los estados de la interfaz y revisar la secuencia de las operaciones. |
| Relación con la implementación | Referencia para desarrollar y ajustar las pantallas de la aplicación móvil. La comprobación de la app conectada al backend se documenta mediante las pruebas de sistema del apartado 5.1.1. |
| Estado | Prototipo navegable elaborado y disponible en el archivo de Figma. |

El prototipo permite presentar los recorridos y discutir ajustes de interacción y diseño. Los resultados de pruebas con participantes se documentan a partir de las actividades de validación realizadas por el equipo.

**Enlace al prototipo y sus diseños:** [Ver archivo de TrackTruck en Figma](https://www.figma.com/design/vCqC47s66ZJhjitxluqHvS/Untitled?node-id=0-1&t=lRQvaAVcNTiV4ONG-1).

<div style="page-break-after: always;"></div>

## 4.2. Architectural Drivers

Los drivers arquitectónicos de TrackTruck orientan las decisiones de diseño según los objetivos del negocio, las funcionalidades requeridas y los atributos de calidad prioritarios: disponibilidad, interoperabilidad, rendimiento y seguridad.

### 4.2.1. Design Purpose

El propósito del diseño es establecer una arquitectura implementable para la app móvil y los servicios C# de TrackTruck, organizada en los 17 bounded contexts y comprobable mediante pruebas e incrementos desplegados.

La arquitectura debe sostener tanto el flujo operacional mínimo como su ampliación progresiva: cliente y envío, preparación de carga, planificación con recursos elegibles, ejecución y seguimiento, incidencias, entrega y cierre financiero e histórico. La IA apoya la recomendación y las reglas obligatorias y la aprobación autorizada controlan el despacho.

| Driver de negocio | Resultado esperado | Relación con el diseño |
|---|---|---|
| BD01 — Visibilidad | Consultar estado de envío y viaje y antigüedad de la ubicación. | Shipment, Trip, Tracking y app móvil. |
| BD02 — Continuidad y seguridad operacional | Considerar jornada, descanso, disponibilidad y aptitud técnica antes de asignar. | Workforce, Time & Attendance, Compliance, Maintenance y Dispatch. |
| BD03 — Trazabilidad | Reconstruir decisiones, recorrido, incidencias y entrega. | Eventos de integración y Operational History. |
| BD04 — Eficiencia de coordinación | Reducir consultas dispersas y esfuerzo de planificación. | Contratos entre contextos y recomendación asistida por IA. |
| BD05 — Control del cierre | Relacionar entrega, cargo, comprobante y pago. | Delivery, Shipment y Billing & Payments. |

Las metas de negocio se medirán durante el piloto. Los objetivos de calidad de 4.2.3 son condiciones de prueba y no resultados obtenidos.

<div style="page-break-after: always;"></div>

### 4.2.2. Primary Functionality (Primary User Stories)

Las PUS agrupan historias existentes para identificar su influencia arquitectónica. La trazabilidad se conserva mediante los identificadores US de 3.2; las PUS no sustituyen ni duplican historias del backlog.

| Código | Funcionalidad y US relacionadas | Impacto arquitectónico |
|---|---|---|
| PUS01 | Acceso y permisos: US46–US52. | Identity & Access, autorización en cada servicio y manejo de sesión móvil. |
| PUS02 | Organización, cliente y envío: US01–US02, US53–US55. | Propiedad diferenciada de datos y consulta limitada al cliente autorizado. |
| PUS03 | Recepción y preparación: US56–US57. | Warehouse informa CargoPrepared; Shipment publica disponibilidad de envío. |
| PUS04 | Flota, mantenimiento y kilometraje: US03–US08, US23–US24, US58–US59. | Fichas operativas y condición técnica en propietarios distintos. |
| PUS05 | Personal, disponibilidad, jornada y elegibilidad: US60–US65. | Datos laborales y evaluación versionada para la asignación. |
| PUS06 | Planificación y recomendación: US09, US11–US12, US25, US66–US70. | Dispatch, IA interna, proveedor de rutas, reservas, fallback y aprobación. |
| PUS07 | Registro y ejecución de viaje: US10, US13, US17, US26–US29, US71. | Estados de Trip, plan aprobado e integración de inicio/finalización. |
| PUS08 | Seguimiento y paradas: US14–US16, US30–US34, US72–US73. | Ingestión, deduplicación, fechas, persistencia móvil y actualización de ubicación. |
| PUS09 | Incidencias y contacto: US18–US20, US35–US38. | Incident, consulta de asignación y datos de contacto, marcador móvil. |
| PUS10 | Entrega y cierre financiero: US74–US78. | Delivery, Shipment, Billing y adaptadores de pago/facturación. |
| PUS11 | Historial y análisis: US21–US22, US39–US45, US79–US80. | Proyecciones propias, consumidores idempotentes e indicadores definidos. |

<div style="page-break-after: always;"></div>

### 4.2.3. Quality Attribute Scenarios

Los escenarios utilizan fuente, estímulo, ambiente, artefacto, respuesta y medida. Disponibilidad, rendimiento, seguridad e interoperabilidad son los atributos prioritarios; se añaden escenarios sobre IA, concurrencia, continuidad móvil y trazabilidad por su impacto en el alcance. Todas las medidas son objetivos iniciales de prueba y requieren un informe con versión y condiciones de ejecución.

#### QAS01: Disponibilidad

| Parte | Descripción |
| --- | --- |
| Fuente de estímulo | Proveedor de mapas y rutas |
| Estímulo | Deja de responder durante una operación. |
| Medioambiente | Viajes en curso y reportes GPS válidos llegando al backend. |
| Artefacto | Adaptador externo y Tracking. |
| Respuesta | Se informa indisponibilidad del mapa sin detener la persistencia de reportes. |
| Medida de respuesta | Respuesta controlada de falla en máximo 5 s; todos los reportes válidos aceptados por la API durante una interrupción de 10 min quedan persistidos sin duplicación. |

#### QAS02: Rendimiento

| Parte | Descripción |
| --- | --- |
| Fuente de estímulo | 100 fuentes de ubicación |
| Estímulo | Cada fuente envía un reporte cada 10 s. |
| Medioambiente | Carga controlada durante 30 min; infraestructura y versión registradas. |
| Artefacto | Ingestión y consulta de Tracking. |
| Respuesta | Valida, persiste y deja consultables los reportes. |
| Medida de respuesta | Al menos 95 % de reportes queda disponible para consulta en ≤ 3 s desde su recepción en el servidor; registrar errores, percentiles y volumen efectivo. |

#### QAS03: Seguridad

| Parte | Descripción |
| --- | --- |
| Fuente de estímulo | Usuario sin el permiso requerido o de otra organización |
| Estímulo | Solicita una operación o dato protegido. |
| Medioambiente | Cuentas y recursos de prueba de dos organizaciones. |
| Artefacto | API protegidas e Identity & Access. |
| Respuesta | Rechaza la solicitud sin modificar ni revelar el recurso protegido. |
| Medida de respuesta | 100 % de los casos de acceso ajeno y permisos insuficientes se rechaza; credenciales ausentes o inválidas producen 401, y permiso insuficiente 403 según contrato. |

<div style="page-break-after: always;"></div>

#### QAS04: Interoperabilidad

| Parte | Descripción |
| --- | --- |
| Fuente de estímulo | App Android y fuente de posición |
| Estímulo | Envían solicitudes y reportes según contrato; también envían entradas inválidas. |
| Medioambiente | Versiones de contrato registradas y entorno de integración. |
| Artefacto | OpenAPI, endpoint de ingestión y adaptador. |
| Respuesta | Acepta entradas válidas y rechaza las inválidas con error documentado. |
| Medida de respuesta | 100/100 reportes válidos conservan identidad, coordenadas y recordedAt; el conjunto inválido se rechaza sin persistir datos incorrectos. |

#### QAS05: Disponibilidad de planificación

| Parte | Descripción |
| --- | --- |
| Fuente de estímulo | Motor de recomendación de IA |
| Estímulo | Falla o supera su tiempo máximo. |
| Medioambiente | Existe información obligatoria suficiente y recursos elegibles. |
| Artefacto | Dispatch Planning y Strategy. |
| Respuesta | Activa la estrategia básica, identifica el modo y conserva las validaciones. |
| Medida de respuesta | En los casos preparados, entrega alternativa básica en ≤ 5 s y ninguna utiliza recursos inválidos; si faltan datos críticos no autoriza el plan. |

#### QAS06: Control y trazabilidad de IA

| Parte | Descripción |
| --- | --- |
| Fuente de estímulo | Coordinador de operaciones |
| Estímulo | Solicita y aprueba una recomendación. |
| Medioambiente | Modelo, datos y reglas identificados; conjunto de evaluación separado. |
| Artefacto | Planning Recommendation Engine y registro del plan. |
| Respuesta | Registra resultado del modelo, criterios, entradas relevantes, versiones y aprobación. |
| Medida de respuesta | Todas las recomendaciones aprobables respetan restricciones en los casos de prueba. La evaluación del modelo registra MAE en minutos y comparación con la línea base; objetivo inicial: mejorar esa línea base antes de aceptar el componente como útil. |

<div style="page-break-after: always;"></div>

#### QAS07: Integridad y concurrencia

| Parte | Descripción |
| --- | --- |
| Fuente de estímulo | Dos solicitudes concurrentes y reintentos |
| Estímulo | Intentan aprobar planes que reservan el mismo recurso en intervalos superpuestos. |
| Medioambiente | Servicios operativos y persistencia de Dispatch disponible. |
| Artefacto | Reservas y handlers de aprobación. |
| Respuesta | Confirma una reserva, rechaza la incompatible y conserva resultados idempotentes. |
| Medida de respuesta | Una sola reserva incompatible se confirma; la otra recibe 409 según contrato. Reenviar la misma clave recupera el resultado sin duplicarlo. |

#### QAS08: Continuidad móvil

| Parte | Descripción |
| --- | --- |
| Fuente de estímulo | Dispositivo Android con permisos concedidos |
| Estímulo | Pierde conexión, conserva reportes y recupera conexión con la app en primer plano. |
| Medioambiente | Veinte reportes identificados; captura autorizada durante el viaje. |
| Artefacto | Persistencia local y sincronización con Tracking. |
| Respuesta | Conserva y reenvía reportes con reportId y recordedAt originales. |
| Medida de respuesta | 20/20 reportes válidos llegan una sola vez en efecto al backend dentro de 60 s del reintento activo; la fecha de captura determina la última posición. Se documenta aparte el comportamiento permitido en segundo plano. |

#### QAS09: Trazabilidad

| Parte | Descripción |
| --- | --- |
| Fuente de estímulo | Responsable de operaciones |
| Estímulo | Consulta una operación que produjo eventos en varios servicios. |
| Medioambiente | Conjunto de diez eventos controlados, procesados por consumidores. |
| Artefacto | Operational History y registros correlacionados. |
| Respuesta | Reconstruye los hechos y su origen mediante identificadores y secuencias. |
| Medida de respuesta | Los diez eventos son consultables sin duplicados con eventId, origen, occurredAt y correlationId; los logs no incluyen contraseñas ni tokens completos. |

<div style="page-break-after: always;"></div>

### 4.2.4. Constraints

| Código | Restricción o decisión vigente | Implicación |
|---|---|---|
| CON01 | Backend implementado en C#, según la rectificación del alcance. | Se adopta ASP.NET Core y un SDK .NET con soporte; código, ejecución y pruebas corresponden a esa implementación. |
| CON02 | Frontend mediante app móvil. | Se adopta Android con Kotlin y Jetpack Compose como elección del proyecto; se entrega un APK identificable y el flujo integrado. |
| CON03 | Pruebas de software del incremento. | Se ejecutan pruebas de dominio, API/integración, app y flujo end-to-end pertinentes; el informe conserva sus resultados reales. |
| CON04 | Despliegue y documentación del incremento implementado. | Se registra entorno, versión, servicios, configuración reproducible y evidencia de ejecución. |
| CON05 | API y eventos con contratos explícitos. | REST/JSON y OpenAPI para HTTP; esquemas y versiones para eventos. |
| CON06 | Autonomía de persistencia. | Datos privados del servicio, migraciones propias y referencias externas sin FK entre bases. |
| CON07 | Acceso según rol, organización y recurso. | Autorización en cada servicio además de los controles de la app y gateway. |
| CON08 | IA como capacidad de Dispatch Planning. | Modelo y evaluación identificados; filtro obligatorio, explicación, aprobación humana y fallback. |
| CON09 | Reglas laborales del caso. | Se modelan 8 h ordinarias y un límite total de 14 h al día como reglas configurables del producto. Las adicionales se registran separadas y los descansos se planifican. |
| CON10 | Control de versiones del equipo. | Repositorios identificables, GitFlow, Conventional Commits, versiones y trazabilidad por historia. |
| CON11 | Condiciones de integración externa y Android. | Se respetan contratos, permisos de ubicación y restricciones del sistema operativo; las fuentes simuladas y sandbox se identifican. |

CON09 refleja los parámetros del caso de estudio y no establece una equivalencia con límites legales. Driver Safety & Compliance conserva la política aplicable y su versión. Time & Attendance conserva las horas ordinarias, adicionales y descansos; el total trabajado utiliza ambos tipos de horas para evaluar elegibilidad. El cálculo de planilla y pago de remuneraciones requiere su proceso propio, distinto de Billing & Payments del servicio logístico.

<div style="page-break-after: always;"></div>

### 4.2.5. Architectural Concerns

| Código | Preocupación | Orientación y comprobación |
|---|---|---|
| AC01 | Falla de proveedor de mapas, pagos o IA. | Adaptadores, timeout, Circuit Breaker y respuesta controlada; QAS01 y QAS05. |
| AC02 | Aumento de carga de posicionamiento. | Índices, ingestión con recursos limitados y medición de QAS02. |
| AC03 | Acceso por rol o a otra organización. | Autorización de recurso en API y pruebas de QAS03. |
| AC04 | Reportes y eventos repetidos o fuera de orden. | Identificadores, fechas de captura, secuencia del agregado e Inbox; QAS04 y QAS09. |
| AC05 | Cambios de proveedor o contrato. | ACL, versionado y pruebas de adaptador y contrato. |
| AC06 | Elegibilidad desactualizada entre propuesta y aprobación. | Registrar vigencia y fuentes; revalidar datos críticos al aprobar e iniciar. |
| AC07 | Reservas simultáneas y consistencia entre servicios. | Reserva transaccional en Dispatch, idempotencia y compensación de fallos del flujo; QAS07. |
| AC08 | Datos insuficientes o evaluación inadecuada de IA. | Dataset identificado, separación de entrenamiento y evaluación, baseline, métricas y modo básico explícito. |
| AC09 | Captura móvil afectada por permisos, batería o conectividad. | Estado visible, almacenamiento autorizado de reportes y pruebas en dispositivo; QAS08. |
| AC10 | Confundir viaje completado con envío entregado. | Trip y Delivery conservan estados propios; Shipment actualiza su estado con eventos de entrega. |
| AC11 | Alcance empresarial excesivo para los Sprints. | Mantener arquitectura objetivo y acordar historias de cada incremento con capacidad y evidencia. |
| AC12 | Declarar un patrón o resultado sin implementación comprobable. | Vincular clases, commits, pruebas y ejecución; mantener pendientes los datos no disponibles. |

<div style="page-break-after: always;"></div>

## 4.3. ADD Iterations

Se aplica ADD mediante cinco iteraciones de diseño. Cada una selecciona drivers, refina elementos, define conceptos, responsabilidades e interfaces y establece criterios de revisión. Las iteraciones ADD refinan la arquitectura; los Sprints implementan incrementos de software y no tienen una correspondencia uno a uno con ellas.

Las vistas y decisiones siguientes constituyen diseño documentado. Sus diagramas, revisiones, tableros y realización en código se completarán con evidencia del equipo. Se conservan los temas logísticos del informe y se alinean con C#, app móvil, pruebas y los 17 contextos.
### 4.3.1. Iteration 1: Global System Structure

Definir la estructura global del producto, su frontend móvil, backend C# y mecanismos de integración, identificando los 17 bounded contexts y un flujo implementable por incrementos.

#### 4.3.1.1. Architectural Design Backlog 1

| ID | Trabajo de diseño | Drivers relacionados | Prioridad |
| --- | --- | --- | --- |
| ADB01 | Delimitar los 17 contextos y su lenguaje | PUS01–PUS11; BD01–BD05 | Alta |
| ADB02 | Definir propietarios de modelos, reglas y datos | CON06; AC10 | Alta |
| ADB03 | Definir relaciones, contratos y eventos entre contextos | QAS04; AC04 | Alta |
| ADB04 | Definir servicios C# y estructura Clean Architecture/CQRS | CON01; CON04 | Alta |
| ADB05 | Definir REST, broker y publicación Outbox/consumo idempotente | QAS01; QAS04; QAS07 | Alta |
| ADB06 | Definir adaptadores de mapas, posicionamiento, pagos y facturación | AC01; AC05; CON11 | Alta |
| ADB07 | Definir Identity & Access y acceso móvil por rol y organización | PUS01; QAS03 | Alta |
| ADB08 | Definir almacenamiento privado y referencias entre servicios | CON06; QAS07 | Alta |
| ADB09 | Definir trazabilidad, vistas C4/UML y comprobación por incremento | QAS09; CON03; CON04 | Alta |

#### 4.3.1.2. Establish Iteration Goal by Selecting Drivers

Establecer un mapa coherente de responsabilidades, aplicaciones, servicios y contratos que permita implementar el primer incremento protegido y mantener una arquitectura objetivo con crecimiento gradual.

| Tipo | Drivers seleccionados |
| --- | --- |
| Funcionalidad | PUS01–PUS11: ciclo logístico completo y acceso por rol. |
| Calidad prioritaria | QAS01–QAS04: disponibilidad, rendimiento, seguridad e interoperabilidad. |
| Calidad complementaria | QAS07–QAS09: integridad, continuidad móvil y trazabilidad. |
| Restricciones | CON01–CON08: C#, app móvil, pruebas, despliegue, contratos y datos privados. |
| Preocupaciones | AC03, AC04, AC11 y AC12: aislamiento, duplicación, capacidad y evidencia. |

<div style="page-break-after: always;"></div>

#### 4.3.1.3. Choose One or More Elements of the System to Refine

Se refina TrackTruck como sistema y se separan sus modelos según las siguientes capacidades. Estas definiciones son la referencia del resto del informe.

| Código | Bounded context | Responsabilidad | Límite principal |
| --- | --- | --- | --- |
| BC01 | Identity & Access | Usuarios, credenciales, pertenencia, roles, permisos y sesiones. | No administra fichas laborales, flota ni clientes del servicio. |
| BC02 | Customer Management | Organizaciones usuarias y clientes del servicio logístico. | Distingue la organización propietaria del cliente remitente o contratante. |
| BC03 | Shipment Management | Envíos, cargas y solicitudes de transporte hasta su entrega. | Es propietario del estado del envío y consume resultados de almacén, viaje y entrega. |
| BC04 | Warehouse Operations | Recepción, ubicación, almacenamiento, preparación y salida de mercancía. | Conserva cantidades físicas y operaciones de almacén; informa preparación al contexto de envíos. |
| BC05 | Fleet Management | Fichas operativas de conductores y vehículos y estado administrativo. | La elegibilidad laboral y condición de mantenimiento tienen propietarios distintos. |
| BC06 | Maintenance Management | Mantenimiento preventivo y correctivo, kilometraje y aptitud técnica. | Publica restricciones del vehículo; no asigna recursos a viajes. |
| BC07 | Workforce Management | Empleados, relación operativa, asignaciones laborales y disponibilidad. | Mantiene el calendario laboral; Dispatch Planning conserva las reservas de despacho. |
| BC08 | Time & Attendance | Jornadas, intervalos trabajados, descansos y horas adicionales. | Registra hechos y clasificaciones de tiempo; Compliance evalúa las restricciones operativas. |
| BC09 | Driver Safety & Compliance | Políticas operativas y evaluación de elegibilidad del conductor. | Utiliza jornada y disponibilidad y devuelve decisión, motivos y versión de reglas. |
| BC10 | Dispatch Planning | Alternativas de conductor, vehículo y ruta, recomendaciones de IA, reservas y aprobación. | Aplica restricciones antes de recomendar y revalida antes de aprobar; conserva revisiones del plan. |
| BC11 | Trip Execution | Inicio, ejecución, estados, cambios autorizados y finalización del viaje. | Conserva una referencia al plan aprobado; el fin del recorrido y la entrega del envío son hechos distintos. |
| BC12 | Tracking & Geolocation | Reportes de ubicación, última posición conocida, recorrido y paradas. | Registra fecha de captura y recepción; no administra incidencias ni aprueba recursos. |
| BC13 | Incident Management | Incidencias, emergencias, clasificación, atención y resolución operativa. | Puede iniciar una solicitud de replanificación; no modifica directamente el viaje. |
| BC14 | Delivery Management | Confirmación, cantidades, recepción y evidencia de entrega y sus excepciones. | Publica resultados para actualizar el envío; no emite facturas. |
| BC15 | Billing & Payments | Precios, cotizaciones, cargos, pagos, boletas, facturas y comprobantes. | Gestiona ingresos del servicio logístico; la liquidación de horas laborales se deriva al proceso de planilla. |
| BC16 | Operational History | Historial consolidado de eventos relevantes de una operación. | Construye una proyección consultable y conserva el origen; cada contexto mantiene sus datos fuente. |
| BC17 | Reporting & Analytics | Indicadores, reportes y análisis operacional. | Consume eventos o contratos y construye sus propios modelos de lectura. |

Fleet conserva la ficha del conductor; Workforce su relación laboral y disponibilidad; Time & Attendance los intervalos de tiempo; Compliance la evaluación de elegibilidad. La IA queda como componente de Dispatch Planning. No se añade un contexto independiente de IA, Profiles o Route Planning a esta versión del mapa.

<div style="page-break-after: always;"></div>

#### 4.3.1.4. Choose One or More Design Concepts That Satisfy the Selected Drivers

| Concepto | Aplicación |
| --- | --- |
| DDD | Definir los límites del lenguaje y reglas por contexto. |
| Microservicios | Proponer unidades desplegables independientes, reflejando solo las implementadas en la vista del Sprint. |
| Clean Architecture y CQRS | Separar Domain, Application, Infrastructure y API; commands y queries en Application. |
| MVVM y flujo unidireccional | Organizar la app Android por estados, casos de uso y repositorios. |
| REST y OpenAPI | Definir solicitudes, respuestas, errores y autorización explícitos. |
| Eventos y Outbox/Inbox | Propagar hechos persistidos, recuperar publicación y deduplicar consumidores. |
| Almacenamiento privado | Evitar bases compartidas y claves foráneas entre servicios. |
| Adapter / ACL | Aislar proveedores y contratos externos. |
| Gateway y autorización de servicio | Centralizar entrada y conservar validación de acceso en cada API. |

<div style="page-break-after: always;"></div>

#### 4.3.1.5. Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

| Elemento propuesto | Contexto/capa | Responsabilidad | Interfaces propuestas |
| --- | --- | --- | --- |
| IdentityService | Identity & Access | Usuarios, credenciales, pertenencia, roles, permisos y sesiones. | POST /api/v1/auth/login; /refresh; /logout; GET/POST /api/v1/users; roles y permisos. |
| CustomerService | Customer Management | Organizaciones usuarias y clientes del servicio logístico. | GET/POST /api/v1/organizations; GET/POST /api/v1/customers. |
| ShipmentService | Shipment Management | Envíos, cargas y solicitudes de transporte hasta su entrega. | GET/POST /api/v1/shipments; GET /api/v1/shipments/{id}; comando de disponibilidad. |
| WarehouseService | Warehouse Operations | Recepción, ubicación, almacenamiento, preparación y salida de mercancía. | POST /api/v1/warehouse/receipts; POST /api/v1/warehouse/preparations. |
| FleetService | Fleet Management | Fichas operativas de conductores y vehículos y estado administrativo. | GET/POST /api/v1/drivers; GET/POST /api/v1/vehicles; actualización autorizada. |
| MaintenanceService | Maintenance Management | Mantenimiento preventivo y correctivo, kilometraje y aptitud técnica. | GET/POST /api/v1/maintenance/orders; POST /api/v1/maintenance/mileage; consulta de aptitud. |
| WorkforceService | Workforce Management | Empleados, relación operativa, asignaciones laborales y disponibilidad. | GET/POST /api/v1/workforce/employees; calendario de disponibilidad. |
| TimeAttendanceService | Time & Attendance | Jornadas, intervalos trabajados, descansos y horas adicionales. | POST /api/v1/attendance/sessions; /breaks; /overtime; consulta de jornada. |
| DriverComplianceService | Driver Safety & Compliance | Políticas operativas y evaluación de elegibilidad del conductor. | POST /api/v1/compliance/eligibility-evaluations; consulta de política vigente. |
| DispatchPlanningService | Dispatch Planning | Alternativas de conductor, vehículo y ruta, recomendaciones de IA, reservas y aprobación. | POST /api/v1/dispatch/plans; /recommendations; /{id}/approval; /{id}/revisions. |
| TripExecutionService | Trip Execution | Inicio, ejecución, estados, cambios autorizados y finalización del viaje. | GET/POST /api/v1/trips; POST /api/v1/trips/{id}/start; /completion; /cancellation. |
| TrackingService | Tracking & Geolocation | Reportes de ubicación, última posición conocida, recorrido y paradas. | POST /api/v1/tracking/positions; GET /api/v1/tracking/trips/{tripId}; actualización de motivo de parada. |
| IncidentService | Incident Management | Incidencias, emergencias, clasificación, atención y resolución operativa. | GET/POST /api/v1/incidents; acciones y resolución autorizadas. |
| DeliveryService | Delivery Management | Confirmación, cantidades, recepción y evidencia de entrega y sus excepciones. | POST /api/v1/deliveries; GET /api/v1/deliveries/{id}; evidencia y resultado. |
| BillingService | Billing & Payments | Precios, cotizaciones, cargos, pagos, boletas, facturas y comprobantes. | POST /api/v1/billing/quotes; /invoices; /payments; callback verificado. |
| OperationalHistoryService | Operational History | Historial consolidado de eventos relevantes de una operación. | GET /api/v1/history/operations/{id}; consumidores de eventos. |
| ReportingService | Reporting & Analytics | Indicadores, reportes y análisis operacional. | GET /api/v1/reports/operations; indicadores y filtros autorizados. |
| Android App | Frontend móvil | Pantallas, estado, captura autorizada y sincronización. | API por HTTPS y repositorio local. |
| API Gateway | Infraestructura | Entrada, enrutamiento y políticas generales. | Rutas de los servicios publicados. |
| Event Broker | Infraestructura | Distribuir eventos y conservar mensajes según configuración. | Publish–Subscribe y reintentos definidos. |

Los endpoints son contratos iniciales para refinar en OpenAPI; no establecen que ya estén publicados. Commands, queries y sus handlers pertenecen a Application. Ningún servicio escribe en la base de otro. Los envelopes de integración conservan eventId, schemaVersion, occurredAt, source, aggregateId, aggregateVersion, organizationId y correlationId.

| Relación | Mecanismo | Propietario del resultado |
| --- | --- | --- |
| Identity → API y app | Autenticación y autorización | Identity conserva cuentas; cada servicio verifica acceso. |
| Warehouse → Shipment → Dispatch | CargoPrepared y ShipmentReadyForDispatch | Cada servicio cambia su propio estado. |
| Fleet / Workforce / Attendance / Compliance / Maintenance → Dispatch | Consultas y hechos de cambio | Dispatch conserva el plan y reservas, fuentes conservan datos. |
| Dispatch → Trip | Consulta/contrato de plan aprobado y evento de aprobación | Trip valida y registra el viaje mediante comando idempotente. |
| Trip → Tracking | TripStarted y TripCompleted | Tracking controla su stream y reportes. |
| Delivery → Shipment / Billing | Resultado de entrega y datos del servicio | Shipment y Billing aplican sus reglas respectivas. |
| Contextos → History / Reporting | Eventos y proyecciones | Cada consumidor mantiene su lectura privada. |

<div style="page-break-after: always;"></div>

#### 4.3.1.6. Sketch Views (C4 & UML) and Record Design Decisions

| Vista | Archivo previsto | Contenido a revisar |
| --- | --- | --- |
| Bounded Context Map | assets/images/chapter4/iteration1-bounded-context-map.png | 17 contextos, propietarios y relaciones de colaboración. |
| C4 Containers | assets/images/chapter4/iteration1-c4-containers.png | App Android, gateway, APIs C#, broker y bases privadas; distinguir objetivo e incremento. |
| UML Components | assets/images/chapter4/iteration1-uml-components.png | Puertos y dependencias entre componentes de servicio y adaptadores. |

Las figuras presentan el mapa de bounded contexts y las vistas de contenedores y componentes de la Iteración 1.

![Bounded Context Map — Iteración 1](assets/images/chapter4/iteration1-bounded-context-map.png)

![C4 Containers — Iteración 1](assets/images/chapter4/iteration1-c4-containers.png)

<div style="page-break-after: always;"></div>

![UML Components — Iteración 1](assets/images/chapter4/iteration1-uml-components.png)

| ID | Decisión documentada | Justificación |
| --- | --- | --- |
| DD01 | Conservar los 17 contextos como arquitectura objetivo | Los modelos de negocio tienen propietarios claros. |
| DD02 | Implementar servicios C# y app Android por incrementos | Permite entregar código ejecutable y comprobar el flujo móvil. |
| DD03 | Mantener datos privados por servicio | Reduce dependencia de persistencia y mantiene integridad local. |
| DD04 | Usar REST para respuestas inmediatas | Contratos y errores verificables por cliente y API. |
| DD05 | Publicar hechos del negocio mediante eventos de integración | Los consumidores conservan modelos propios. |
| DD06 | Utilizar Outbox y deduplicación al integrar servicios | Se recuperan fallas de publicación y reintentos. |
| DD07 | Aislar modelos externos mediante adaptadores | Se limita el efecto de cambios de proveedor. |
| DD08 | Utilizar gateway como entrada de servicios publicados | Simplifica rutas externas sin sustituir autorización de cada servicio. |
| DD09 | Aplicar identidad, permisos y organización en las API | El control de acceso se mantiene aunque un servicio se invoque directamente. |
| DD10 | Vincular historias, código, pruebas y evidencia del incremento | Evita equiparar diseño documentado con software aceptado. |

<div style="page-break-after: always;"></div>

#### 4.3.1.7. Analysis of Current Design and Review Iteration Goal (Kanban Board)

El diseño se revisará con los criterios siguientes. Los resultados de revisión, responsables y evidencias se completarán cuando el equipo valide las vistas y decisiones. La definición escrita es un avance de diseño y debe distinguirse de la implementación y sus pruebas.

| Aspecto | Criterio de revisión | Estado |
| --- | --- | --- |
| Cobertura | Los 17 contextos tienen responsabilidad, límites y propietario. | Pendiente revisión y evidencia |
| Dependencias | Modelos externos ingresan mediante contratos y ACL. | Pendiente revisión y evidencia |
| Datos | Solo relaciones físicas locales y referencias externas. | Pendiente revisión y evidencia |
| Tecnologías | C# y frontend móvil se reflejan en contenedores y entorno. | Pendiente revisión y evidencia |
| Seguridad | Cada servicio protege rol, organización y recurso. | Pendiente revisión y evidencia |
| Entrega | El primer incremento tiene criterios de prueba y evidencia. | Pendiente revisión y evidencia |

El tablero de esta iteración seguirá ADB01–ADB09 con columnas Por hacer, En proceso, En revisión y Terminado. El estado de cada tarjeta se actualizará con el avance real; una tarea de diseño se cierra con modelo y revisión y una tarea de software con la Definition of Done.

![Kanban — Iteración 1](assets/images/chapter4/iteration1-kanban.png)

[Tablero de Iteración 1](https://trello.com/invite/b/6ac84cc391ecbbd25f3fd0d3/ATTI97b4450368046dc64bf149328a4c1591125F1969/tracktruck-iteracion-1-diseno-de-arquitectura)


<div style="page-break-after: always;"></div>

### 4.3.2. Iteration 2: Shipment and Warehouse Operations

Refinar clientes, envíos y operaciones de almacén hasta disponer de carga preparada para planificar el despacho, con contratos y estados consistentes.

#### 4.3.2.1. Architectural Design Backlog 2

| ID | Trabajo de diseño | Drivers relacionados | Prioridad |
| --- | --- | --- | --- |
| ADB10 | Definir límites entre cliente, envío y operación física de almacén | PUS02–PUS03; CON06 | Alta |
| ADB11 | Definir estados y comandos del envío | US54–US55; AC10 | Alta |
| ADB12 | Definir recepción, cantidades, ubicación y almacenamiento de carga | US56; QAS07 | Alta |
| ADB13 | Definir preparación, liberación y salida de carga | US57 | Alta |
| ADB14 | Definir integración Warehouse–Shipment y disponibilidad para Dispatch | QAS04 | Alta |
| ADB15 | Definir CargoPrepared y ShipmentReadyForDispatch con sus propietarios | QAS09; AC04 | Media |
| ADB16 | Definir idempotencia y consistencia local de operaciones | QAS07; AC07 | Alta |

#### 4.3.2.2. Establish Iteration Goal by Selecting Drivers

Permitir que un envío mantenga datos y estados válidos, que el almacén registre sus operaciones físicas y que Dispatch reciba una disponibilidad publicada por Shipment Management.

| Tipo | Drivers seleccionados |
| --- | --- |
| Funcionalidad | PUS02–PUS03; US53–US57. |
| Calidad | QAS03, QAS04 y QAS07: autorización, contratos e integridad. |
| Restricciones | CON01, CON03 y CON06: C#, pruebas y almacenamiento privado. |
| Preocupaciones | AC04 y AC10: duplicación y separación de estados. |

#### 4.3.2.3. Choose One or More Elements of the System to Refine

- Customer Management: ficha del cliente y organización.
- Shipment Management: envío, carga solicitada, prioridad y estado consolidado.
- Warehouse Operations: recepción, cantidades, ubicación y preparación.
- Dispatch Planning: consume la disponibilidad del envío.
- Identity & Access y Operational History: acceso autorizado y trazabilidad.

<div style="page-break-after: always;"></div>

#### 4.3.2.4. Choose One or More Design Concepts That Satisfy the Selected Drivers

| Concepto | Aplicación |
| --- | --- |
| Agregados y máquina de estados | Shipment y recepción/preparación validan sus transiciones locales. |
| Repository y transacción local | Datos de almacén y envíos se persisten dentro del servicio propietario. |
| REST y eventos de integración | Los comandos responden al usuario; los hechos informan cambios a otros contextos. |
| Outbox e idempotencia | Evitar que una recepción o liberación repetida duplique cantidades. |
| ACL | Traducir la preparación física al estado del envío según sus reglas. |


#### 4.3.2.5. Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

| Elemento | Responsabilidad | Interfaz o integración |
| --- | --- | --- |
| CustomerService | Validar referencia de cliente accesible | GET /customers/{id}; DTO de ficha autorizada |
| ShipmentService | Crear y consultar envíos y publicar disponibilidad | POST/GET /shipments; ShipmentCreated y ShipmentReadyForDispatch |
| WarehouseService | Recibir, almacenar, preparar y registrar salida | POST /warehouse/receipts y /preparations; CargoStored y CargoPrepared |
| DispatchPlanningService | Recibir envíos disponibles | Consumo ShipmentReadyForDispatch |
| OperationalHistoryService | Proyectar hechos de la operación | Consumo idempotente de eventos |

Warehouse publica CargoPrepared después de guardar la preparación. Shipment consume ese hecho, valida su transición y publica ShipmentReadyForDispatch. Los envíos que no utilizan almacén siguen una transición de disponibilidad autorizada definida por Shipment; no se inventa una recepción física.

| Evento | Productor | Contenido/efecto |
| --- | --- | --- |
| ShipmentCreated | Shipment Management | Datos mínimos y referencia del cliente. |
| CargoStored | Warehouse Operations | Recepción y ubicación confirmadas. |
| CargoPrepared | Warehouse Operations | Cantidades preparadas y referencia del envío. |
| ShipmentReadyForDispatch | Shipment Management | Envío autorizado para planificación. |
| ShipmentCancelled | Shipment Management | Cancelación y motivo; los consumidores aplican sus efectos locales. |

<div style="page-break-after: always;"></div>

#### 4.3.2.6. Sketch Views (C4 & UML) and Record Design Decisions

| Vista | Archivo previsto | Contenido a revisar |
| --- | --- | --- |
| C4 Containers | assets/images/chapter4/iteration2-c4-containers.png | Cliente, Shipment, Warehouse, Dispatch y datos privados. |
| UML Sequence | assets/images/chapter4/iteration2-shipment-sequence.png | Registro, recepción, preparación, actualización de envío y publicación de disponibilidad. |


![C4 Containers — Iteración 2](assets/images/chapter4/iteration2-c4-containers.png)

![UML Sequence — Iteración 2](assets/images/chapter4/iteration2-shipment-sequence.png)

| ID | Decisión documentada | Justificación |
| --- | --- | --- |
| DD11 | Mantener Shipment separado de Warehouse | El envío y las operaciones físicas poseen reglas diferentes. |
| DD12 | Separar clientes de usuarios de acceso | Una cuenta no sustituye la ficha del cliente ni su relación comercial. |
| DD13 | Asignar dueño explícito a cada estado y evento | Warehouse informa preparación; Shipment confirma disponibilidad. |
| DD14 | Evitar FK entre servicios | Las referencias se validan mediante contratos y eventos. |
| DD15 | Deduplicar recepción y preparación | Los reintentos no modifican dos veces las cantidades. |
| DD16 | Conservar el flujo sin almacén cuando corresponda | El diseño soporta transporte directo sin registrar movimientos inexistentes. |

<div style="page-break-after: always;"></div>

#### 4.3.2.7. Analysis of Current Design and Review Iteration Goal (Kanban Board)

El diseño se revisará con los criterios siguientes. Los resultados de revisión, responsables y evidencias se completarán cuando el equipo valide las vistas y decisiones. La definición escrita es un avance de diseño y debe distinguirse de la implementación y sus pruebas.

| Aspecto | Criterio de revisión | Estado |
| --- | --- | --- |
| Estados | Solo el propietario cambia el estado de su agregado. | Pendiente revisión y evidencia |
| Cantidades | Recepción y preparación respetan las cantidades y unidades. | Pendiente revisión y evidencia |
| Eventos | Se distinguen CargoPrepared y ShipmentReadyForDispatch. | Pendiente revisión y evidencia |
| Reintentos | Una solicitud repetida conserva un solo efecto. | Pendiente revisión y evidencia |
| Acceso | Cliente y personal consultan únicamente datos autorizados. | Pendiente revisión y evidencia |

El tablero de esta iteración seguirá ADB10–ADB16 con columnas Por hacer, En proceso, En revisión y Terminado. El estado de cada tarjeta se actualizará con el avance real; una tarea de diseño se cierra con modelo y revisión y una tarea de software con la Definition of Done.

![Kanban — Iteración 2](assets/images/chapter4/iteration2-kanban.png)

[Tablero de Iteración 2](https://trello.com/invite/b/6ac84e48b10b83160de2d45e/ATTI6f6e2e7b29b94f97f7810c8e1176bec35BBCC523/tracktruck-iteracion-2-shipment-warehouse-y-dispatch)


<div style="page-break-after: always;"></div>

### 4.3.3. Iteration 3: Intelligent Dispatch Planning and Resource Assignment

Refinar la planificación con datos de personal, jornada, mantenimiento, envío y rutas; incorporar la IA dentro de Dispatch Planning y conservar aprobación humana y control obligatorio de elegibilidad.

#### 4.3.3.1. Architectural Design Backlog 3

| ID | Trabajo de diseño | Drivers relacionados | Prioridad |
| --- | --- | --- | --- |
| ADB17 | Definir entradas del envío, recursos, rutas y su vigencia | PUS04–PUS06; AC06 | Alta |
| ADB18 | Definir reglas de elegibilidad del conductor y día laboral | US65; CON09 | Alta |
| ADB19 | Definir aptitud, capacidad, kilometraje y reservas del vehículo | US58–US59; US69 | Alta |
| ADB20 | Integrar Workforce, Time & Attendance y Compliance | US60–US65; CON09 | Alta |
| ADB21 | Integrar restricciones y proyección de kilometraje de Maintenance | US58–US59 | Alta |
| ADB22 | Definir contrato del adaptador de rutas y errores | US09; QAS04 | Alta |
| ADB23 | Definir modelo, datos, evaluación y motor de recomendación de IA | US66; QAS06 | Alta |
| ADB24 | Definir Strategy básica y respuesta ante falla o datos insuficientes | US68; QAS05 | Alta |
| ADB25 | Definir aprobación, reservas, versiones y revisión excepcional | US67; US69–US70; QAS07 | Alta |

#### 4.3.3.2. Establish Iteration Goal by Selecting Drivers

Obtener alternativas válidas de conductor, vehículo y ruta, evaluar su utilidad mediante IA y registrar una aprobación que conserve restricciones, procedencia y reservas de recursos.

| Tipo | Drivers seleccionados |
| --- | --- |
| Funcionalidad | PUS04–PUS06; US58–US70. |
| Calidad prioritaria | QAS03–QAS05: seguridad, interoperabilidad y disponibilidad. |
| IA e integridad | QAS06–QAS07: evaluación, explicación y reservas. |
| Restricciones | CON08–CON09: IA interna y reglas laborales del caso. |
| Preocupaciones | AC01, AC06–AC08: fallas, datos antiguos, concurrencia y datos de entrenamiento. |

<div style="page-break-after: always;"></div>

#### 4.3.3.3. Choose One or More Elements of the System to Refine

- Dispatch Planning: planes, alternativas, recomendaciones, reservas y aprobación.
- Fleet Management: identidad y estado administrativo de los recursos.
- Maintenance Management: kilometraje, condición y restricciones del vehículo.
- Workforce Management: disponibilidad laboral del empleado.
- Time & Attendance: intervalos trabajados, descansos y horas adicionales.
- Driver Safety & Compliance: política y resultado de elegibilidad.
- Shipment Management y Warehouse Operations: prioridad, carga y disponibilidad para despacho.
- Adaptador de mapas/rutas y Planning Recommendation Engine: alternativas geográficas y predicción/recomendación.
- Trip Execution: registra el viaje con referencia al plan aprobado.

#### 4.3.3.4. Choose One or More Design Concepts That Satisfy the Selected Drivers

| Concepto | Aplicación |
| --- | --- |
| Filtros determinísticos | Aplicar reglas obligatorias antes del modelo y nuevamente antes de aprobar. |
| Strategy | Usar una interfaz para recomendación asistida y modo básico. |
| Modelo supervisado evaluado | Proponer ML.NET para estimar duración o demora y apoyar comparación de alternativas. |
| Snapshots versionados | Conservar datos, reglas y modelo utilizados en cada evaluación. |
| Reserva transaccional | Evitar intervalos incompatibles dentro de Dispatch Planning. |
| Adapter / ACL | Separar contratos de Compliance, Maintenance y rutas. |
| Timeout, Circuit Breaker y fallback | Controlar fallas sin aprobar con datos críticos ausentes. |

<div style="page-break-after: always;"></div>

#### 4.3.3.5. Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

| Elemento | Responsabilidad | Interfaz o integración |
| --- | --- | --- |
| DispatchPlanningService | Coordinar entradas, filtros, reservas y aprobación | POST /dispatch/plans, /recommendations y /{id}/approval |
| Fleet / Workforce | Proporcionar ficha operativa y disponibilidad laboral | Consultas autorizadas por referencia y ventana temporal |
| TimeAttendanceService | Proporcionar horas ordinarias, adicionales y descansos | Consulta por empleado, fecha laboral e intervalo |
| DriverComplianceService | Evaluar política y devolver motivos y vigencia | POST /compliance/eligibility-evaluations |
| MaintenanceService | Evaluar aptitud técnica y kilometraje proyectado | Consulta de restricciones y mantenimiento |
| RouteProviderAdapter | Obtener alternativas, duración y distancia | Contrato externo transformado a RouteAlternative |
| PlanningRecommendationEngine | Estimar y comparar alternativas ya elegibles | IPlanningRecommendationEngine en Application; implementación de IA en Infrastructure |
| BasicPlanningStrategy | Mantener comparación básica con las mismas restricciones | Strategy identificada como BASIC |
| TripExecutionService | Registrar viaje basado en plan aprobado | CreateTrip validado e idempotente |

Dispatch obtiene las fuentes necesarias, verifica su vigencia y pide elegibilidad y aptitud. Filtra candidatos inválidos, obtiene alternativas de ruta y evalúa las válidas. Presenta criterios y modo de recomendación. Al aprobar, vuelve a validar y confirma reservas en su almacenamiento; el registro del viaje utiliza el plan aprobado.

| Evento | Productor | Contenido/efecto |
| --- | --- | --- |
| DriverEligibilityChanged | Driver Safety & Compliance | Cambio en elegibilidad y motivos. |
| VehicleMaintenanceRequired | Maintenance Management | Restricción o mantenimiento requerido. |
| DispatchPlanned | Dispatch Planning | Propuesta y revisión del plan. |
| DispatchPlanApproved | Dispatch Planning | Alternativa, recursos, intervalo y aprobación. |
| TripReplanningRequested | Trip Execution | Solicitud de revisión justificada, conservando el origen. |

<div style="page-break-after: always;"></div>


##### Diseño del componente IA y de las reglas operativas

1. **Recopilar datos vigentes.** Envío, prioridad, capacidad y peso de carga, recursos disponibles, intervalos laborales, horas acumuladas, descansos, restricciones técnicas, kilometraje y alternativas de ruta. Cada evaluación conserva referencias y fecha de los datos utilizados.
2. **Aplicar restricciones.** Compliance considera horas ya trabajadas —ordinarias y adicionales— y duración prevista de las asignaciones del día. La jornada ordinaria de 8 h y límite total de 14 h son parámetros del caso; no se reinician al comenzar otro viaje. Descansos y reservas se revisan por intervalo. Maintenance valida restricciones críticas y el kilometraje previsto respecto del próximo mantenimiento.
3. **Evaluar alternativas con el modelo.** Se propone un modelo supervisado de estimación de duración o demora en ML.NET. Las entradas disponibles pueden incluir distancia, duración del proveedor, franja horaria y registros históricos comparables; la etiqueta corresponde al resultado observado del transporte. El motor utiliza esa estimación para comparar alternativas elegibles junto con prioridad, carga laboral y margen de mantenimiento.
4. **Representar riesgo operacional.** La relación con fatiga se expresa mediante horas acumuladas, descansos y declaración o restricciones registradas del conductor. El kilometraje y las restricciones técnicas provienen de Maintenance. Estos criterios tienen reglas explícitas; una comprobación por umbral no se contabiliza por sí sola como un modelo de IA.
5. **Evaluar y versionar.** Se conserva origen, período, variables y versión del dataset; la evaluación utiliza viajes separados de los usados para entrenamiento y evita incluir información del resultado dentro de las entradas. Para duración se registra MAE en minutos y se compara con una estimación básica. Dataset, modelo, métricas y commit quedan pendientes hasta la implementación.
6. **Mostrar y aprobar.** La app presenta recursos, ruta, resultado estimado, criterios relevantes y modo utilizado. El responsable confirma la propuesta; Dispatch revalida fuentes obligatorias y reservas y registra la decisión y la versión del modelo.
7. **Continuar en modo básico cuando corresponda.** El fallo del modelo activa otra Strategy, conservando todas las restricciones. Si faltan datos necesarios para comprobar jornada, aptitud o duración del servicio, se informa que el plan no puede aprobarse.

Los datos sintéticos sirven para probar contratos y flujo del componente; una evaluación con ellos deberá identificarse y no se usará para atribuir eficacia operacional a datos reales. El componente de IA se considerará implementado cuando exista el modelo o integración real, su evaluación y su consumo desde Dispatch Planning; una interfaz vacía o selección por reglas deja esa parte pendiente.

<div style="page-break-after: always;"></div>

#### 4.3.3.6. Sketch Views (C4 & UML) and Record Design Decisions

| Vista | Archivo previsto | Contenido a revisar |
| --- | --- | --- |
| C4 Components / Containers | assets/images/chapter4/iteration3-c4-containers.png | Dispatch, motor IA interno, fuentes de elegibilidad, rutas y datos. |
| UML Sequence | assets/images/chapter4/iteration3-dispatch-sequence.png | Consultas, filtro, modelo, propuesta, revalidación, reserva y aprobación. |


![C4 Components / Containers — Iteración 3](assets/images/chapter4/iteration3-c4-containers.png)

![UML Sequence — Iteración 3](assets/images/chapter4/iteration3-dispatch-sequence.png)

<div style="page-break-after: always;"></div>

| ID | Decisión documentada | Justificación |
| --- | --- | --- |
| DD17 | Mantener la coordinación en Dispatch Planning | Las fuentes conservan sus datos y el plan centraliza la decisión. |
| DD18 | Evaluar restricciones antes y después de recomendar | Los cambios de datos no deben convertir una propuesta antigua en asignación válida. |
| DD19 | Mantener la IA como componente de Dispatch | Su responsabilidad es apoyar la planificación, dentro de ese contexto. |
| DD20 | Obtener rutas mediante un adaptador | La planificación mantiene modelos propios. |
| DD21 | Aplicar Strategy básica ante falla de IA | La continuidad respeta las mismas restricciones y muestra el modo. |
| DD22 | Separar reglas y predicción del modelo | Facilita pruebas de elegibilidad y evaluación de utilidad por separado. |
| DD23 | Registrar versión, entradas, criterios y aprobación | Permite reconstruir por qué se eligió una alternativa. |
| DD24 | Confirmar reservas antes del viaje | Evita asignaciones superpuestas y permite liberar recursos ante cancelación. |
| DD25 | Conservar revisiones para sustituciones justificadas | Mantiene historial de conductor, vehículo y motivo de cambio. |

<div style="page-break-after: always;"></div>

#### 4.3.3.7. Analysis of Current Design and Review Iteration Goal (Kanban Board)

El diseño se revisará con los criterios siguientes. Los resultados de revisión, responsables y evidencias se completarán cuando el equipo valide las vistas y decisiones. La definición escrita es un avance de diseño y debe distinguirse de la implementación y sus pruebas.

| Aspecto | Criterio de revisión | Estado |
| --- | --- | --- |
| Jornada | Incluye horas normales y adicionales acumuladas del día y duración planificada. | Pendiente revisión y evidencia |
| Descanso | Usa intervalos y política vigente; no asume elegibilidad si faltan datos. | Pendiente revisión y evidencia |
| Mantenimiento | Revisa restricciones y kilometraje previsto del servicio. | Pendiente revisión y evidencia |
| IA | El modelo y su conjunto de evaluación están identificados y comparados con baseline. | Pendiente revisión y evidencia |
| Aprobación | El responsable confirma una alternativa válida con reservas compatibles. | Pendiente revisión y evidencia |
| Fallback | El modo básico está identificado y no omite validaciones. | Pendiente revisión y evidencia |



![Kanban — Iteración 3](assets/images/chapter4/iteration3-kanban.png)

**Tablero Trello:** [TrackTruck – Iteración 3](https://trello.com/invite/b/6ac85027fdd2ae7e47cb9609/ATTI1f9364609742d0282f64597493c0d70a633AD43E/tracktruck-iteracion-3-planificacion-inteligente-de-despachos)

<div style="page-break-after: always;"></div>

### 4.3.4. Iteration 4: Trip Execution, Tracking and Delivery

Refinar ejecución de viaje, posicionamiento, paradas, incidencias y entrega, incluyendo integración móvil, sincronización y cambios excepcionales de asignación.

#### 4.3.4.1. Architectural Design Backlog 4

| ID | Trabajo de diseño | Drivers relacionados | Prioridad |
| --- | --- | --- | --- |
| ADB26 | Definir estados de Trip y validaciones al iniciar y terminar | US10; US27–US29; US71 | Alta |
| ADB27 | Definir ingestión y fecha de última ubicación conocida | US14–US15; US32; QAS02 | Alta |
| ADB28 | Definir parada por inmovilidad y actualización de motivo | US16; US34; US73 | Alta |
| ADB29 | Definir reporte, atención y resolución de incidencia | US18–US19; US35–US37 | Alta |
| ADB30 | Definir deduplicación y sincronización móvil de reportes | US72; QAS08 | Media |
| ADB31 | Definir TripStarted/TripCompleted y activación/cierre de Tracking | QAS04; AC04 | Alta |
| ADB32 | Definir evidencia y resultados de entrega | US74–US75 | Alta |
| ADB33 | Definir interrupción y sustitución autorizada de recursos | US70; AC06 | Media |
| ADB34 | Definir eventos y proyección del historial de la operación | US79; QAS09 | Alta |

#### 4.3.4.2. Establish Iteration Goal by Selecting Drivers

Controlar el recorrido y sus excepciones y registrar un resultado de entrega comprobable, conservando el estado real de viaje y envío y la procedencia temporal del seguimiento.

| Tipo | Drivers seleccionados |
| --- | --- |
| Funcionalidad | PUS07–PUS10; ejecución, seguimiento, incidencia y entrega. |
| Calidad prioritaria | QAS01–QAS04: continuidad, ingestión, acceso y contratos. |
| Calidad complementaria | QAS07–QAS09: deduplicación, app móvil e historial. |
| Restricciones | CON02–CON03, CON06 y CON11: móvil, pruebas, propiedad y permisos. |
| Preocupaciones | AC04, AC09 y AC10: orden de reportes, Android y cierre diferenciado. |

<div style="page-break-after: always;"></div>

#### 4.3.4.3. Choose One or More Elements of the System to Refine

- Trip Execution: estados, tiempos y cambios autorizados.
- Tracking & Geolocation: stream de posiciones, última posición y paradas.
- Incident Management: incidencias y acciones de resolución.
- Delivery Management: cantidades recibidas, evidencia y excepciones.
- Shipment Management: estado consolidado actualizado a partir de resultados.
- Dispatch Planning: reservas y revisiones autorizadas.
- App Android: pantallas por rol, captura autorizada y reportes pendientes.
- Operational History: trazabilidad del viaje y resultados.

#### 4.3.4.4. Choose One or More Design Concepts That Satisfy the Selected Drivers

| Concepto | Aplicación |
| --- | --- |
| Máquina de estados | SCHEDULED, IN_PROGRESS, COMPLETED y CANCELLED en Trip. |
| Outbox y consumidores idempotentes | Comunicar inicio, cierre e incidencias con recuperación. |
| Fecha de captura y reportId | Deduplicar y ordenar sin convertir una posición antigua en actual. |
| Persistencia local y reintento autorizado | Mantener reportes pendientes según condiciones de Android. |
| Separación de agregados | El viaje y la entrega del envío conservan estados propios. |
| Snapshot y revisión de asignación | Guardar recursos y motivos de sustitución sin borrar la historia. |

<div style="page-break-after: always;"></div>

#### 4.3.4.5. Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

| Elemento | Responsabilidad | Interfaz o integración |
| --- | --- | --- |
| TripExecutionService | Validar inicio, ejecución y cierre del recorrido | POST /trips/{id}/start, /completion y /cancellation |
| TrackingService | Procesar posición, parada y última ubicación | POST /tracking/positions; GET /tracking/trips/{tripId} |
| IncidentService | Registrar incidencia, acciones y resultado | POST/GET /incidents |
| DeliveryService | Confirmar entrega total, parcial o fallida | POST /deliveries; referencias de evidencia |
| ShipmentService | Actualizar estado del envío | Consumo de DeliveryConfirmed y DeliveryExceptionReported |
| App Android | Consultar viaje, mapa, incidencias y entrega autorizada | API y repositorio local de reportes |
| OperationalHistoryService | Consultar los hechos relacionados | Consumo de eventos con origen y correlación |

StartTrip valida estado, usuario y restricciones vigentes y publica TripStarted. Tracking abre el seguimiento y conserva los reportes válidos. CompleteTrip registra término del recorrido y publica TripCompleted. Delivery registra por separado el resultado de cada envío y publica su confirmación o excepción. Shipment actualiza su estado y los consumidores completan el historial.

| Evento | Productor | Contenido/efecto |
| --- | --- | --- |
| TripStarted | Trip Execution | TripId, recursos, plan y momento de inicio. |
| VehicleLocationUpdated | Tracking & Geolocation | Referencia del viaje, posición y momento de captura. |
| StopDetected | Tracking & Geolocation | Parada confirmada, inicio y ubicación. |
| IncidentReported | Incident Management | Incidencia, tipo, viaje y fecha. |
| TripCompleted | Trip Execution | Finalización del recorrido. |
| DeliveryConfirmed | Delivery Management | Envío, cantidades y resultado de entrega. |
| DeliveryExceptionReported | Delivery Management | Entrega parcial o fallida con motivo. |

<div style="page-break-after: always;"></div>

#### 4.3.4.6. Sketch Views (C4 & UML) and Record Design Decisions

| Vista | Archivo previsto | Contenido a revisar |
| --- | --- | --- |
| C4 Containers | assets/images/chapter4/iteration4-c4-containers.png | App, Trip, Tracking, Incident, Delivery, Shipment y persistencia privada. |
| UML Sequence | assets/images/chapter4/iteration4-tracking-sequence.png | Inicio, posición, incidencia, finalización y entrega, incluyendo reintentos. |


![C4 Containers — Iteración 4](assets/images/chapter4/iteration4-c4-containers.png)

![UML Sequence — Iteración 4](assets/images/chapter4/iteration4-tracking-sequence.png)

<div style="page-break-after: always;"></div>

| ID | Decisión documentada | Justificación |
| --- | --- | --- |
| DD26 | Separar Trip de Tracking | Estados de viaje y procesamiento de telemetría requieren responsabilidades distintas. |
| DD27 | Comunicar inicio y cierre con eventos | Tracking y otros consumidores actualizan sus modelos propios. |
| DD28 | Deduplicar por reportId y ordenar por recordedAt | Un reintento o reporte antiguo no reemplaza la posición más reciente. |
| DD29 | Conservar coordenadas sin depender de la visualización del mapa | La persistencia continúa ante falla del proveedor. |
| DD30 | Mantener Incident como contexto propietario | Registro y resolución de la excepción son independientes del posicionamiento. |
| DD31 | Registrar sustituciones como revisiones auditadas | El historial conserva los recursos anteriores y su intervalo. |
| DD32 | Persistir reportes pendientes en la app | La pérdida de red no elimina muestras ya capturadas y autorizadas. |
| DD33 | Separar resultado de entrega de cierre del viaje | Un recorrido finalizado puede incluir un envío pendiente o una entrega fallida. |
| DD34 | Mantener evidencia y correlación para el historial | Permite reconstruir el recorrido y resultado del servicio. |

<div style="page-break-after: always;"></div>

#### 4.3.4.7. Analysis of Current Design and Review Iteration Goal (Kanban Board)

El diseño se revisará con los criterios siguientes. Los resultados de revisión, responsables y evidencias se completarán cuando el equipo valide las vistas y decisiones. La definición escrita es un avance de diseño y debe distinguirse de la implementación y sus pruebas.

| Aspecto | Criterio de revisión | Estado |
| --- | --- | --- |
| Estado | Las transiciones inválidas se rechazan y el resultado permanece consistente. | Pendiente revisión y evidencia |
| Posiciones | Las muestras válidas se conservan, deduplican y ordenan por fecha de captura. | Pendiente revisión y evidencia |
| Paradas | Inmovilidad se comprueba con muestras suficientes y umbral configurado. | Pendiente revisión y evidencia |
| Móvil | Pérdida de conexión y permisos producen estados visibles y pruebas en dispositivo. | Pendiente revisión y evidencia |
| Entrega | La confirmación y excepciones actualizan Shipment por contrato. | Pendiente revisión y evidencia |
| Historial | Se conservan cambios de recursos y hechos con correlación. | Pendiente revisión y evidencia |


![Kanban — Iteración 4](assets/images/chapter4/iteration4-kanban.png)

**Tablero Trello:** [TrackTruck – Iteración 4](https://trello.com/invite/b/6ac851ed986af29a616e9d68/ATTI3335c368a8c996bd1f7ac36a3f4afe5c251EDFB5/tracktruck-iteracion-4-seguimiento-de-viajes-y-entregas)

<div style="page-break-after: always;"></div>

### 4.3.5. Iteration 5: Billing, Operational History and Analytics

Refinar cotización, cobros y comprobantes del servicio, el historial consolidado y los indicadores, con contratos de proveedores y protección de operaciones sensibles.

#### 4.3.5.1. Architectural Design Backlog 5

| ID | Trabajo de diseño | Drivers relacionados | Prioridad |
| --- | --- | --- | --- |
| ADB35 | Definir cotización, cargo y condición de facturación | US76–US77 | Alta |
| ADB36 | Definir pago, confirmación y callback verificado | US78; QAS03 | Alta |
| ADB37 | Definir contrato y estado del comprobante electrónico | US77; QAS04 | Alta |
| ADB38 | Definir historial con identidad, origen y orden por agregado | US79; QAS09 | Alta |
| ADB39 | Definir eventos financieros y de la operación | AC04 | Alta |
| ADB40 | Definir indicadores, períodos, filtros y fecha de actualización | US80 | Media |
| ADB41 | Definir idempotencia y conciliación de respuestas inciertas | QAS07; AC01 | Alta |
| ADB42 | Definir protección y recuperación ante fallas de proveedores | QAS01; QAS03 | Alta |

#### 4.3.5.2. Establish Iteration Goal by Selecting Drivers

Relacionar el resultado del servicio con sus cargos y registros financieros, preservar el historial completo y ofrecer indicadores con definiciones y fuentes claras.

| Tipo | Drivers seleccionados |
| --- | --- |
| Funcionalidad | PUS10–PUS11; US76–US80. |
| Calidad prioritaria | QAS01, QAS03 y QAS04: recuperación, acceso y proveedores. |
| Integridad y trazabilidad | QAS07 y QAS09: duplicación y reconstrucción de hechos. |
| Restricciones | CON03, CON06 y CON11: pruebas, datos propios y sandbox explícito. |
| Preocupaciones | AC01, AC04, AC10 y AC12: fallas, orden, cierre y evidencia. |

<div style="page-break-after: always;"></div>

#### 4.3.5.3. Choose One or More Elements of the System to Refine

- Billing & Payments: cotización, cargo, documento, pago y conciliación.
- Delivery y Shipment: resultado y referencias del servicio facturable.
- Operational History: proyección cronológica con origen y secuencia.
- Reporting & Analytics: indicadores y modelos de lectura propios.
- Adaptadores de pago y facturación: solicitudes, callbacks y consulta de estado.
- Identity & Access: permisos para información financiera e histórica.

#### 4.3.5.4. Choose One or More Design Concepts That Satisfy the Selected Drivers

| Concepto | Aplicación |
| --- | --- |
| Adapter / ACL | Traducir solicitudes y resultados de proveedores sin acoplar el dominio. |
| Idempotencia y conciliación | Consultar resultado incierto antes de repetir un cobro o documento. |
| Outbox/Inbox | Propagar resultados persistidos y actualizar proyecciones una sola vez en efecto. |
| Modelos de lectura | Construir historial e indicadores sin joins a bases ajenas. |
| Autorización y correlación | Proteger las consultas y registrar quién ejecutó una operación sensible. |
| Retry acotado y Circuit Breaker | Reintentar fallas transitorias solamente cuando la operación sea segura. |

<div style="page-break-after: always;"></div>

#### 4.3.5.5. Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

| Elemento | Responsabilidad | Interfaz o integración |
| --- | --- | --- |
| BillingService | Cotizar, registrar cargos, documentos y pagos | POST /billing/quotes, /invoices y /payments |
| PaymentProviderAdapter | Verificar solicitudes, callbacks y estados inciertos | API/sandbox identificado y firma de callback según contrato |
| ElectronicBillingAdapter | Procesar solicitud y estado de boleta o factura | API/sandbox identificado y referencia del proveedor |
| OperationalHistoryService | Mantener hechos consultables por operación | Consumo idempotente y GET /history/operations/{id} |
| ReportingService | Calcular indicadores y consultas autorizadas | Modelos propios y GET /reports/operations |
| Delivery / Shipment | Comunicar resultado y datos del servicio | Eventos y consulta por contrato |

Billing registra precio, condiciones y cargo según el servicio. La entrega puede activar la condición de facturación cuando así lo establece el contrato. Pago y comprobante mantienen estados propios. Ante respuesta incierta, el adaptador consulta la referencia y conserva la misma clave de idempotencia. History y Reporting consumen hechos y muestran su fecha de actualización.

| Evento | Productor | Contenido/efecto |
| --- | --- | --- |
| InvoiceGenerated | Billing & Payments | Comprobante y estado confirmado por el proveedor. |
| PaymentRequested | Billing & Payments | Solicitud de pago identificada. |
| PaymentCompleted | Billing & Payments | Confirmación y referencia del pago. |
| PaymentFailed | Billing & Payments | Falla confirmada y motivo. |
| OperationalEventRecorded | Operational History, si se requiere | Confirmación de registro en la proyección; no sustituye el hecho origen. |

<div style="page-break-after: always;"></div>

#### 4.3.5.6. Sketch Views (C4 & UML) and Record Design Decisions

| Vista | Archivo previsto | Contenido a revisar |
| --- | --- | --- |
| C4 Containers | assets/images/chapter4/iteration5-c4-containers.png | Billing, proveedores, History, Reporting y modelos privados. |
| UML Sequence | assets/images/chapter4/iteration5-billing-sequence.png | Condición de cargo, documento, pago, callback y conciliación de reintento. |


![C4 Containers — Iteración 5](assets/images/chapter4/iteration5-c4-containers.png)

![UML Sequence — Iteración 5](assets/images/chapter4/iteration5-billing-sequence.png)

<div style="page-break-after: always;"></div>

| ID | Decisión documentada | Justificación |
| --- | --- | --- |
| DD35 | Separar fin de entrega y estado financiero | Su relación depende de condiciones del servicio y datos autorizados. |
| DD36 | Aislar proveedores en adaptadores | El dominio utiliza contratos propios de pago y comprobante. |
| DD37 | Mantener una clave en reintentos y conciliar estados inciertos | Se evita duplicar cargos o documentos. |
| DD38 | Usar reintentos acotados y Circuit Breaker | Se limita impacto de fallas temporales. |
| DD39 | Construir historial conservando origen y secuencia | Los hechos de servicios diferentes no se ordenan solo por llegada al broker. |
| DD40 | Mantener modelos de lectura de Reporting | Las consultas analíticas no acceden a bases transaccionales ajenas. |
| DD41 | Definir fórmula, período y antigüedad de indicadores | Los valores se interpretan de forma consistente. |
| DD42 | Identificar sandbox y entorno en la evidencia | Las pruebas de integración no se presentan como comprobantes o pagos de producción. |

<div style="page-break-after: always;"></div>

#### 4.3.5.7. Analysis of Current Design and Review Iteration Goal (Kanban Board)

El diseño se revisará con los criterios siguientes. Los resultados de revisión, responsables y evidencias se completarán cuando el equipo valide las vistas y decisiones. La definición escrita es un avance de diseño y debe distinguirse de la implementación y sus pruebas.

| Aspecto | Criterio de revisión | Estado |
| --- | --- | --- |
| Finanzas | Importes, monedas, referencias y estados son consistentes. | Pendiente revisión y evidencia |
| Proveedores | Callbacks y reintentos se validan por contrato. | Pendiente revisión y evidencia |
| Idempotencia | Respuesta incierta y mensaje repetido no duplican efectos. | Pendiente revisión y evidencia |
| Historia | Se conserva eventId, fuente, versión, instante y correlación. | Pendiente revisión y evidencia |
| Indicadores | Fórmula, período y actualización están documentados. | Pendiente revisión y evidencia |
| Evidencia | Entorno y alcance financiero probado están identificados. | Pendiente revisión y evidencia |

El tablero de esta iteración seguirá ADB35–ADB42 con columnas Por hacer, En proceso, En revisión y Terminado. El estado de cada tarjeta se actualizará con el avance real; una tarea de diseño se cierra con modelo y revisión y una tarea de software con la Definition of Done.

![Kanban — Iteración 5](assets/images/chapter4/iteration5-kanban.png)



**Tablero Trello:** [TrackTruck – Iteración 5](https://trello.com/invite/b/6ac8537744e9cde920dd169b/ATTI92be952d15cbe2a205313c3c7d3920c740483926/tracktruck-iteracion-5-facturacion-historial-y-reportes)

### Vista arquitectónica general de TrackTruck

La figura presenta la arquitectura general de TrackTruck. El detalle de los bounded contexts y sus relaciones se documenta en la Iteración 1.

![Arquitectura general](assets/images/chapter3/arquitectura-tracktruck-completa.png)

<div style="page-break-after: always;"></div>

# Capítulo V: Product Implementation, Validation & Deployment

## 5.1. Testing Suites & General Patterns
Las suites acompañarán la implementación de los servicios C# y la app móvil de TrackTruck. El plan de verificación cubre reglas del dominio, casos de uso, endpoints, persistencia, eventos, adaptadores, interfaz móvil y flujo integrado. Las pruebas se seleccionan según criterios de aceptación y riesgo del incremento.


Los apartados siguientes definen el trabajo requerido y los registros que se completarán. Cada evidencia incluirá versión de código, entorno, comando o procedimiento, casos ejecutados, resultado esperado y observado y defectos pendientes. La revisión de las vistas arquitectónicas se documenta en ADD; las evidencias de software se obtienen ejecutando los componentes implementados.

<div style="page-break-after: always;"></div>

### 5.1.1. Backend Application Core Testing Suite
#### Niveles y herramientas

| Nivel                | Alcance                                                                     | Herramienta o enfoque                                                                                                            | Evidencia                                             |
| -------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| Unitario del dominio | Value Objects, agregados, transiciones y reglas.                            | xUnit para C# y datos de prueba explícitos .                                                                                     | Casos y reporte del runner.                           |
| Casos de uso         | Commands/queries y resultados de validación.                                | xUnit y dobles de puertos para aislar la regla.                                                                                  | Resultado y dependencias sustituidas identificadas.   |
| Integración de API   | Autenticación, autorización, contrato HTTP y handlers.                      | WebApplicationFactory y Microsoft.AspNetCore.Mvc.Testing .                                                                       | Solicitud, respuesta y reporte automatizado.          |
| Persistencia         | Migraciones, índices, restricciones y concurrencia.                         | Motor relacional de prueba aislado y equivalente al proveedor efectivamente usado por cada servicio (PostgreSQL si se confirma). | Versión y configuración del motor y casos ejecutados. |
| Contratos y eventos  | Esquemas, errores, versiones, Outbox/Inbox y duplicación.                   | Pruebas de contrato, consumidores y broker de prueba.                                                                            | Eventos y efectos registrados.                        |
| Adaptadores          | Mapas, IA, pagos y comprobantes.                                            | Respuestas controladas y sandbox identificado.                                                                                   | Entradas, salidas y tratamiento de falla.             |
| App móvil            | ViewModel, estado, navegación, validación e interacción.                    | Pruebas locales Kotlin y pruebas de UI de Compose .                                                                              | Reportes y dispositivo/emulador utilizado.            |
| BDD                  | Comportamiento expresado en Given/When/Then y automatización de escenarios. | Gherkin y runner a registrar al implementarlo.                                                                                   | Feature, steps y resultado trazado a la historia.     |
| End-to-end           | App → API C# → datos y flujo entre servicios del incremento.                | Escenario reproducible en el entorno de revisión.                                                                                | Video/capturas y datos persistidos correlacionados.   |
| Atributos de calidad | QAS01–QAS09 aplicables al incremento.                                       | Carga, fallas controladas, acceso y concurrencia.                                                                                | Métricas y límites del ensayo.                        |

<div style="page-break-after: always;"></div>


#### 5.1.1.1. Core Entities Unit Tests

Las pruebas unitarias del backend de TrackTruck permiten verificar de forma aislada las reglas de negocio, validaciones y comportamientos definidos en sus entidades y agregados. Para su ejecución se utiliza xUnit en los componentes C# que cuentan con pruebas implementadas.

**Alert Unit Tests**

Las pruebas de alertas comprueban el registro y las reglas asociadas a las incidencias del transporte.

![Alert Unit Tests](assets/images/chapter5/tests/alert-unit-tests.png)

<div style="page-break-after: always;"></div>

**Expense Unit Tests**

Las pruebas de gastos verifican las operaciones y validaciones relacionadas con los importes registrados durante los viajes.

![Expense Unit Tests](assets/images/chapter5/tests/expense-unit-tests.png)

<div style="page-break-after: always;"></div>

**Ongoing Trip Unit Tests**

Las pruebas de viajes comprueban las reglas y los estados relacionados con la ejecución de viajes.

![Ongoing Trip Unit Tests](assets/images/chapter5/tests/ongoing-trip-unit-tests.png)

<div style="page-break-after: always;"></div>

**User Unit Tests**

Las pruebas de usuarios permiten validar las reglas de creación y los datos obligatorios de las cuentas.

![User Unit Tests](assets/images/chapter5/tests/user-unit-tests.png)



<div style="page-break-after: always;"></div>



#### 5.1.1.2. Core Integration Tests

Las pruebas de integración tienen como objetivo verificar que los distintos componentes del backend interactúen correctamente, incluyendo controladores, servicios, repositorios y bases de datos. Estas pruebas permiten evaluar el comportamiento de las operaciones principales del sistema y comprobar el manejo adecuado de solicitudes válidas e inválidas.

Para TrackTruck, se consideran escenarios relacionados con la gestión de viajes, usuarios y vehículos, tomando como referencia la organización de pruebas del backend desarrollado con ASP.NET Core y C#.

**Integration Test Base**

Se contempla una configuración compartida para preparar el entorno de pruebas, inicializar dependencias y ejecutar escenarios de integración de manera controlada. Esta estructura facilita la reutilización de configuraciones y el aislamiento de los casos.

**Trip Integration Tests**

Las pruebas de integración de viajes permiten comprobar las operaciones de registro, consulta y actualización, además del tratamiento de identificadores inexistentes.

| Prueba | Comportamiento esperado |
|---|---|
| `CreateTrip_WithValidData_ShouldSucceed` | Registrar correctamente un viaje con datos válidos. |
| `GetAllTrips_ShouldReturnMultipleTrips` | Recuperar los viajes registrados dentro del ámbito autorizado. |
| `UpdateTrip_ShouldSucceed` | Actualizar correctamente los datos permitidos de un viaje. |
| `GetTripById_WithInvalidId_ShouldReturnNull` | Comprobar el resultado definido para un identificador inexistente. |

![Trip Integration Tests](assets/images/chapter5/tests/trip-integration-tests.png)

**User Integration Tests**

Estas pruebas permiten comprobar la creación, consulta y actualización de usuarios, así como el tratamiento de registros inexistentes.

| Prueba | Comportamiento esperado |
|---|---|
| `CreateUser_WithValidData_ShouldSucceed` | Registrar un usuario con información válida. |
| `GetAllUsers_WithMultipleUsers_ShouldReturnAll` | Recuperar los usuarios que correspondan al ámbito autorizado. |
| `UpdateUser_WithValidData_ShouldSucceed` | Actualizar los datos permitidos de un usuario. |
| `GetUserById_WithInvalidId_ShouldReturnNull` | Comprobar el comportamiento frente a un identificador inexistente. |

**Vehicle Integration Tests**

Las pruebas de integración de vehículos verifican el registro, consulta y actualización de los vehículos utilizados en las operaciones logísticas. También contemplan consultas con identificadores inexistentes.

| Prueba | Comportamiento esperado |
|---|---|
| `CreateVehicle_WithValidData_ShouldSucceed` | Registrar un vehículo válido. |
| `GetAllVehicles_ShouldReturnMultipleVehicles` | Recuperar los vehículos registrados según los permisos del usuario. |
| `UpdateVehicle_ShouldSucceed` | Actualizar correctamente los datos permitidos de un vehículo. |
| `GetVehicleById_WithInvalidId_ShouldReturnNull` | Comprobar el tratamiento de un vehículo inexistente. |

![Vehicle Integration Tests](assets/images/chapter5/tests/vehicle-integration-tests.png)

**Resultados y evidencias**

Los escenarios descritos constituyen una referencia de pruebas de integración para los componentes correspondientes de TrackTruck. Los resultados efectivos deberán verificarse utilizando el código y el entorno de pruebas del proyecto, identificando las operaciones ejecutadas, las respuestas obtenidas y los posibles errores.

<div style="page-break-after: always;"></div>

#### 5.1.1.3. Core Behavior-Driven Development

Las pruebas basadas en comportamiento (Behavior-Driven Development, BDD) permiten verificar que las funcionalidades del sistema respondan a los requisitos del negocio y a los escenarios definidos para los usuarios.

Para TrackTruck se toma como referencia la utilización de Gherkin, que permite describir el comportamiento esperado mediante las estructuras Given (Dado), When (Cuando) y Then (Entonces). Estos escenarios facilitan la comprensión de los requisitos y la trazabilidad entre las historias de usuario y las pruebas funcionales.

La planificación de las pruebas BDD considera las principales operaciones de gestión logística, autenticación, seguimiento de viajes, administración de recursos y auditoría.

**Escenarios de prueba BDD**

| Área funcional | Escenarios considerados |
|---|---|
| Gestión de usuarios | Gestión de usuarios, registro de usuario y login. |
| Gestión de viajes | Registro de nuevo viaje, modificación de viaje y visualización de detalles. |
| Gestión de gastos | Registro de gastos y consulta de gastos de viaje. |
| Gestión de flota | Registro de conductor, registro de vehículo, visualización de conductores y vehículos. |
| Seguimiento y alertas | Alertas de viaje y visualización de viajes del empresario. |
| Portal del cliente | Visualización de viajes del cliente. |
| Auditoría | Auditoría de viajes y registro de cambios relevantes. |

**Evidencia de escenarios BDD**

Se consideran como ejemplos representativos los escenarios de registro de viajes, autenticación de usuarios y auditoría de operaciones. Su validación permite comprobar el comportamiento esperado de funcionalidades relacionadas con los procesos centrales de TrackTruck.

**Registro de nuevo viaje**

Este escenario verifica que un usuario autorizado pueda registrar un viaje con los datos requeridos, respetando las validaciones y condiciones definidas por el negocio.

![Escenario BDD de registro de viaje](assets/images/chapter5/tests/bdd-scenario-register-trip.png)

**Login**

Este escenario comprueba el comportamiento del acceso a la aplicación, incluyendo la validación de credenciales y el tratamiento de solicitudes de autenticación.

![Escenario BDD de autenticación](assets/images/chapter5/tests/bdd-scenario-login.png)

**Auditoría de viajes**

Este escenario considera la consulta del historial de cambios relevantes, permitiendo comprobar la trazabilidad de las operaciones realizadas sobre los viajes.

![Escenario BDD de auditoría](assets/images/chapter5/tests/bdd-scenario-trip-audit.png)

**Resultados y evidencias**

Los escenarios descritos permiten estructurar la validación funcional del sistema. Para acreditar su ejecución en TrackTruck se deberán incorporar los archivos Gherkin, las implementaciones de los pasos de prueba, el resultado del runner y las referencias al código correspondiente.

Las evidencias procedentes de proyectos de referencia se utilizarán únicamente como modelo documental y no como resultados ejecutados de TrackTruck.

<div style="page-break-after: always;"></div>


#### 5.1.1.4. Core System Tests

Las pruebas de sistema permiten evaluar el funcionamiento de TrackTruck desde la perspectiva del usuario, comprobando la interacción entre la aplicación móvil, sus interfaces y los servicios del backend.

Para la aplicación Android desarrollada con Kotlin y Jetpack Compose, se contempla la utilización de Compose UI Test para las pruebas instrumentadas de interfaz. Espresso podrá utilizarse cuando existan componentes Android Views. Estas pruebas se complementan con verificaciones de ViewModel, repositorios y servicios.

**Flujos funcionales considerados**

| Flujo TrackTruck | Trazabilidad | Comprobación de sistema |
|---|---|---|
| Inicio de sesión | US46–US47; TC01, TC24 | Validación de credenciales, permisos, sesión y respuestas del sistema. |
| Registro y consulta de viajes | US10, US13, US27–US28; TC11, TC26 | Registro, visualización de información y transiciones de estado. |
| Seguimiento de viajes | US14, US72; TC12, TC21 | Visualización de posiciones, estados y recuperación de conectividad. |
| Gestión de incidencias | US18–US19; TC13 | Registro y consulta de incidencias asociadas a viajes autorizados. |
| Confirmación de entregas | US74–US75; TC14 | Resultado de entrega, cantidades y evidencias correspondientes. |
| Auditoría de operaciones | US79; TC16, TC27 | Consulta del historial y trazabilidad de cambios. |

**Evidencia de registro de nuevo viaje**

Este escenario permite revisar el proceso de registro de viajes desde la interfaz móvil, considerando los campos requeridos, las validaciones y la respuesta presentada al usuario.

![Registro de nuevo viaje](assets/images/chapter5/tests/bdd-register-trip.png)

**Evidencia de inicio de sesión**

Este escenario contempla el acceso de usuarios mediante credenciales y la visualización de los estados correspondientes al proceso de autenticación.

![Inicio de sesión](assets/images/chapter5/tests/bdd-login.png)

**Evidencia de auditoría de viajes**

Este escenario considera la visualización de registros históricos y la trazabilidad de cambios asociados a las operaciones logísticas.

![Auditoría de viajes](assets/images/chapter5/tests/bdd-trip-audit.png)

**Resultados y validación**

Las pruebas de sistema deberán registrar la versión de la aplicación, dispositivo o emulador, versión de Android, entorno de ejecución y resultados obtenidos.

Cuando se utilicen servicios simulados, la evidencia deberá identificarse como prueba de interfaz. Para acreditar una prueba de extremo a extremo será necesario verificar la comunicación con el backend y la persistencia correspondiente.

También se contempla la revisión de navegación, adaptación a diferentes tamaños de pantalla y mensajes de error de la aplicación.

<div style="page-break-after: always;"></div>


#### 5.1.1.5. Static Testing & Verification

Las pruebas estáticas permiten evaluar la calidad, seguridad y mantenibilidad del código sin ejecutar la aplicación. En TrackTruck, estas verificaciones consideran el backend desarrollado con C#, la aplicación móvil Android con Kotlin y la landing page.

Se establecen criterios basados en Clean Code, Domain-Driven Design (DDD) y buenas prácticas de desarrollo para mantener un código organizado, legible y consistente.

**Criterios de verificación**

| Área | Criterio |
|---|---|
| Backend C# | Convenciones de nombres, separación de responsabilidades, validaciones y manejo de errores. |
| Aplicación Android | Arquitectura MVVM, buenas prácticas de Kotlin y revisión con Android Lint. |
| Landing Page | HTML semántico, estilos consistentes y diseño responsive. |
| Seguridad | Validación de entradas, protección de credenciales y revisión de dependencias. |
| Revisión de código | Uso de Pull Requests para revisar los cambios antes de integrarlos. |

Estas verificaciones se aplicarán durante el desarrollo y las revisiones de código, complementando las pruebas unitarias, de integración y de sistema.

<div style="page-break-after: always;"></div>


### 5.1.2. Pattern Based Backend Application(s)
Los servicios C# se construirán con los patrones y dependencias definidos en el capítulo IV. El informe conservará evidencia de su realización en clases, configuración y pruebas.


| Elemento                  | Realización requerida                                      | Evidencia de implementación                         |
| ------------------------- | ---------------------------------------------------------- | --------------------------------------------------- |
| Domain                    | Agregados, entidades y Value Objects con invariantes.      | Código y pruebas de dominio.                        |
| Application               | Commands, queries, handlers y puertos.                     | Caso de uso trazado a una US y pruebas del handler. |
| Infrastructure            | Repositorios EF Core, migraciones y adaptadores.           | Implementación del puerto y prueba pertinente.      |
| API                       | Endpoints, contratos, autorización y errores.              | OpenAPI y prueba HTTP sobre la API.                 |
| CQRS                      | Separación de operaciones de cambio y consulta.            | Clases de Application y autorización de consultas.  |
| Eventos                   | Outbox local, publicación, envelope e Inbox/deduplicación. | Falla/reintento y efecto único comprobado.          |
| Strategy de planificación | Motor IA y modo básico detrás de la misma interfaz.        | Resultado de modelo, versión y caso de fallback.    |
| App móvil                 | Compose, ViewModel, casos de uso y repositorio de datos.   | Pantalla conectada y prueba de estado/interacción.  |


****Organización propuesta de un servicio:****


```text

src/DispatchPlanning/

  DispatchPlanning.Domain/

  DispatchPlanning.Application/

    Commands/

    Queries/

    Ports/

  DispatchPlanning.Infrastructure/

    Persistence/

    Integrations/

    Recommendations/

  DispatchPlanning.Api/

tests/

  DispatchPlanning.Domain.Tests/

  DispatchPlanning.Application.Tests/

  DispatchPlanning.IntegrationTests/

```


La organización se repetirá cuando resulte útil para cada servicio. La app se organizará por funcionalidades, con presentation, domain y data y componentes compartidos de UI. La estructura elegida deberá facilitar entender el caso de uso sin incorporar capas o abstracciones sin función concreta.



![Pattern Based Backend Application ](assets/images/chapter5/pattern-based-backend-architecture.png)

<div style="page-break-after: always;"></div>


### 5.1.3. Pattern Based Custom Software Library

Para TrackTruck se propone desarrollar **TrackTruck.BuildingBlocks**, una biblioteca reutilizable en C# que permita compartir componentes técnicos entre los microservicios, evitando la duplicación de código y facilitando su mantenimiento.

La biblioteca seguirá principios de Clean Architecture y contará con componentes comunes para el manejo de eventos, validaciones y trazabilidad.

| Componente | Función |
|---|---|
| IntegrationEventEnvelope | Estandarizar los eventos de integración. |
| CorrelationContext | Identificar y relacionar operaciones. |
| PagedResult | Estandarizar resultados paginados. |
| Idempotency | Evitar efectos duplicados en operaciones repetidas. |

Las reglas de negocio permanecerán dentro de sus respectivos bounded contexts. La implementación y las pruebas de esta biblioteca se documentarán cuando estén disponibles.



<div style="page-break-after: always;"></div>

### 5.1.4. Framework Pattern Driven Refactoring Report

Se plantean los siguientes refinamientos para mantener la separación de responsabilidades del backend C# y la aplicación móvil de TrackTruck.

| Refinamiento previsto | Patrón o principio |
|---|---|
| Separar planificación, jornada y elegibilidad en sus contextos responsables. | DDD y responsabilidad única. |
| Ubicar commands y queries en Application, conservando las reglas en Domain. | CQRS y Clean Architecture. |
| Acceder a proveedores y otros servicios mediante interfaces y adaptadores. | Adapter y ACL. |
| Separar las restricciones obligatorias de las recomendaciones de IA. | Strategy. |
| Gestionar red y estado fuera de los Composables. | Repository y MVVM. |
| Evitar efectos duplicados al procesar reintentos y eventos. | Idempotencia y Outbox/Inbox. |


![Evidencia de refactorización](assets/images/chapter5/framework-pattern-refactoring.png)

<div style="page-break-after: always;"></div>

## 5.2. Software Configuration Management
La configuración debe permitir reproducir el incremento de backend C# y app móvil, identificar sus fuentes y relacionar cada entrega con código y pruebas. Se describen decisiones de trabajo y campos que se completarán con la configuración real del equipo.



### 5.2.1. Software Development Environment Configuration

El entorno de desarrollo de TrackTruck contempla herramientas para la implementación del backend, la aplicación móvil, las pruebas y la gestión del código fuente. Se busca mantener una configuración organizada y reproducible entre los integrantes del equipo.

| Área | Tecnologías y herramientas |
|---|---|
| Backend | C#, ASP.NET Core y Entity Framework Core. |
| Base de datos | Motor relacional por confirmar según el repositorio. |
| Aplicación móvil | Android Studio, Kotlin, Jetpack Compose y Material 3. |
| Pruebas | xUnit para backend y Compose UI Test para Android. |
| Integración y API | REST, JSON y OpenAPI. |
| Arquitectura | DDD, Clean Architecture, CQRS y bounded contexts. |
| Control de versiones | Git y GitHub. |
| Gestión y diseño | Trello, Structurizr y PlantUML. |
| Documentación | Markdown y README. |

Las versiones del SDK, dependencias y herramientas utilizadas se registrarán de acuerdo con la configuración real de los repositorios.

**Entorno de desarrollo del backend**

![Configuración del backend](assets/images/chapter5/framework-pattern-refactoring.png)

**Entorno de desarrollo de la aplicación Android**

![Configuración de Android Studio](assets/images/chapter5/android-development-environment.png)

<div style="page-break-after: always;"></div>



### 5.2.2. Source Code Management

TrackTruck utiliza Git y GitHub para el control de versiones y la gestión colaborativa del código fuente. Los repositorios permiten organizar el backend, la aplicación móvil, la landing page y la documentación del proyecto.

**Repositorios del proyecto**

| Repositorio | Descripción | Enlace |
|---|---|---|
| Report | Informe, documentación y diagramas arquitectónicos. | [TrackTruck Report](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/tree/feature/dazai) |
| Backend | Servicios desarrollados con C# y ASP.NET Core. | [Backend](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform) |
| Mobile App | Aplicación Android desarrollada con Kotlin y Jetpack Compose. | [App Mobile](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile) |
| Landing Page | Página informativa de TrackTruck. | [LandingPage](https://github.com/1ASI0657-2620-15987-G4/tracktruck-website) |

**Organización GitHub:** [TrackTruck](https://github.com/1ASI0657-2620-15987-G4)

**GitFlow**

Se establece GitFlow como estrategia de organización de ramas para separar el desarrollo de funcionalidades, la integración y las versiones estables.

| Rama | Propósito |
|---|---|
| `main` | Versiones estables del proyecto. |
| `develop` | Integración de funcionalidades desarrolladas. |
| `feature/*` | Desarrollo de nuevas funcionalidades. |
| `release/*` | Preparación de versiones. |
| `hotfix/*` | Corrección de errores críticos. |

**Semantic Versioning**

Se utilizará el formato `MAJOR.MINOR.PATCH` para identificar las versiones del software, diferenciando cambios incompatibles, nuevas funcionalidades y correcciones.

**Conventional Commits**

Los commits seguirán una estructura uniforme para identificar el tipo y alcance de los cambios.

```text
feat(trip): add trip creation
fix(tracking): prevent duplicate positions
test(fleet): add vehicle unit tests
docs(report): update architecture documentation
```

Los cambios se integrarán mediante Pull Requests y revisiones de código. Las ramas y versiones utilizadas deberán corresponder a la configuración real de los repositorios.

<div style="page-break-after: always;"></div>

### 5.2.3. Source Code Style Guide & Conventions

TrackTruck establece convenciones de codificación para mantener un código legible, organizado y consistente entre los integrantes del equipo. Estas prácticas se basan en Clean Code, Domain-Driven Design (DDD) y los patrones arquitectónicos definidos para cada componente.

#### 5.2.3.1. Backend — .NET y C#

El backend utiliza convenciones de C# y una organización por capas para separar la lógica del dominio, los casos de uso y la infraestructura.

| Elemento | Convención |
|---|---|
| Clases y métodos | PascalCase: `TripService`, `CreateTrip`. |
| Interfaces | Prefijo `I`: `ITripRepository`. |
| Variables y parámetros | camelCase: `tripId`, `driverId`. |
| Campos privados | `_camelCase`: `_tripRepository`. |
| Arquitectura | Separación en Domain, Application, Infrastructure y API. |
| Código | Nombres descriptivos, validaciones y manejo adecuado de excepciones. |

Los servicios mantendrán las reglas de negocio dentro de sus bounded contexts, evitando dependencias directas entre los modelos de persistencia de diferentes servicios.

#### 5.2.3.2. Mobile Application — Kotlin y Jetpack Compose

La aplicación móvil utiliza Kotlin y Jetpack Compose, siguiendo el patrón MVVM para separar la interfaz de usuario y la gestión del estado.

| Elemento | Convención |
|---|---|
| Clases | PascalCase: `TripViewModel`. |
| Funciones y variables | camelCase: `loadTrips`, `isLoading`. |
| Composables | PascalCase: `TripScreen`. |
| Constantes | UPPER_SNAKE_CASE: `MAX_RETRY_COUNT`. |
| Arquitectura | MVVM y separación de responsabilidades. |
| Asincronía | Coroutines y Flow para operaciones asíncronas. |
| Interfaz | Material 3, componentes reutilizables y estados de carga y error. |

La aplicación mantendrá una estructura organizada por funcionalidades y accederá a los servicios del backend mediante contratos HTTP.

<div style="page-break-after: always;"></div>

#### 5.2.3.3. Landing Page — HTML, CSS y JavaScript

La landing page seguirá convenciones de desarrollo web orientadas a la claridad, mantenibilidad y accesibilidad.

| Elemento | Convención |
|---|---|
| HTML | Uso de etiquetas semánticas y estructura organizada. |
| CSS | Clases descriptivas, estilos reutilizables y variables de diseño. |
| JavaScript | Funciones organizadas y separación de responsabilidades. |
| Responsive | Adaptación a dispositivos móviles y de escritorio. |
| Accesibilidad | Textos alternativos, contraste y navegación comprensible. |

El diseño mantendrá la identidad visual definida para TrackTruck y conservará consistencia entre las distintas secciones de la página.

#### 5.2.3.4. Tests, Contracts & Code Review

Las pruebas y los contratos seguirán convenciones que faciliten su comprensión, ejecución y mantenimiento.

| Elemento | Convención |
|---|---|
| Pruebas C# | Nombres `Method_Scenario_ExpectedOutcome` y patrón Arrange-Act-Assert. |
| Pruebas Android | Pruebas locales e instrumentadas organizadas por funcionalidad. |
| BDD | Escenarios Given, When y Then. |
| API REST | JSON, códigos HTTP y contratos documentados. |
| Code Review | Revisión de cambios mediante Pull Requests. |

Estas convenciones se verificarán progresivamente durante la implementación y revisión de los Sprints.

<div style="page-break-after: always;"></div>




### 5.2.4. Software Deployment Configuration

La configuración de despliegue de TrackTruck tiene como objetivo permitir la ejecución del backend desarrollado con C# y ASP.NET Core, su conexión con la base de datos y la comunicación con la aplicación móvil Android.

El despliegue contempla la configuración de los servicios, las dependencias necesarias y los mecanismos de seguridad para garantizar el funcionamiento de la plataforma.

| Componente | Configuración |
|---|---|
| Backend | Servicios ASP.NET Core con configuración independiente. |
| Base de datos | Persistencia relacional y conexiones configuradas mediante variables de entorno. |
| API | Endpoints REST para la comunicación con la aplicación móvil. |
| Integraciones | Servicios externos configurados mediante adaptadores y credenciales protegidas. |
| Aplicación móvil | APK Android desarrollado con Kotlin y conectado a los endpoints del backend. |
| CI/CD | GitHub Actions para compilación y ejecución automatizada de pruebas, cuando esté configurado. |

**Evidencia de despliegue**

La evidencia deberá mostrar el estado del servicio publicado, su versión y la ejecución de las verificaciones correspondientes. Se distinguirán los componentes efectivamente desplegados de aquellos que todavía forman parte del diseño arquitectónico.

![Software Deployment Configuration](assets/images/chapter5/software-deployment-configuration.png)

<div style="page-break-after: always;"></div>

## 5.3. MicroServices Implementation

La implementación de TrackTruck se organiza en tres Sprints, siguiendo la planificación del proyecto. Cada Sprint contempla el desarrollo progresivo del backend, la aplicación móvil Android, las integraciones y las pruebas correspondientes.

Las iteraciones ADD del Capítulo IV establecen las decisiones arquitectónicas, mientras que los Sprints permiten implementar y validar progresivamente las funcionalidades del sistema.

<div style="page-break-after: always;"></div>

### 5.3.1. Sprint 1

**Sprint Goal**

El objetivo propuesto fue construir un flujo operativo mínimo con acceso protegido y respaldarlo con servicios ejecutables en C# y pruebas del incremento. El flujo previsto abarca el acceso a la aplicación, la consulta de recursos, la selección y aprobación de un plan válido, el registro e inicio de un viaje, la consulta de una ubicación y el registro de una incidencia.

<div style="page-break-after: always;"></div>

#### 5.3.1.1. Sprint Backlog 1

El Sprint Backlog 1 reúne el trabajo de arquitectura, backend C#, aplicación Android y pruebas del primer incremento de TrackTruck. Los estados reflejan los artefactos existentes en el informe y en los repositorios del proyecto. Las horas corresponden a estimaciones de planificación y se conservan separadas de las horas efectivamente trabajadas.

| ID | Historias o drivers | Tarea del incremento | Estimación inicial | Evidencia disponible | Estado del incremento |
| --- | --- | --- | --- | --- | --- |
| SB01 | ADB01–ADB09 | Documentar la arquitectura, las responsabilidades y los contratos previstos para el backend C# y la app móvil. | 6 h | Capítulo IV: bounded contexts, iteraciones ADD, interfaces y decisiones de diseño. | Documentado. |
| SB02 | CON01, CON03 | Configurar la solución ASP.NET Core, la inyección de dependencias y los proyectos de pruebas. | 6 h | `TrackTruck.Platform.API.sln`, `Program.cs` y proyectos `TrackTruck.UnitTests` y `TrackTruck.IntegrationTests`. | Implementado. |
| SB03 | US46, US49, US52 | Implementar el registro, el inicio de sesión y la consulta de usuario y rol del alcance básico. | 12 h | `AuthenticationController`, `UsersController`, servicios de IAM y pantallas de registro e inicio de sesión. | Implementado en su alcance básico. |
| SB04 | US03–US08 | Implementar el registro, la consulta y la actualización de conductores y vehículos con persistencia. | 10 h | Controladores, servicios, repositorios y pruebas de `Driver` y `Vehicle`. | Implementado. |
| SB05 | US11–US12 | Implementar la selección de conductor y vehículo y la validación básica de su disponibilidad al registrar un viaje. | 12 h | `TripCommandService`, validación de recursos y formularios móviles de registro y edición de viajes. | Implementado en su alcance básico. |
| SB06 | US67, US69 | Implementar la aprobación formal del plan y las reservas de recursos con control de conflictos. | 8 h | Contratos y decisiones de Dispatch Planning en las secciones 4.3.1 y 4.3.3. | Diseño documentado; implementación fuera del incremento revisado. |
| SB07 | US10, US13, US26–US29 | Implementar el registro, la consulta, la actualización y los cambios básicos de estado de los viajes. | 10 h | `TripsController`, `TripCommandService`, `TripRepository` y acciones de inicio y finalización de la app. | Implementado en su alcance básico. |
| SB08 | US14, US32 | Implementar el registro y la consulta de coordenadas de viajes en curso y su visualización móvil. | 10 h | `OngoingTripsController`, `OngoingTripCommandService` y `GpsViewModel`. | Implementado; la demostración móvil utiliza ubicaciones simuladas. |
| SB09 | US18–US19 | Implementar el registro y la consulta de alertas o incidencias asociadas a un viaje. | 6 h | `AlertsController`, servicios y repositorio de alertas, pruebas del backend y pantalla móvil de alertas. | Implementado. |
| SB10 | CON02 | Construir la estructura MVVM, la navegación, los formularios y los estados de interfaz de la app Android. | 12 h | Pantallas, ViewModels y navegación desarrollados con Kotlin y Jetpack Compose. | Implementado. |
| SB11 | US46, US10, US14, US18 | Implementar el consumo de las API desde la app y el manejo de sesión, respuestas y errores. | 12 h | Servicios Retrofit, repositorios móviles, token de sesión y URL del backend configurable. | Integración implementada en código. |
| SB12 | CON03; 5.1.1.1–5.1.1.2 | Implementar las suites unitarias y de integración del backend. | 8 h | Diez archivos de pruebas unitarias y diez de integración; capturas y casos descritos en 5.1.1.1 y 5.1.1.2. | Pruebas implementadas y documentadas. |
| SB13 | CON03; 5.1.1.4 | Implementar pruebas instrumentadas de interfaz, validación y navegación móvil. | 8 h | Diez clases funcionales de pruebas Android con Compose UI Test y servicios simulados. | Pruebas implementadas y documentadas. |
| SB14 | 5.1.2; 5.1.3 | Implementar los componentes técnicos compartidos utilizados por el incremento. | 4 h | Carpeta `Shared`: repositorio base, unidad de trabajo, configuración de persistencia y convenciones REST. | Componentes compartidos implementados. |
| SB15 | CON04 | Configurar la ejecución del backend y la conexión de la aplicación Android. | 6 h | Dockerfiles, configuración de persistencia, endpoint `/health` y propiedad `TRACKTRUCK_API_BASE_URL`. | Configurado. |
| SB16 | CON05; 5.1.1; 5.3.1 | Documentar los contratos HTTP, los escenarios de aceptación y las evidencias de desarrollo y pruebas. | 6 h | Swagger/OpenAPI, archivos Gherkin, código versionado y evidencias del Capítulo V. | Documentado. |

La selección básica de recursos de SB05 corresponde a las validaciones existentes en el registro de viajes. La aprobación formal y las reservas concurrentes de SB06 conservan su condición de diseño. El seguimiento de SB08 incluye simulación de posiciones en Android. Los componentes de SB14 pertenecen a `Shared`; la biblioteca independiente `TrackTruck.BuildingBlocks` descrita en 5.1.3 forma parte de la evolución propuesta.

**Repositorios del incremento:** [Backend C#](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform) y [aplicación Android](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile).

**Tablero de planificación**

[TrackTruck — Sprint Backlog 1](https://trello.com/invite/b/6ae0a29f22ab3c2547e7db57/ATTI24f79af3e643afcc3b63eb4777bda328D4CF5C11/tracktruck-sprint-backlog-1)

![Vista inicial del Sprint Backlog 1](assets/images/chapter5/sprint1-backlog-kanban.png)

![Vista final del Sprint Backlog 1](assets/images/chapter5/sprint1-backlog-kanban-2.png)

<div style="page-break-after: always;"></div>

#### 5.3.1.2. Development Evidence for Sprint Review

Durante el Sprint 1 de TrackTruck se contempla el desarrollo de los componentes principales del backend con C# y ASP.NET Core, junto con la primera versión de la aplicación móvil Android.

La implementación sigue los bounded contexts definidos en el Capítulo IV, manteniendo separadas las responsabilidades del dominio, los casos de uso y la infraestructura.

| Componente | Desarrollo considerado |
| --- | --- |
| Identity & Access | Autenticación y control de acceso. |
| Fleet Management | Gestión de conductores y vehículos. |
| Trip Execution | Registro y administración de viajes. |
| Tracking & Geolocation | Seguimiento y consulta de posiciones. |
| Incident Management | Registro y consulta de incidencias. |
| Mobile Application | Pantallas y navegación mediante Kotlin y Jetpack Compose. |

El avance de cada componente se verificará mediante los repositorios GitHub, las funcionalidades implementadas y los resultados de las pruebas correspondientes.

**Repositorio backend:** [TrackTruck Backend](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform)

**Repositorio móvil:** [TrackTruck Mobile](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile)

<div style="page-break-after: always;"></div>

#### 5.3.1.3. Testing Suite Evidence for Sprint Review

La evidencia de pruebas del Sprint 1 reúne las suites implementadas en el backend C# y la aplicación Android, junto con los escenarios de aceptación documentados en Gherkin. Su organización sigue los cuatro apartados de 5.1.1: Core Entities Unit Tests, Core Integration Tests, Core Behavior-Driven Development y Core System Tests.

| Suite | Pruebas y alcance comprobados en el código | Evidencia | Estado |
| --- | --- | --- | --- |
| **Core Entities Unit Tests** | Pruebas con xUnit para usuarios, clientes, empresarios, conductores, vehículos, viajes, viajes en curso, gastos, alertas y auditoría. Incluyen validaciones y comportamientos de los componentes correspondientes. | Diez archivos en `TrackTruck.UnitTests`; capturas de Alert, Expense, Ongoing Trip y User en 5.1.1.1. | Suite implementada y documentada. |
| **Core Integration Tests** | Pruebas de repositorios, Entity Framework Core y unidad de trabajo: creación, consulta, actualización y tratamiento de registros inexistentes. El entorno de pruebas utiliza SQLite en memoria. | Diez archivos de integración y `IntegrationTestBase.cs` en `TrackTruck.IntegrationTests`; casos y capturas en 5.1.1.2. | Suite implementada y documentada. |
| **Core Behavior-Driven Development** | Dieciséis archivos Gherkin con escenarios Given/When/Then sobre usuarios, autenticación, viajes, recursos, gastos, alertas y auditoría. | Carpeta `TrackTruck.IntegrationTests/Features` y escenarios mostrados en 5.1.1.3. | Escenarios de aceptación documentados. |
| **Core System Tests** | Pruebas instrumentadas con AndroidJUnit4 y Compose UI Test para registro y edición de viajes, gastos, seguimiento de empresario y cliente, alertas, registro de usuario, login, viajes del cliente e historial. | Diez clases funcionales en `app/src/androidTest`; capturas de pruebas móviles en 5.1.1.4. | Pruebas de interfaz implementadas y documentadas. |

**Ejemplos de pruebas implementadas**

| Componente | Prueba | Comportamiento verificado por el caso |
| --- | --- | --- |
| Viajes | `CreateTrip_WithValidData_ShouldSucceed` | Persistencia y recuperación de un viaje con datos válidos. |
| Viajes | `GetTripById_WithInvalidId_ShouldReturnNull` | Tratamiento de la consulta de un identificador inexistente. |
| Usuarios | `CreateUser_WithValidData_ShouldSucceed` | Registro y recuperación de los datos del usuario. |
| Usuarios | `UpdateUser_PasswordHash_ShouldSucceed` | Actualización del hash de contraseña persistido. |
| Login móvil | `iniciarSesion_conCredencialesValidas_navegaAlHomeYGuardaLaSesion` | Navegación y almacenamiento del estado de sesión con servicios de prueba. |
| Registro de viaje móvil | `registrarViaje_camposObligatoriosVacios_botonPermaneceDeshabilitado` | Validación de campos obligatorios mediante el estado del botón de registro. |

**Alcance de las evidencias**

Las pruebas de integración revisadas ejercitan la persistencia con SQLite en memoria; la configuración de ejecución del backend utiliza MySQL. Las pruebas instrumentadas de Android emplean `FakeServices` y respuestas controladas para comprobar la interfaz y la navegación. Los archivos Gherkin constituyen especificaciones de aceptación: el repositorio no incluye los enlaces de pasos necesarios para ejecutarlos como una suite BDD automatizada.

Los nombres de algunos archivos Android conservan la numeración original de sus historias. Su correspondencia con el informe se establece por la funcionalidad probada; por ejemplo, `US17_LoginScreenTest` verifica el inicio de sesión, identificado como US46 en el backlog vigente.

**Código de las suites:** [pruebas unitarias C#](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/tree/main/TrackTruck.UnitTests), [pruebas de integración y Gherkin](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/tree/main/TrackTruck.IntegrationTests) y [pruebas instrumentadas Android](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile/tree/main/app/src/androidTest/java/com/tracktruck/app).

**Versiones de código revisadas:** backend [`e744f38`](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/commit/e744f383acb5909d78f34203f1cfbc84e65cfb9f) y móvil [`52cc78d`](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile/commit/52cc78da51d184a6032655a85928ef81decb9348).

La tabla resume las suites existentes y su alcance. Las cantidades de archivos identifican el código disponible y no representan totales de pruebas aprobadas o fallidas.

![Testing Suite Evidence](assets/images/chapter5/sprint1-testing-evidence.png)

<div style="page-break-after: always;"></div>

#### 5.3.1.4. Execution Evidence for Sprint Review

Se demostrará el flujo del incremento desde la app móvil hasta el backend C# y sus datos persistidos.

| Paso de demostración | Evidencia a capturar |
| --- | --- |
| Acceder con usuario autorizado | Pantalla de acceso y resultado de autenticación del entorno. |
| Consultar conductor y vehículo | Datos de prueba de la organización y fuente consultada. |
| Seleccionar y aprobar plan válido | Resultado de elegibilidad, reserva y aprobación. |
| Registrar e iniciar viaje | TripId, estado y fechas devueltos por la API. |
| Enviar o recibir una ubicación | Origen real o simulado, reportId, recordedAt y ubicación consultada. |
| Registrar incidencia | Formulario móvil y registro retornado por la API. |
| Finalizar el recorrido | Estado COMPLETED y persistencia; entrega diferenciada según alcance. |
| Ensayar un rechazo | Ejemplo de permiso insuficiente, estado inválido o reserva incompatible. |

![Evidencia de ejecución del Sprint 1](assets/images/chapter5/sprint1-execution-evidence.png)

<div style="page-break-after: always;"></div>

#### 5.3.1.5. Microservices Documentation Evidence for Sprint Review

La arquitectura de TrackTruck organiza sus funcionalidades mediante bounded contexts con responsabilidades definidas. Durante el Sprint 1 se consideran los servicios necesarios para gestionar usuarios, flotas, viajes, seguimiento e incidencias.

| Microservicio propuesto | Responsabilidad |
| --- | --- |
| IdentityService | Autenticación, usuarios y permisos. |
| FleetService | Administración de conductores y vehículos. |
| DispatchPlanningService | Planificación y asignación de recursos. |
| TripExecutionService | Creación, inicio y finalización de viajes. |
| TrackingService | Registro y consulta de posiciones. |
| IncidentService | Gestión de incidencias durante los viajes. |

Cada servicio deberá documentar sus endpoints, contratos HTTP, validaciones y mecanismos de persistencia. La documentación técnica se mantendrá en los repositorios correspondientes.

Los servicios implementados se distinguirán de aquellos que permanecen como parte del diseño arquitectónico.

**Documentación del backend:** [Repositorio TrackTruck](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform)

<div style="page-break-after: always;"></div>

#### 5.3.1.6. Software Deployment Evidence for Sprint Review

Durante el Sprint 1, el equipo reporta un avance de implementación cercano al **70 % tanto en el backend como en el frontend móvil de TrackTruck**. El incremento cuenta con código integrado en las ramas `main`, configuración del backend para su ejecución mediante Docker y configuración de la aplicación Android para consumir la API del entorno de revisión.

La evidencia disponible comprende los archivos de configuración, las revisiones integradas y una captura del servicio MySQL. Esta sección registra esos elementos y distingue la preparación del entorno de los resultados de ejecución que deben presentarse durante el Sprint Review.

| Campo | Evidencia y estado del incremento |
| --- | --- |
| Avance del incremento | Backend y frontend móvil con un avance aproximado del 70 %, según la estimación del equipo. Este porcentaje corresponde al desarrollo funcional y no representa cobertura de pruebas ni disponibilidad del servicio. |
| Ambiente y proveedor/host | Configuración orientada a Railway, con backend ASP.NET Core 8 en contenedor Linux y persistencia MySQL. Se dispone de un [Dockerfile en la raíz](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/blob/e744f383acb5909d78f34203f1cfbc84e65cfb9f/Dockerfile) y de [configuración de Railway](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/blob/e744f383acb5909d78f34203f1cfbc84e65cfb9f/TrackTruck.Platform.API/railway.toml). |
| Fecha y responsable del registro | Integración de las versiones revisadas en `main` el **09/10/2026**, registrada por **Jean Franck Loa Rojas (@JeanLoa)**. Esta fecha corresponde a la integración del código; la captura no permite establecer la fecha ni el responsable de la ejecución del entorno. |
| Commits e imágenes/versiones | Backend: [`e744f38`](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/commit/e744f383acb5909d78f34203f1cfbc84e65cfb9f). Aplicación móvil: [`52cc78d`](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile/commit/52cc78da51d184a6032655a85928ef81decb9348). El Dockerfile utiliza las imágenes `mcr.microsoft.com/dotnet/sdk:8.0` y `mcr.microsoft.com/dotnet/aspnet:8.0`. No se encontraron releases publicadas en los dos repositorios consultados. |
| Servicios y endpoints configurados | La API reúne actualmente los contextos IAM, Registration y User. El código declara las rutas `/health` y `/swagger`; el Dockerfile establece 8080 como puerto de respaldo. La aplicación utiliza por defecto `http://10.0.2.2:8080/api/v1/` para acceder al backend desde el emulador y permite cambiar la URL mediante `TRACKTRUCK_API_BASE_URL`. La configuración revisada no confirma una URL pública operativa. |
| Health y preparación de la base de datos | [Program.cs](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/blob/e744f383acb5909d78f34203f1cfbc84e65cfb9f/TrackTruck.Platform.API/Program.cs) registra un health check básico y utiliza `Database.EnsureCreated()` para crear la estructura inicial. No se identificaron migraciones versionadas en el árbol revisado. La captura muestra tablas de usuarios, clientes, empresarios, conductores, vehículos, viajes, viajes en curso, gastos, alertas y auditoría. |
| Broker y consumidores | No se identifica un broker ni consumidores de mensajería en la configuración de despliegue revisada. La evidencia de este incremento se concentra en la API y la base MySQL. |
| Aplicación Android y APK | [Configuración Android](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile/blob/52cc78da51d184a6032655a85928ef81decb9348/app/build.gradle.kts): `applicationId = com.tracktruck.app`, `versionName = 1.0`, `versionCode = 1`, Android mínimo API 24 y objetivo API 34. No se adjuntó un APK de revisión con su hash e identificación del dispositivo; estos datos deben acompañar la demostración. |
| Flujo para la revisión desde el móvil | El alcance del incremento incluye autenticación y gestión de usuarios, conductores, vehículos y viajes. La evidencia de ejecución debe registrar el APK utilizado, las solicitudes y respuestas de la API y la persistencia de los datos. Los archivos consultados documentan la configuración, pero no contienen un registro que acredite ese recorrido completo. |
| Dependencias externas y configuración | MySQL y JWT se configuran mediante variables de entorno o configuración local. La aplicación declara dependencias de Google Maps y Firebase; la integración de Firebase requiere un archivo `google-services.json` autorizado. La URL de la API puede configurarse durante la compilación, según el [README móvil](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile/blob/52cc78da51d184a6032655a85928ef81decb9348/README.md). |
| Capturas, logs y limitaciones observadas | Se incluye la captura del servicio MySQL como evidencia de la estructura disponible. En ella el servicio aparece **pausado por superar límites de uso**, por lo que no acredita disponibilidad continua. En los repositorios consultados no se encontraron ejecuciones de GitHub Actions ni logs publicados que permitan confirmar un despliegue exitoso o una prueba integrada. |

**Evidencia del servicio MySQL**

![Evidencia del servicio MySQL y su estado](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/raw/feature/dazai/assets/images/chapter5/sprint1-deployment-evidence.png)

El avance cercano al 70 % describe el estado de implementación reportado por el equipo. Para completar la evidencia operativa del Sprint Review se incorporarán la URL del entorno activo, la respuesta de `/health`, los logs de arranque y la demostración del APK conectado al backend.

<div style="page-break-after: always;"></div>

#### 5.3.1.7. Team Collaboration Insights During Sprint

La siguiente matriz propone una distribución de responsabilidades para los cinco integrantes del equipo, vinculada con las 16 tareas del Sprint Backlog 1. La propuesta asigna a Alexander cuatro tareas con un total de 30 horas estimadas y a Anhelo tres tareas con un total de 28 horas. Jean, Sebastián y Aldair tienen asignadas tres tareas y 26 horas cada uno. El total es de 136 horas inicialmente estimadas, sujetas a revisión según la capacidad del equipo. El tiempo efectivamente trabajado y el porcentaje de avance quedan fuera de esta estimación.

Los enlaces permiten consultar cambios reales de los repositorios y distinguen los aportes registrados de las responsabilidades propuestas. La inclusión de un enlace en una fila no reasigna su autoría al integrante ni acredita que haya ejecutado o revisado ese trabajo.

| Integrante | Aporte del Sprint | PR/commit o tarjeta | Revisión y evidencia |
| --- | --- | --- | --- |
| Jean Franck Loa Rojas (@JeanLoa) | Responsabilidad propuesta: cuentas y control de acceso, pruebas del backend y preparación del entorno de revisión. **26 h estimadas.** | **SB03, SB12, SB15.** [Adaptación del backend (cb9c336)](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/commit/cb9c33618fb03d8fc051aab1662953286753d87d); [Adaptación de la app (8c75add)](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile/commit/8c75add6da8de9cd8181f417a2f84cd8ae49a7a6); [Integración del backend en main (e744f38)](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/commit/e744f383acb5909d78f34203f1cfbc84e65cfb9f); [Integración de la app en main (52cc78d)](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile/commit/52cc78da51d184a6032655a85928ef81decb9348). | Aporte registrado: adaptación de los proyectos backend y móvil a TrackTruck e integración de las ramas de entrega. Los commits acreditan cambios e integraciones; los resultados de compilación, pruebas y despliegue deben documentarse por separado. |
| Anhelo Rodrigo Rocca Leon (@RoccaA4) | Responsabilidad propuesta: gestión de flota, aprobación y reserva de recursos, y ciclo de vida de los viajes. **28 h estimadas.** | **SB04, SB06, SB07.** Referencia del proyecto sobre el que se propone trabajar: [Integración del backend en main (e744f38)](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/commit/e744f383acb5909d78f34203f1cfbc84e65cfb9f). | No se identificaron commits asociados a @RoccaA4 en las tres ramas consultadas. Esta asignación requiere validación del equipo y evidencia propia de implementación o revisión. |
| Alexander Piero Fernandez Garfias (@Dostoyevsk1) | Responsabilidad propuesta: arquitectura y contratos, preparación de la solución C#, planificación básica y consolidación de la documentación del Sprint. **30 h estimadas.** | **SB01, SB02, SB05, SB16.** [Arquitectura (e6865f4)](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/commit/e6865f46c1dd90e2938290547587e251306ec005); [Capítulo de implementación (c9ef0b9)](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/commit/c9ef0b95288ee07a5e37e16c4fc4589358ce9947); [Corrección del Sprint 1 (7ac349c)](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/commit/7ac349c51e69bcea84259f03fe369a5ca3b67bfa). | Aporte registrado: actualización de la documentación arquitectónica, del capítulo de implementación y del formato del Sprint 1. Estos cambios documentales no acreditan por sí solos la implementación de las tareas backend propuestas. |
| Sebastián De Las Casas Latour (@U202213553) | Responsabilidad propuesta: seguimiento y última posición, estructura y pantallas móviles, y componentes compartidos BuildingBlocks. **26 h estimadas.** | **SB08, SB10, SB14.** [Entrevista documentada (65fb17c)](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/commit/65fb17c71348a762a66a686b994157c9b01ab657). Referencia técnica de la app: [Adaptación de la app (8c75add)](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile/commit/8c75add6da8de9cd8181f417a2f84cd8ae49a7a6). | Antecedente registrado: incorporación de una entrevista al informe el 18/09/2026. No se identificaron commits de esta cuenta en las ramas main del backend o de la app; las responsabilidades técnicas propuestas requieren evidencia adicional. |
| Aldair Joaquin Ramos Aguirre (@AldairRamos13) | Responsabilidad propuesta: registro y consulta de incidencias, integración de la app con las API y pruebas móviles del flujo integrado. **26 h estimadas.** | **SB09, SB11, SB13.** Referencias de los proyectos integrados: [Integración del backend en main (e744f38)](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/commit/e744f383acb5909d78f34203f1cfbc84e65cfb9f); [Integración de la app en main (52cc78d)](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile/commit/52cc78da51d184a6032655a85928ef81decb9348). | No se identificaron commits asociados a @AldairRamos13 en las tres ramas consultadas. Los enlaces son referencias técnicas; la ejecución y revisión de estas tareas deben respaldarse con tarjetas, commits, PR o reportes propios. |

El backend y la aplicación móvil incorporan una base de código previa mediante importaciones registradas en sus historiales. Las contribuciones de esa base conservan su autoría y no se contabilizan como implementaciones nuevas de los cinco integrantes. La adaptación a TrackTruck y las integraciones registradas se diferencian del desarrollo original.

Para cerrar la colaboración del Sprint, el equipo deberá validar esta distribución y registrar las evidencias del trabajo efectivamente realizado. La presencia de pruebas en el código, de un commit o de una integración no demuestra por sí sola que las pruebas hayan sido ejecutadas o que exista una revisión aprobada. Como no se proporcionó un intervalo de fechas del Sprint 1, los historiales consultados también incluyen antecedentes anteriores a ese incremento.

<div style="page-break-after: always;"></div>

#### 5.3.1.8. Kanban Board

El tablero del Sprint representará tareas de backend C#, app móvil, pruebas, integración, documentación y despliegue. El tablero de una iteración ADD conserva tareas de diseño y revisión; sus tarjetas se vincularán cuando exista una dependencia entre ambos trabajos.

| Columna | Criterio de entrada/salida |
| --- | --- |
| Por hacer | Tarea acordada y todavía no iniciada. |
| En proceso | Responsable trabajando en el resultado. |
| En revisión | Código o artefacto listo para revisar y comprobar. |
| Terminado | Resultado revisado y evidencia que cumple la Definition of Done. |

**Tablero Kanban**

[TrackTruck — Sprint 1 Kanban](https://trello.com/invite/b/6ac872b881eb3c6497f3555a/ATTIc0666f9e02553987528127d82e89c2cd65903E70/tracktruck-sprint-1-kanban)

![Sprint 1 Kanban](assets/images/chapter5/sprint1-kanban-board.png)

<div style="page-break-after: always;"></div>

### 5.3.2. Sprint 2

**Sprint Goal**

Completar el registro de clientes, la gestión de envíos y las operaciones de recepción y preparación de carga para que los envíos queden disponibles para la planificación.

El Sprint 2 desarrolló las historias **US53–US57**, tomando como base la Iteración 2 y reutilizando la autenticación, el backend C# y la aplicación Android del Sprint 1.

El flujo comenzó con el registro del cliente y la creación del envío. Tras la recepción y preparación de la carga, Warehouse publicó `CargoPrepared`. Shipment validó el cambio de estado y publicó `ShipmentReadyForDispatch` para informar a Dispatch de la disponibilidad del envío.

El estado de cierre se registra según lo confirmado por el equipo. Los commits enlazados identifican las revisiones públicas consultadas y conservan sus fechas y autoría originales.

<div style="page-break-after: always;"></div>

#### 5.3.2.1. Sprint Backlog 2

El Sprint Backlog 2 reúne las tareas terminadas de arquitectura, backend, Android, integración y pruebas. La numeración continúa desde el Sprint 1.

| ID | Historias o drivers | Tarea realizada | Estimación inicial | Resultado del incremento | Estado |
| --- | --- | --- | --- | --- | --- |
| SB17 | ADB10–ADB16; DD11–DD16 | Definir los límites, estados y contratos de clientes, envíos y almacén. | 6 h | Contratos y diseño de la Iteración 2. | Terminado. |
| SB18 | US53; ADB10; DD12 | Implementar el registro y la consulta de clientes por organización. | 8 h | Gestión de clientes con control de acceso. | Terminado. |
| SB19 | US54–US55; ADB11 | Implementar la creación y consulta de envíos. | 12 h | Envíos con cliente, carga, origen, destino y estado. | Terminado. |
| SB20 | US56; ADB12 | Registrar la recepción y ubicación de la carga. | 12 h | Recepción con cantidades verificadas y CargoStored. | Terminado. |
| SB21 | US57; ADB13; DD13 | Implementar la preparación y liberación de carga. | 12 h | Preparación validada y publicación de CargoPrepared. | Terminado. |
| SB22 | ADB16; DD15 | Controlar reintentos y operaciones simultáneas. | 10 h | Protección frente a cantidades y registros duplicados. | Terminado. |
| SB23 | ADB14–ADB16; DD13–DD14 | Integrar Warehouse y Shipment mediante eventos. | 16 h | Outbox y procesamiento idempotente de eventos. | Terminado. |
| SB24 | ADB14–ADB15 | Recibir los envíos disponibles en Dispatch. | 6 h | Recepción de ShipmentReadyForDispatch sin duplicados. | Terminado. |
| SB25 | US53–US55; CON02 | Desarrollar las pantallas de clientes y envíos. | 10 h | Formularios y consulta de estado en Android. | Terminado. |
| SB26 | US56–US57; CON02 | Desarrollar las pantallas de recepción y preparación. | 10 h | Operaciones de almacén desde la aplicación. | Terminado. |
| SB27 | US53–US57; CON02 | Conectar las pantallas con las API. | 8 h | Consumo con Retrofit, sesión y manejo de errores. | Terminado. |
| SB28 | CON03; 5.1.1.1 | Completar las pruebas unitarias del incremento. | 8 h | Validación de reglas y estados del dominio. | Terminado. |
| SB29 | CON03; 5.1.1.2 | Completar las pruebas de integración. | 12 h | Validación de persistencia, contratos y eventos. | Terminado. |
| SB30 | CON03; 5.1.1.3–5.1.1.4 | Completar los escenarios de aceptación y las pruebas móviles. | 10 h | Escenarios Gherkin y revisión del flujo integrado. | Terminado. |
| SB31 | CON04; CON06 | Configurar el entorno de ejecución del incremento. | 10 h | Backend, persistencia, mensajería y aplicación configurados. | Terminado. |
| SB32 | CON05; 5.3.2 | Consolidar la documentación y el cierre del Sprint. | 6 h | Informe, contratos y registro de tareas actualizados. | Terminado. |

**Estimación inicial total: 156 horas.** Este valor corresponde a la planificación y se mantiene separado del tiempo trabajado.

El desarrollo comenzó con los contratos y los modelos de clientes y envíos. Luego se completaron las operaciones de almacén, la comunicación por eventos y la integración móvil. Las pruebas acompañaron este trabajo.

**Repositorios:** [Backend C#](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform) y [aplicación Android](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile).

<div style="page-break-after: always;"></div>

#### 5.3.2.2. Development Evidence for Sprint Review

Durante el Sprint 2 se completaron las funciones de clientes, envíos y almacén, junto con su integración en Android. El backend mantuvo la separación entre Domain, Application, Infrastructure y API.

| Componente | Desarrollo realizado |
| --- | --- |
| Customer Management | Registro y consulta de clientes autorizados. |
| Shipment Management | Creación de envíos y consulta de su estado. |
| Warehouse Operations | Recepción, ubicación y preparación de carga. |
| Dispatch Planning | Recepción de envíos disponibles para planificación. |
| Integración | Publicación confiable y procesamiento de eventos sin efectos duplicados. |
| Aplicación Android | Pantallas, navegación, consumo de API y manejo de errores. |

Warehouse se encargó de la preparación de la carga. Shipment recibió ese resultado y validó la disponibilidad del envío. Cada contexto conservó sus reglas y la propiedad de sus datos.

**Registro de commits**

La tabla sigue el formato de la rúbrica. Las revisiones de backend y Android corresponden a la integración TP1 disponible en los repositorios; la revisión del informe registra la incorporación del Sprint 2.

| Repository | Branch | Commit ID | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| [tracktruck-platform](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform) | main | [e744f38](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/commit/e744f383acb5909d78f34203f1cfbc84e65cfb9f) | Merge pull request #2 from 1ASI0657-2620-15987-G4/release/tp1 | release: promote TP1 to main | 09/10/2026 |
| [tracktruck-mobile](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile) | main | [52cc78d](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile/commit/52cc78da51d184a6032655a85928ef81decb9348) | Merge pull request #2 from 1ASI0657-2620-15987-G4/release/tp1 | release: promote TP1 to main | 09/10/2026 |
| [tracktruck-report](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report) | feature/dazai | [a36c0f7](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/commit/a36c0f794aed8644358c3366305f19d4a0aba8d5) | doc: add sprint 2 | Sin cuerpo adicional. | 27/10/2026 |

Las fechas se presentan según la zona horaria de Lima.

<div style="page-break-after: always;"></div>

#### 5.3.2.3. Testing Suite Evidence for Sprint Review

El equipo completó las pruebas del incremento y los escenarios de aceptación de US53–US57. Se revisaron las reglas del dominio, la persistencia, la integración y los flujos de Android.

| Suite | Alcance del Sprint | Estado registrado por el equipo |
| --- | --- | --- |
| Core Entities Unit Tests | Datos de clientes, cantidades, unidades y estados del envío y de la carga. | Terminado. |
| Core Integration Tests | Persistencia, acceso autorizado, reintentos e intercambio de eventos. | Terminado. |
| Core Behavior-Driven Development | Escenarios Gherkin de clientes, envíos, recepción y preparación. | Terminado. |
| Core System Tests | Formularios, navegación, validaciones y recorrido desde Android. | Terminado. |

**Relación de escenarios de aceptación**

| Historia | Escenarios documentados |
| --- | --- |
| US53 | Registro de un cliente con datos válidos. |
| US54 | Creación de un envío con cliente y carga válidos. |
| US55 | Consulta del envío por un usuario autorizado. |
| US56 | Recepción de carga y repetición de la misma solicitud. |
| US57 | Preparación con cantidades suficientes y rechazo por cantidades insuficientes. |

**Especificación Gherkin del alcance**

El siguiente bloque resume los escenarios del Sprint en formato `.feature`. Es la documentación de aceptación presentada en este apartado.

```gherkin
# language: es
Característica: Gestionar envíos y operaciones de almacén

  @US53
  Escenario: Registrar un cliente
    Dado un responsable autorizado y datos válidos del cliente
    Cuando registra al cliente en su organización
    Entonces se guarda la ficha y se devuelve su identificador

  @US54
  Escenario: Crear un envío
    Dado un cliente accesible y una carga con cantidades válidas
    Cuando se registra el envío con origen y destino
    Entonces el envío se guarda con estado CREATED

  @US55
  Escenario: Consultar el estado del envío
    Dado un usuario autorizado para consultar el envío
    Cuando solicita su información
    Entonces obtiene el estado y la fecha de actualización

  @US56
  Escenario: Recibir carga
    Dado un envío válido y cantidades verificadas
    Cuando el personal registra la recepción y su ubicación
    Entonces se guarda una recepción identificada

  @US56
  Escenario: Repetir una recepción
    Dado que existe una recepción registrada con una clave de idempotencia
    Cuando se repite la misma solicitud con la misma clave
    Entonces se conserva una sola recepción
    Y las cantidades no se incrementan nuevamente

  @US57
  Escenario: Preparar carga para despacho
    Dado que existe carga recibida y cantidades suficientes
    Cuando se confirma la preparación
    Entonces Warehouse publica CargoPrepared
    Y Shipment valida su estado y publica ShipmentReadyForDispatch

  @US57
  Escenario: Rechazar una preparación sin carga suficiente
    Dado que la carga recibida es insuficiente
    Cuando se intenta confirmar la preparación
    Entonces la operación se rechaza y se informa el motivo
```

**Rutas de los proyectos de pruebas**

- [Pruebas unitarias C#](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/tree/main/TrackTruck.UnitTests).
- [Pruebas de integración C#](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/tree/main/TrackTruck.IntegrationTests).
- [Archivos Gherkin del repositorio](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/tree/main/TrackTruck.IntegrationTests/Features).
- [Pruebas instrumentadas Android](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile/tree/main/app/src/androidTest/java/com/tracktruck/app).

**Registro de commits de testing**

Estos commits identifican las suites existentes en el historial de la base reutilizada. Conservan su autoría y sus fechas originales. El bloque Gherkin anterior documenta US53–US57 y no se atribuye a esos commits.

| Repository | Branch | Commit ID | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| [tracktruck-platform](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform) | main | [87ede54](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/commit/87ede5456a6118b8405cb8a16e70b20fda7f7dd9) | feat: Update Unit Test | Sin cuerpo adicional. | 08/06/2026 |
| [tracktruck-platform](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform) | main | [4e595bd](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/commit/4e595bdf63f1b895303dde717ce4cd6479f5862e) | feat: Update Integration Tests | Sin cuerpo adicional. | 08/06/2026 |
| [tracktruck-platform](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform) | main | [df356be](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/commit/df356be30eb7f40df56407741042a42bda554ddf) | feat: Update Feature Tests | Sin cuerpo adicional. | 08/06/2026 |
| [tracktruck-mobile](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile) | main | [bd260ca](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile/commit/bd260ca580a8dd1d254a277fbe5be441c20cb9bb) | feat: Add Espresso Tests | Sin cuerpo adicional. | 09/07/2026 |
| [tracktruck-report](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report) | feature/dazai | [67fcb90](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/commit/67fcb90e271abaca53e884660e9c162a925b7ee1) | doc: fix Testing Suite Evidence for Sprint Review | Sin cuerpo adicional. | 27/10/2026 |

Los escenarios Gherkin describen la aceptación del negocio. Su documentación se diferencia de los resultados generados al ejecutar las pruebas automatizadas.

<div style="page-break-after: always;"></div>

#### 5.3.2.4. Execution Evidence for Sprint Review

La revisión del Sprint recorrió el proceso desde la aplicación Android hasta la disponibilidad del envío para Dispatch.

| Paso del flujo | Resultado del incremento |
| --- | --- |
| Iniciar sesión | Acceso según el rol y la organización. |
| Registrar un cliente | Ficha guardada e identificador obtenido. |
| Crear un envío | Cliente, carga, origen y destino registrados. |
| Consultar el envío | Estado y fecha de actualización disponibles. |
| Recibir la carga | Cantidades y ubicación registradas. |
| Preparar la carga | Validación de cantidades y emisión de CargoPrepared. |
| Actualizar el envío | Shipment confirmó la disponibilidad y publicó ShipmentReadyForDispatch. |
| Recibir en Dispatch | Envío incorporado una sola vez como candidato. |
| Comprobar validaciones | Rechazo de cantidades insuficientes y protección frente a reintentos. |

Las operaciones conservaron la relación entre el cliente, el envío y la carga. La consulta móvil mostró el estado confirmado por Shipment.

<div style="page-break-after: always;"></div>

#### 5.3.2.5. Microservices Documentation Evidence for Sprint Review

La documentación organizó los contratos y responsabilidades de los contextos de la Iteración 2.

| Servicio o capacidad | Responsabilidad | Interfaz del diseño |
| --- | --- | --- |
| CustomerService | Registro y consulta de clientes. | POST /customers; GET /customers/{id}. |
| ShipmentService | Gestión y consulta del envío. | POST /shipments; GET /shipments; GET /shipments/{id}. |
| WarehouseService | Recepción y preparación de carga. | POST /warehouse/receipts; POST /warehouse/preparations. |
| DispatchPlanningService | Recepción de envíos disponibles. | Consumo de ShipmentReadyForDispatch. |
| IdentityService | Autenticación y permisos. | Contratos de acceso del Sprint 1. |

Las rutas se expresan respecto del prefijo de la API. La documentación incluye datos de entrada, validaciones, respuestas y errores.

| Evento | Contexto propietario | Función |
| --- | --- | --- |
| ShipmentCreated | Shipment Management | Informar la creación del envío. |
| CargoStored | Warehouse Operations | Informar la recepción y ubicación de la carga. |
| CargoPrepared | Warehouse Operations | Informar la preparación confirmada. |
| ShipmentReadyForDispatch | Shipment Management | Informar la disponibilidad para planificación. |

Cada contexto conservó sus reglas y datos. La documentación distinguió las capacidades del dominio de las unidades desplegables del backend.

**Referencia:** [documentación del proyecto](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/tree/feature/dazai) y apartado 4.3.2.

<div style="page-break-after: always;"></div>

#### 5.3.2.6. Software Deployment Evidence for Sprint Review

El equipo configuró el backend y la aplicación Android para ejecutar el incremento en el entorno del Sprint 1.

| Componente | Trabajo completado |
| --- | --- |
| Backend | Configuración de ejecución de ASP.NET Core y Docker. |
| Persistencia | Configuración de acceso y almacenamiento de los datos del incremento. |
| Integración | Configuración de publicación y consumo de eventos. |
| Android | Configuración de la URL de la API y del APK de revisión. |
| Verificación | Revisión del acceso y del flujo de clientes, envíos y almacén. |

La configuración mantuvo separados los valores del entorno y las credenciales. El trabajo de despliegue quedó registrado en SB31.

**Repositorios de configuración:** [backend](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform) y [Android](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile).

<div style="page-break-after: always;"></div>

#### 5.3.2.7. Team Collaboration Insights During Sprint

El equipo distribuyó las 16 tareas entre sus cinco integrantes. La estimación inicial fue de **156 horas**: Jean, 30; Anhelo, 34; Alexander, 34; Sebastián, 30; y Aldair, 28.

| Integrante | Aporte realizado | Tareas relacionadas | Revisión del trabajo |
| --- | --- | --- | --- |
| Jean Franck Loa Rojas (@JeanLoa) | Gestión de clientes, pruebas de integración y configuración del entorno. **30 h estimadas.** | SB18, SB29 y SB31. | Acceso por organización, persistencia e integración. |
| Anhelo Rodrigo Rocca Leon (@RoccaA4) | Recepción, preparación y control de cantidades de carga. **34 h estimadas.** | SB20, SB21 y SB22. | Validaciones, reintentos y operaciones simultáneas. |
| Alexander Piero Fernandez Garfias (@Dostoyevsk1) | Contratos, integración por eventos y documentación. **34 h estimadas.** | SB17, SB23, SB24 y SB32. | Propiedad de estados, comunicación y coherencia del informe. |
| Sebastián De Las Casas Latour (@U202213553) | Pantallas de clientes, envíos y almacén; pruebas móviles. **30 h estimadas.** | SB25, SB26 y SB30. | Navegación, formularios y recorrido integrado. |
| Aldair Joaquin Ramos Aguirre (@AldairRamos13) | Casos de uso de envíos, consumo de API y pruebas unitarias. **28 h estimadas.** | SB19, SB27 y SB28. | Estados del envío, respuestas y reglas del dominio. |

La coordinación permitió mantener los contratos entre backend y Android y resolver observaciones durante la integración. Las tareas quedaron registradas como terminadas al cierre del Sprint.

**Referencia documental del Sprint:** [doc: add sprint 2](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/commit/a36c0f794aed8644358c3366305f19d4a0aba8d5), de Alexander. Las responsabilidades de la tabla corresponden a la distribución del equipo.

<div style="page-break-after: always;"></div>

#### 5.3.2.8. Kanban Board

El tablero **TrackTruck — Sprint 2: Clientes, envíos y almacén** representa el trabajo de SB17 a SB32. Cada tarjeta identifica la tarea, el responsable, la estimación, la historia o el driver asociado y el resultado.

**Distribución al cierre**

| Columna | Uso durante el Sprint | Tarjetas al cierre |
| --- | --- | --- |
| Por hacer | Tareas acordadas sin iniciar. | 0 |
| En proceso | Tareas en desarrollo. | 0 |
| En revisión | Trabajo en revisión y pruebas. | 0 |
| Terminado | Tareas completadas y revisadas. | 16: SB17–SB32. |

**Organización de las tarjetas**

| Etiqueta | Tarjetas |
| --- | --- |
| Arquitectura | SB17. |
| Backend | SB18, SB19, SB20, SB21 y SB22. |
| Integración | SB23, SB24 y SB27. |
| Android | SB25, SB26 y SB27. |
| Testing | SB28, SB29 y SB30. |
| Despliegue | SB31. |
| Documentación | SB32. |

Las etiquetas permiten que una tarea pertenezca a más de un área sin duplicar su tarjeta. SB27, por ejemplo, relaciona Android e integración.

Las dependencias principales fueron: contratos antes de la integración; recepción antes de preparación; CargoPrepared antes de actualizar Shipment; y ShipmentReadyForDispatch antes de registrar el candidato en Dispatch. Las pantallas y pruebas avanzaron junto con estos componentes.

**Criterios de cierre:** resultado completado, revisión realizada, pruebas aplicables realizadas y documentación actualizada. El cierre comprende **16 de 16 tareas terminadas y 156 horas de estimación inicial**.

**Referencia de arquitectura:** [Iteración 2: Shipment and Warehouse Operations](https://trello.com/invite/b/6ac84e48b10b83160de2d45e/ATTI6f6e2e7b29b94f97f7810c8e1176bec35BBCC523/tracktruck-iteracion-2-shipment-warehouse-y-dispatch).

<div style="page-break-after: always;"></div>

### 5.3.3. Sprint 3

**Sprint Goal**

Completar el registro de entregas, la consulta de viajes finalizados y la revisión de incidencias anteriores. Integrar estos flujos en la aplicación Android y probar su conexión con el backend desplegado.

Al cierre del Sprint 3, el equipo reportó que la aplicación Android de TrackTruck quedó lista con los bounded contexts del incremento integrados. La aplicación se probó en el emulador Android conectada al backend desplegado, desarrollado en C# con ASP.NET Core.

<div style="page-break-after: always;"></div>

#### 5.3.3.1. Sprint Backlog 3

El alcance del incremento comprende las nueve historias asignadas al Sprint 3 en el Product Backlog. Las estimaciones corresponden a los Story Points registrados en la sección 3.4.

| Story ID | Historia | Bounded context | Story Points |
| --- | --- | --- | ---: |
| US74 | Confirmar entrega | Delivery Management | 5 |
| US75 | Registrar entrega parcial o fallida | Delivery Management | 5 |
| US21 | Consultar historial de viajes | Operational History | 5 |
| US22 | Consultar detalle de viaje finalizado | Operational History | 5 |
| US39 | Filtrar historial de viajes | Operational History | 3 |
| US40 | Consultar historial de un vehículo | Operational History | 3 |
| US41 | Consultar historial de un conductor | Operational History | 3 |
| US42 | Consultar historial de una ruta | Operational History | 3 |
| US37 | Consultar incidencias anteriores | Incident Management | 3 |

**Tablero de planificación**

[Sprint Backlog 3 en Trello](https://trello.com/invite/b/6af774f6d2e527c0d9046230/ATTI633b804c3c027aa4f924aa72b825176c2D7A4D68/tracktruck-sprint-backlog-3)

![Captura del Sprint Backlog 3 — pendiente de adjuntar](assets/images/chapter5/sprint3-backlog.png)

<div style="page-break-after: always;"></div>

#### 5.3.3.2. Development Evidence for Sprint Review

La aplicación Android de TrackTruck, desarrollada con Kotlin y Jetpack Compose, incorpora los flujos de entrega, historial de viajes y consulta de incidencias anteriores.

| Componente | Alcance del incremento | Historias |
| --- | --- | --- |
| Delivery Management | Confirmación de la entrega y registro de entregas parciales o fallidas. | US74 y US75 |
| Operational History | Consulta y filtrado del historial, detalle de viajes finalizados y consulta por vehículo, conductor o ruta. | US21, US22 y US39–US42 |
| Incident Management | Consulta de incidencias registradas en operaciones anteriores. | US37 |
| Aplicación Android | Navegación y consumo de API para los flujos del incremento. | US21, US22, US37, US39–US42, US74 y US75 |

**Registro de commits de la aplicación Android**

Los cinco registros son ficticios. La rama, los identificadores y las fechas son datos de ejemplo que se sustituirán con el historial de Git.

| Repository | Branch | Commit ID | Commit Message | Commit Message Body | Committed on (Date) |
| --- | --- | --- | --- | --- | --- |
| [tracktruck-mobile](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile) | `feature/sprint-3-mobile` | `a31c4d2` | `feat(delivery): add delivery confirmation screen` | Añade el formulario de confirmación con datos de recepción, cantidades y evidencia de entrega (US74). | 28/10/2026 |
| [tracktruck-mobile](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile) | `feature/sprint-3-mobile` | `b7f29e1` | `feat(delivery): add partial and failed delivery reporting` | Permite registrar las cantidades y el motivo de una entrega parcial o fallida (US75). | 30/10/2026 |
| [tracktruck-mobile](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile) | `feature/sprint-3-mobile` | `c54a801` | `feat(history): add trip history and detail screens` | Incorpora la lista de viajes finalizados y la vista de detalle de cada viaje (US21 y US22). | 03/11/2026 |
| [tracktruck-mobile](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile) | `feature/sprint-3-mobile` | `d2e0b67` | `feat(history): add vehicle, driver and route filters` | Añade el filtrado del historial y las consultas por vehículo, conductor y ruta (US39–US42). | 06/11/2026 |
| [tracktruck-mobile](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile) | `feature/sprint-3-mobile` | `e80f3ac` | `feat(incidents): add incident history screen` | Muestra las incidencias registradas en operaciones anteriores (US37). | 10/11/2026 |

![Evidencia de desarrollo de la aplicación Android](assets/images/chapter5/sprint3-emulator-driver.png)

<div style="page-break-after: always;"></div>

#### 5.3.3.3. Testing Suite Evidence for Sprint Review

El equipo probó la aplicación Android en el emulador con el backend desplegado. Queda pendiente documentar los resultados de cada escenario y la ejecución de las suites automatizadas del incremento.

| Suite | Alcance de verificación | Evidencia |
| --- | --- | --- |
| Core Entities Unit Tests | Validación de cantidades y reglas del resultado de entrega. | Ejecución y resultados por documentar. |
| Core Integration Tests | Comunicación del resultado de entrega a Shipment Management y control de solicitudes repetidas. | Ejecución y resultados por documentar. |
| Core Behavior-Driven Development | Escenarios de aceptación de entrega, historial e incidencias de la sección 3.2. | Archivo de escenarios y resultados por documentar. |
| Core System Tests | Aplicación Android ejecutada en emulador y conectada al backend desplegado. | Ejecución reportada por el equipo. Capturas y resultados por escenario pendientes de adjuntar. |

**Criterios de aceptación para la revisión**

| Historia | Comportamiento esperado según la sección 3.2 |
| --- | --- |
| US74 | Registrar la recepción, las cantidades y la evidencia. Comunicar la confirmación a Shipment Management y conservar una sola entrega ante una solicitud repetida. |
| US75 | Registrar el resultado parcial o fallido, las cantidades y el motivo. Comunicar la excepción a Shipment Management y rechazar cantidades superiores a la carga pendiente. |
| US21 | Mostrar los viajes finalizados disponibles. |
| US22 | Mostrar el vehículo, conductor, ruta, recorrido e incidencias registradas de un viaje finalizado. |
| US39 | Mostrar los viajes que cumplen el criterio seleccionado. |
| US40, US41 y US42 | Mostrar los viajes asociados al vehículo, conductor o ruta que se consulta. |
| US37 | Mostrar las incidencias de operaciones anteriores. |

<div style="page-break-after: always;"></div>

#### 5.3.3.4. Execution Evidence for Sprint Review

Durante la revisión operativa del incremento, el equipo ejecutó TrackTruck en el emulador Android con la aplicación conectada al backend desplegado. Las capturas pendientes deben mostrar la aplicación en funcionamiento y los resultados de los flujos del Sprint.

| Flujo | Resultado que debe mostrar la captura |
| --- | --- |
| Registrar una entrega o una excepción | Confirmación del registro y resultado de la entrega. |
| Consultar viajes finalizados | Lista de viajes y detalle del viaje seleccionado. |
| Consultar historial por recurso | Resultado del filtro o del historial por vehículo, conductor o ruta. |
| Consultar incidencias anteriores | Registros de incidencias de operaciones previas. |

![Registro de entrega en el emulador](assets/images/chapter5/sprint3-emulator-delivery.png)

![Conductores](assets/images/chapter5/sprint3-emulator-driver.png)

<div style="page-break-after: always;"></div>

#### 5.3.3.5. Microservices Documentation Evidence for Sprint Review

El Capítulo IV documenta los contratos de diseño relacionados con el incremento. [Interfaces de la Iteración ADD 4](#4345-instantiate-architectural-elements-allocate-responsibilities-and-define-interfaces) · [Interfaces de la Iteración ADD 5](#4355-instantiate-architectural-elements-allocate-responsibilities-and-define-interfaces)

| Servicio | Responsabilidad | Contrato de diseño documentado |
| --- | --- | --- |
| DeliveryService | Registrar la confirmación o excepción de entrega y su evidencia. | `POST /deliveries`. Eventos `DeliveryConfirmed` y `DeliveryExceptionReported`. |
| ShipmentService | Actualizar el estado del envío a partir del resultado de la entrega. | Consumo de `DeliveryConfirmed` y `DeliveryExceptionReported`. |
| IncidentService | Consultar los registros de incidencias. | `GET /incidents`. |
| OperationalHistoryService | Consultar los hechos registrados de una operación. | `GET /history/operations/{id}`. |

<div style="page-break-after: always;"></div>

#### 5.3.3.6. Software Deployment Evidence for Sprint Review

El backend de TrackTruck quedó desplegado y se conectó con la aplicación Android durante la prueba en el emulador.

| Componente | Estado del incremento | Referencia |
| --- | --- | --- |
| Backend C# y ASP.NET Core | Desplegado. | [URL del backend](https://backend-production-8735.up.railway.app/swagger-ui/index.html) y revisión desplegada. |
| Aplicación Android | Ejecutada en emulador y conectada a la API del backend desplegado. | Versión de la compilación y configuración del emulador utilizado. |
| Verificación de conectividad | Conexión comprobada durante la prueba en el emulador. | Captura del estado del servicio y evidencia de una operación de la app contra la API. |

![Software Deployment Configuration](assets/images/chapter5/software-deployment-configuration.png)

<div style="page-break-after: always;"></div>

#### 5.3.3.7. Team Collaboration Insights During Sprint

Durante el Sprint 3, la mayoría del equipo contribuyó al informe y algunos integrantes también trabajaron en el backend o en la aplicación Android. La integración se revisó ejecutando la app en el emulador con el backend desplegado.

La tabla presenta una distribución propuesta de los aportes. Los commits son ficticios. Antes de la entrega del informe, queda pendiente confirmar los aportes y sustituir los ejemplos por referencias reales.

| Integrante | Aporte en el Sprint 3 | Commit de ejemplo |
| --- | --- | --- |
| Jean Franck Loa Rojas | Apoyo en el backend y actualización del informe. | `a13c7e2` — `feat(delivery): update delivery handling` |
| Anhelo Rodrigo Rocca Leon | Apoyo en el backend y documentación de servicios. | `b28d4f1` — `docs(api): document delivery endpoints` |
| Alexander Piero Fernandez Garfias | Integración de la app Android con el backend y actualización del informe. | `c39e5a4` — `feat(android): integrate sprint 3 features` |
| Sebastián De Las Casas Latour | Ajustes en la app Android y revisión en el emulador. | `d40f6b3` — `feat(android): update trip history screen` |
| Aldair Joaquin Ramos Aguirre | Actualización del informe y organización de las evidencias. | `e51a7c6` — `docs(report): add sprint 3 evidence` |

![Registro de colaboración del Sprint 3](assets/images/chapter5/sprint3-team-collaboration.png)

<div style="page-break-after: always;"></div>

#### 5.3.3.8. Kanban Board

El tablero del Sprint 3 reúne las historias del incremento y las tareas de backend, Android, pruebas y despliegue. Queda pendiente adjuntar una captura que muestre el estado de las tarjetas al cierre del sprint.

| Columna | Criterio de uso |
| --- | --- |
| Por hacer | Tarea incorporada al Sprint y pendiente de iniciar. |
| En proceso | Tarea en desarrollo o integración. |
| En revisión | Tarea lista para revisión o validación. |
| Terminado | Tarea revisada que cumple la Definition of Done. |

**Tablero Kanban**

[TrackTruck — Sprint 3 Kanban en Trello](https://trello.com/invite/b/6af77a15d7afe9617c7d9d3d/ATTI569564f56b022772d4b40124857dabb8CA839305/tracktruck-sprint-3-kanban)

![Tablero Kanban del Sprint 3](assets/images/chapter5/sprint3-kanban.png)

<div style="page-break-after: always;"></div>

### 5.3.4. Sprint 4

**Sprint Goal**

Poner la aplicación Android al alcance de las personas invitadas a probarla y presentar el producto mediante su landing page. Al cierre del sprint, el equipo reporta una versión Android funcional distribuida por Firebase App Distribution, un backend desplegado en Render y una base de datos en TiDB Cloud. La landing pública se identifica como TrackTruck. El servicio de Render indicado para la revisión se presenta en Swagger como **Trakto API 1.0** y lleva la descripción «Trakto Route backend API». Su relación con el backend C# documentado en los sprints anteriores queda por confirmar.

<div style="page-break-after: always;"></div>

#### 5.3.4.1. Sprint Backlog 4

El [Product Backlog](#34-product-backlog) asigna cuatro historias a este sprint. Suman **29 story points planificados**. La distribución de la aplicación constituye un resultado de la entrega. La aceptación de cada historia requiere comprobar su flujo en la versión distribuida.

| Story ID | Historia | Bounded context | Prioridad | Story points | Estado en la revisión |
| --- | --- | --- | --- | ---: | --- |
| US76 | Cotizar servicio logístico | Billing & Payments | Media | 5 | Aceptación pendiente de evidencia |
| US77 | Emitir comprobante del servicio | Billing & Payments | Media | 8 | Aceptación pendiente de evidencia |
| US78 | Registrar pago del servicio | Billing & Payments | Media | 8 | Aceptación pendiente de evidencia |
| US79 | Consultar historial consolidado | Operational History | Alta | 8 | Aceptación pendiente de evidencia |

<div style="page-break-after: always;"></div>

#### 5.3.4.2. Development Evidence for Sprint Review

La siguiente tabla identifica los componentes de la entrega y la evidencia disponible para cada uno.

| Componente | Resultado reportado por el equipo | Referencia del incremento |
| --- | --- | --- |
| Aplicación Android | Versión móvil funcional preparada para su instalación por personas invitadas. | Versión identificada en Firebase App Distribution como `68ibg1pfespqo`. |
| Backend | API desplegada en Render. | Swagger UI muestra la definición OpenAPI 3.1 de Trakto API 1.0. |
| Base de datos | Base de datos del proyecto alojada en TiDB Cloud. | Consola de administración de la organización. |
| Landing page | Sitio público de TrackTruck con secciones de servicios, equipo y contacto. | [Código fuente de la landing page](https://github.com/1ASI0657-2620-15987-G4/tracktruck-website). |

<div style="page-break-after: always;"></div>

#### 5.3.4.3. Testing Suite Evidence for Sprint Review

Los siguientes criterios proceden de las [User Stories](#32-user-stories). La ejecución y sus resultados quedan pendientes de documentar para esta versión.

| Historia | Comportamiento que debe comprobarse |
| --- | --- |
| US76 | Guardar una cotización con importe, moneda, cliente y envío. Rechazar un importe negativo o la ausencia de moneda. |
| US77 | Registrar el estado y la referencia del comprobante. Tras una respuesta incierta del proveedor, reintentar la solicitud sin emitir un segundo comprobante. |
| US78 | Aplicar una confirmación autorizada una sola vez, incluso si llega repetida. Rechazar una confirmación con firma inválida. |
| US79 | Consultar los eventos de una operación con su origen y fecha de actualización. Un evento recibido dos veces debe aparecer una sola vez en el historial. |

<div style="page-break-after: always;"></div>

#### 5.3.4.4. Execution Evidence for Sprint Review

El equipo reporta que la aplicación Android funciona. Para reproducir su instalación, una persona invitada puede seguir estos pasos.

1. Abrir la invitación de Firebase App Distribution con la cuenta invitada.
2. Acceder a la [versión Android del Sprint 4](https://appdistribution.firebase.google.com/testerapps/1:648163988971:android:99f9f17a07a3c1712a75ae/releases/68ibg1pfespqo?utm_source=firebase-console) desde el dispositivo Android.
3. Descargar la versión, instalarla y abrir la aplicación.

Para documentar un flujo concreto, queda pendiente registrar la pantalla inicial, la acción realizada y el resultado que muestra la app en esa versión.

<div style="page-break-after: always;"></div>

#### 5.3.4.5. Microservices Documentation Evidence for Sprint Review

La documentación publicada en Render identifica la versión **Trakto API 1.0**. Para ilustrar el alcance del contrato, la tabla recoge operaciones que se muestran en [Swagger UI](https://trakto-backend.onrender.com/swagger-ui/index.html#/).

| Área | Operación documentada | Descripción |
| --- | --- | --- |
| Flota | `GET /api/v1/vehicles` | Listar vehículos. |
| Conductores | `GET /api/v1/drivers` | Listar conductores. |
| Viajes | `GET /api/v1/trips` | Listar viajes. |
| Seguimiento | `GET /api/v1/trackings/trips/{tripId}/last-position` | Consultar la última posición GPS de un viaje. |

Para US76–US79, el capítulo IV define las siguientes responsabilidades.

| Componente del diseño | Historias | Responsabilidad prevista |
| --- | --- | --- |
| BillingService | US76, US77 y US78 | Gestionar cotizaciones, comprobantes y pagos del servicio logístico. |
| OperationalHistoryService | US79 | Reunir los eventos relacionados y permitir su consulta por operación. |

La especificación consultada no muestra operaciones de cotización, emisión de comprobantes, registro de pagos ni consulta del historial consolidado definido por US79. [Interfaces de la iteración ADD 5](#4355-instantiate-architectural-elements-allocate-responsibilities-and-define-interfaces)

<div style="page-break-after: always;"></div>

#### 5.3.4.6. Software Deployment Evidence for Sprint Review

| Recurso | Plataforma | Acceso para la revisión |
| --- | --- | --- |
| Backend desplegado | Render | [Abrir la documentación de la API en Swagger UI](https://trakto-backend.onrender.com/swagger-ui/index.html#/). |
| Base de datos | TiDB Cloud | [Abrir la consola de la organización](https://tidbcloud.com/tidbs?orgId=1372813089209396544) con una cuenta autorizada. |
| Distribución Android | Firebase App Distribution | [Abrir la versión distribuida](https://appdistribution.firebase.google.com/testerapps/1:648163988971:android:99f9f17a07a3c1712a75ae/releases/68ibg1pfespqo?utm_source=firebase-console) con la cuenta invitada. |
| Landing page | GitHub Pages | [Abrir la landing pública de TrackTruck](https://1asi0657-2620-15987-g4.github.io/tracktruck-website/). |

<div style="page-break-after: always;"></div>

#### 5.3.4.7. Team Collaboration Insights During Sprint

El resultado reportado por el equipo comprende el entorno de backend y base de datos, la distribución de Android y la landing page. La atribución individual queda pendiente de vincular con los commits, pull requests o tarjetas de esta iteración.

<div style="page-break-after: always;"></div>

#### 5.3.4.8. Kanban Board

El informe incluye el [Product Backlog en Trello](#product-backlog-en-trello) como referencia de planificación. El enlace o la captura del tablero específico del Sprint 4 queda pendiente. El estado de aceptación de US76–US79 se registra en el [Sprint Backlog 4](#5341-sprint-backlog-4).

<div style="page-break-after: always;"></div>

# Conclusiones

TrackTruck se plantea como una solución logística de LogiGo con aplicación móvil y backend en C#, organizada en 17 bounded contexts. La revisión mantiene las necesidades de seguimiento, comunicación y organización del documento base y alinea las capacidades ampliadas con propietarios de datos, contratos y reglas definidos.

El análisis exploratorio utiliza siete registros de entrevistas. Sus resúmenes permiten identificar temas, mientras la validación de roles adicionales, reglas laborales, cierre financiero y planificación con IA requiere investigación y pruebas específicas.

La IA se integra como capacidad de Dispatch Planning, con datos y modelo identificados, evaluación frente a una línea base, restricciones obligatorias, aprobación autorizada y fallback. Su realización se comprobará con implementación, métricas y consumo desde el flujo de planificación.

Los siguientes avances deberán materializar el diseño mediante servicios C#, app móvil, pruebas, integración y despliegue. El informe conservará la relación entre historias, decisiones, código, resultados y evidencias, completando los registros pendientes conforme a los incrementos aceptados.

<div style="page-break-after: always;"></div>

# Referencias Bibliográficas

Fuentes oficiales consultadas para la revisión tecnológica y competitiva. Fecha de consulta: 08 de octubre de 2026. Las decisiones concretas de dominio y las metas de prueba son propuestas del proyecto.

[R01] Microsoft. (s. f.). *.NET Support Policy*. [https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)

[R02] Microsoft. (s. f.). *Integration tests in ASP.NET Core*. [https://learn.microsoft.com/en-us/aspnet/core/test/integration-tests?view=aspnetcore-10.0](https://learn.microsoft.com/en-us/aspnet/core/test/integration-tests?view=aspnetcore-10.0)

[R03] Microsoft. (s. f.). *Design a microservice domain model — DDD and CQRS patterns*. [https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

[R04] Android Developers. (s. f.). *Recommendations for Android architecture*. [https://developer.android.com/topic/architecture/recommendations](https://developer.android.com/topic/architecture/recommendations)

[R05] Android Developers. (s. f.). *Test your Compose layout*. [https://developer.android.com/develop/ui/compose/testing](https://developer.android.com/develop/ui/compose/testing)

[R06] Microsoft. (s. f.). *Train and evaluate a model — ML.NET*. [https://learn.microsoft.com/en-us/dotnet/machine-learning/how-to-guides/train-machine-learning-model-ml-net](https://learn.microsoft.com/en-us/dotnet/machine-learning/how-to-guides/train-machine-learning-model-ml-net)

[R07] Android Developers. (s. f.). *Save data in a local database using Room*. [https://developer.android.com/training/data-storage/room](https://developer.android.com/training/data-storage/room)

[R08] Microsoft. (s. f.). *Choosing a testing strategy — EF Core*. [https://learn.microsoft.com/en-us/ef/core/testing/choosing-a-testing-strategy](https://learn.microsoft.com/en-us/ef/core/testing/choosing-a-testing-strategy)

[R09] Microsoft. (s. f.). *Configure JWT bearer authentication in ASP.NET Core*. [https://learn.microsoft.com/en-us/aspnet/core/security/authentication/configure-jwt-bearer-authentication?view=aspnetcore-10.0](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/configure-jwt-bearer-authentication?view=aspnetcore-10.0)

[R10] Microsoft. (s. f.). *Unit testing C# with xUnit*. [https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-csharp-with-xunit](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-csharp-with-xunit)

[R11] FourKites. (s. f.). *Real-Time Network*. [https://www.fourkites.com/network/](https://www.fourkites.com/network/)

[R12] Powerfleet / Fleet Complete. (s. f.). *Products Overview*. [https://www.fleetcomplete.com/product/](https://www.fleetcomplete.com/product/)

[R13] JungleWorks. (s. f.). *Tookan — Enterprise Delivery Management System*. [https://jungleworks.com/tookan/](https://jungleworks.com/tookan/)

Herramientas y convenciones del documento base:

- Git. (s. f.). *Git documentation*. [https://git-scm.com/doc](https://git-scm.com/doc).
- GitHub. (s. f.). *GitHub documentation*. [https://docs.github.com/](https://docs.github.com/).
- OpenAPI Initiative. (s. f.). *OpenAPI Specification*. [https://spec.openapis.org/oas/latest.html](https://spec.openapis.org/oas/latest.html).
- Structurizr. (s. f.). *Documentation*. [https://docs.structurizr.com/](https://docs.structurizr.com/).
- PlantUML. (s. f.). *PlantUML*. [https://plantuml.com/](https://plantuml.com/).
- Trello. (s. f.). *Trello*. [https://trello.com/](https://trello.com/).
- Lucid Software. (s. f.). *Lucidchart*. [https://www.lucidchart.com/](https://www.lucidchart.com/).
- UXPressia. (s. f.). *UXPressia*. [https://uxpressia.com/](https://uxpressia.com/).

- **[R14] Microsoft Learn. (s. f.). *C# Coding Conventions*.** https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions
- **[R15] Microsoft Learn — C# coding conventions.** https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions
- **[R16] Kotlin — Coding conventions.** https://kotlinlang.org/docs/coding-conventions.html
- **[R17] Google — HTML/CSS Style Guide.** https://google.github.io/styleguide/htmlcssguide.html
- **[R18] Android Developers — Espresso.** https://developer.android.com/training/testing/espresso

<div style="page-break-after: always;"></div>

# Anexos

## Anexo A. Herramientas y artefactos del proyecto

Este anexo reúne las herramientas y los artefactos registrados para TrackTruck, con acceso a los diseños, al código y a las evidencias del informe.

| **Actividad** | **Herramientas y artefactos** | **Ubicación o referencia** |
| --- | --- | --- |
| User Personas y Empathy Maps | UXPressia; fichas y mapas incorporados al informe. | [Figuras del Capítulo II](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/tree/feature/dazai/assets/images/chapter2) |
| As-Is, To-Be e Impact Map | Lucidchart y figuras de escenarios e impactos. | [Figuras del Capítulo II](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/tree/feature/dazai/assets/images/chapter2); [Figuras del Capítulo III](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/tree/feature/dazai/assets/images/chapter3) |
| Arquitectura C4 | Structurizr como herramienta referenciada; diagramas exportados de contexto y contenedores. | [Figuras de arquitectura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/tree/feature/dazai/assets/images/chapter4) |
| UML y mapa de contextos | PlantUML, Lucidchart y Miro como herramientas referenciadas; modelos y mapa de contextos documentados. | [Figuras de arquitectura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/tree/feature/dazai/assets/images/chapter4) |
| UX/UI y prototipos de landing y app móvil | Figma; wireframes, wireflows, mock-ups, user flows y prototipos elaborados. | [Diseños y prototipos en Figma](https://www.figma.com/design/vCqC47s66ZJhjitxluqHvS/Untitled?node-id=0-1&t=lRQvaAVcNTiV4ONG-1) |
| Informe y contratos HTTP | Markdown, especificaciones de requisitos y documentación OpenAPI/Swagger. | [Informe principal](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md); [Configuración del backend](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/blob/main/README.md) |
| Backend | C#, ASP.NET Core 8, Entity Framework Core, MySQL y proyectos de pruebas. | [Repositorio backend](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform); [Pruebas unitarias](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/tree/main/TrackTruck.UnitTests); [Integración y Gherkin](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/tree/main/TrackTruck.IntegrationTests) |
| Componentes técnicos compartidos | Repositorio base, unidad de trabajo, persistencia y convenciones implementados en Shared. La biblioteca independiente TrackTruck.BuildingBlocks se describe como evolución técnica. | [Shared](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/tree/main/TrackTruck.Platform.API/Shared); [Diseño de BuildingBlocks](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#513-pattern-based-custom-software-library) |
| App móvil | Android, Kotlin, Jetpack Compose, MVVM, Retrofit y configuración de compilación del APK. | [Repositorio móvil](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile); [Compilación y versión Android](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile/blob/main/app/build.gradle.kts) |
| Planificación asistida por IA | Diseño del motor interno, Strategy de recomendación y fallback; especificación de dataset, modelo y evaluación. | [Diseño del componente de planificación](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#4335-instantiate-architectural-elements-allocate-responsibilities-and-define-interfaces) |
| Control de cambios y tareas | Git/GitHub para código y documentación; Trello para Product Backlog, Sprints e iteraciones ADD. | [Organización GitHub](https://github.com/1ASI0657-2620-15987-G4); [Product Backlog](https://trello.com/invite/b/6a9f35b637f25ac414075cf7/ATTIf84a9d213de599cd378224b9c2fa3fe4F4197A6F/mi-tablero-de-trello) |
| Entorno de revisión | Docker, configuración de Railway, persistencia MySQL y conexión configurable desde Android. | [Dockerfile](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/blob/main/Dockerfile); [Railway](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/blob/main/TrackTruck.Platform.API/railway.toml); [Configuración de la app](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile/blob/main/README.md) |

<div style="page-break-after: always;"></div>

## Anexo B. Trazabilidad de contextos

La matriz relaciona los 17 bounded contexts de la arquitectura objetivo con sus historias de usuario, iteraciones ADD, grupos de pruebas previstos y servicios propuestos. Los nombres de los servicios representan el diseño arquitectónico; su presencia en esta tabla no implica que existan 17 despliegues independientes en el incremento actual.

| **Código** | **Contexto** | **Historias principales** | **Iteración ADD** | **Grupo de pruebas previsto** | **Servicio propuesto** |
| --- | --- | --- | --- | --- | --- |
| BC01 | Identity & Access | US46–US52 | 1 | TC01 | IdentityService |
| BC02 | Customer Management | US01–US02, US53 | 1–2 | TC02 | CustomerService |
| BC03 | Shipment Management | US54–US55 | 2 | TC03 | ShipmentService |
| BC04 | Warehouse Operations | US56–US57 | 2 | TC04 | WarehouseService |
| BC05 | Fleet Management | US03–US08, US23–US24 | 1 y 3 | TC05 | FleetService |
| BC06 | Maintenance Management | US58–US59 | 3 | TC06 | MaintenanceService |
| BC07 | Workforce Management | US60–US61 | 3 | TC07 | WorkforceService |
| BC08 | Time & Attendance | US62–US64 | 3 | TC08 | TimeAttendanceService |
| BC09 | Driver Safety & Compliance | US65 | 3 | TC09 | DriverComplianceService |
| BC10 | Dispatch Planning | US09, US11–US12, US25, US66–US70 | 3 | TC10 | DispatchPlanningService |
| BC11 | Trip Execution | US10, US13, US17, US26–US29, US71 | 4 | TC11 | TripExecutionService |
| BC12 | Tracking & Geolocation | US14–US16, US30–US34, US72–US73 | 4 | TC12 | TrackingService |
| BC13 | Incident Management | US18–US19, US35–US37 | 4 | TC13 | IncidentService |
| BC14 | Delivery Management | US74–US75 | 4 | TC14 | DeliveryService |
| BC15 | Billing & Payments | US76–US78 | 5 | TC15 | BillingService |
| BC16 | Operational History | US21–US22, US39–US42, US79 | 1 y 5 | TC16 | OperationalHistoryService |
| BC17 | Reporting & Analytics | US43–US45, US80 | 5 | TC17 | ReportingService |

Las US20 y US38 complementan la consulta del viaje y de los datos de Fleet mediante el marcador del dispositivo móvil. Los grupos TC18–TC27 se conservan como referencias de planificación para integraciones y atributos de calidad; no representan resultados de pruebas ejecutadas. Los requisitos no funcionales se relacionan con los QAS y las restricciones del Capítulo IV.

El detalle de las historias se consulta en [User Stories](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#32-user-stories) y su distribución temporal en [Product Backlog](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#34-product-backlog).

<div style="page-break-after: always;"></div>

## Anexo C. Estado del avance y continuidad del proyecto

El estado actualizado distingue los artefactos incorporados, las entregas finalizadas y el trabajo programado. Conforme al Product Backlog vigente, los Sprints 1 y 2 se encuentran finalizados; las historias restantes se distribuyen entre los Sprints 3, 4 y 5.

| **Apartado o entrega** | **Estado actualizado** | **Contenido y seguimiento** | **Referencia** |
| --- | --- | --- | --- |
| Student Outcome TB1 y AV2 | Documentado. | Se incorporaron aprendizajes y aportes por integrante para TB1 y AV2. | [Student Outcome](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#student-outcome) |
| 1.1.2 y 2.2.2 | Contenido incorporado. | Perfiles de los cinco integrantes y registro de siete entrevistas. | [Integrantes](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#112-perfiles-de-integrantes-del-equipo); [Entrevistas](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#222-registro-de-entrevistas) |
| 1.2.3.4 | Canvas documentado; figura disponible para revisión de coherencia. | Mantener la correspondencia entre la figura, el alcance vigente y las hipótesis H01–H07. | [Lean UX Canvas](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#1234-lean-ux-canvas) |
| 2.3, 3.1 y 3.3 | Figuras incorporadas. | User Personas, Empathy Maps, escenarios As-Is/To-Be e Impact Map. | [Figuras del Capítulo II](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/tree/feature/dazai/assets/images/chapter2); [Figuras del Capítulo III](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/tree/feature/dazai/assets/images/chapter3) |
| 3.4: Sprints 1 y 2 | Finalizados, según el estado registrado en el Product Backlog. | Conservar la relación entre las historias finalizadas y sus artefactos del backend y la app. | [Product Backlog](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#34-product-backlog) |
| 4.1.3–4.1.5 | Diagramas incorporados al informe. | Contexto, vistas UML y diseño de persistencia; su ubicación se detalla en el Anexo D. | [Figuras de arquitectura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/tree/feature/dazai/assets/images/chapter4) |
| 4.1.8.3–4.1.8.5 | Diseño y prototipos elaborados. | Wireframes, mock-ups, wireflows, user flows y prototipos de landing y aplicación móvil. | [Archivo de Figma](https://www.figma.com/design/vCqC47s66ZJhjitxluqHvS/Untitled?node-id=0-1&t=lRQvaAVcNTiV4ONG-1) |
| 4.3.1–4.3.5 | Cinco iteraciones ADD documentadas y tableros registrados. | Backlogs de diseño, decisiones, vistas y tableros de revisión de cada iteración. | [ADD Iterations](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#43-add-iterations) |
| 5.1.1 y 5.3.1.3 | Suites implementadas y documentadas. | Pruebas unitarias e integración del backend, pruebas instrumentadas Android y escenarios Gherkin. Los resultados de ejecución se registran con su entorno y versión. | [Pruebas unitarias](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/tree/main/TrackTruck.UnitTests); [Integración y Gherkin](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/tree/main/TrackTruck.IntegrationTests); [Pruebas Android](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile/tree/main/app/src/androidTest/java/com/tracktruck/app) |
| 5.1.2–5.1.4 | Patrones y evolución técnica documentados; Shared implementado. | Distinguir los componentes compartidos existentes del diseño de la biblioteca independiente y de los refactorings todavía propuestos. | [Shared](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/tree/main/TrackTruck.Platform.API/Shared); [Biblioteca](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#513-pattern-based-custom-software-library); [Refactoring](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#514-framework-pattern-driven-refactoring-report) |
| 5.2.1–5.2.4 | Repositorios y configuración documentados. | Configuración de ejecución backend, persistencia, compilación Android y acceso a la API. | [Configuración del backend](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/blob/main/README.md); [Configuración de la app](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile/blob/main/README.md); [Dockerfile](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/blob/main/Dockerfile) |
| 5.3.1.1–5.3.1.8 | Apartados del Sprint 1 documentados. | Backlog, desarrollo, pruebas, ejecución, contratos, despliegue, colaboración y Kanban. Mantener los registros operativos asociados a cada demostración. | [Sprint Backlog 1](https://trello.com/invite/b/6ae0a29f22ab3c2547e7db57/ATTI24f79af3e643afcc3b63eb4777bda328D4CF5C11/tracktruck-sprint-backlog-1); [Kanban del Sprint 1](https://trello.com/invite/b/6ac872b881eb3c6497f3555a/ATTIc0666f9e02553987528127d82e89c2cd65903E70/tracktruck-sprint-1-kanban); [Evidencias del Capítulo V](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/tree/feature/dazai/assets/images/chapter5) |
| Continuidad: Sprint 3 | Se realizará en el Sprint 3. | Entregas, historial de viajes e incidencias anteriores: US21, US22, US37, US39–US42, US74 y US75. | [Historias del Sprint 3](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#34-product-backlog) |
| Continuidad: Sprint 4 | Se realizará en el Sprint 4. | Cotización, comprobantes, pagos e historial consolidado: US76–US79. | [Historias del Sprint 4](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#34-product-backlog) |
| Continuidad: Sprint 5 | Se realizará en el Sprint 5. | Resumen de operaciones, dashboard e indicadores: US43–US45 y US80. | [Historias del Sprint 5](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#34-product-backlog) |

El avance funcional del backend y de la aplicación móvil se reporta cercano al 70 % según la estimación del equipo. Este indicador se mantiene separado del estado documental, la cobertura de pruebas y la disponibilidad del entorno. La evidencia operativa de cada entrega debe identificar versión de código, entorno, APK utilizado y resultado observado.

<div style="page-break-after: always;"></div>

## Anexo D. Guía de figuras de arquitectura

Las siguientes figuras están ubicadas en el repositorio del informe, rama `feature/dazai`. Cada fila permite abrir tanto el apartado correspondiente como el archivo de la figura.

| **Figura** | **Contenido o propósito** | **Apartado del reporte** | **Ubicación en el repositorio** |
| --- | --- | --- | --- |
| `context-diagram.png` | Contexto de TrackTruck, actores y sistemas externos. | [4.1.3](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#413-context-diagram) | [Ver figura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/assets/images/chapter4/context-diagram.png) |
| `activity-diagram.png` | Actividades y decisiones del proceso operacional. | [4.1.4](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#414-approach-driven-viewpoints-diagrams) | [Ver figura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/assets/images/chapter4/activity-diagram.png) |
| `state-diagram.png` | Estados y transiciones del modelo representado. | [4.1.4](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#414-approach-driven-viewpoints-diagrams) | [Ver figura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/assets/images/chapter4/state-diagram.png) |
| `class-diagram.png` | Entidades, relaciones y responsabilidades del modelo. | [4.1.4](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#414-approach-driven-viewpoints-diagrams) | [Ver figura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/assets/images/chapter4/class-diagram.png) |
| `database-diagram.png` | Diseño de persistencia y relaciones; distinguir FK locales y referencias entre contextos. | [4.1.5](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#415-relationalnon-relational-database-diagram) | [Ver figura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/assets/images/chapter4/database-diagram.png) |
| `iteration1-bounded-context-map.png` | Los 17 bounded contexts y sus relaciones de colaboración. | [4.3.1.6](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#4316-sketch-views-c4--uml-and-record-design-decisions) | [Ver figura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/assets/images/chapter4/iteration1-bounded-context-map.png) |
| `iteration1-c4-containers.png` | Contenedores de la arquitectura objetivo: app, gateway, servicios C#, broker y almacenamiento. | [4.3.1.6](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#4316-sketch-views-c4--uml-and-record-design-decisions) | [Ver figura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/assets/images/chapter4/iteration1-c4-containers.png) |
| `iteration1-uml-components.png` | Interfaces, puertos, adaptadores y dependencias de la estructura global. | [4.3.1.6](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#4316-sketch-views-c4--uml-and-record-design-decisions) | [Ver figura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/assets/images/chapter4/iteration1-uml-components.png) |
| `iteration2-c4-containers.png` | Colaboración entre Customer, Shipment, Warehouse y Dispatch. | [4.3.2.6](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#4326-sketch-views-c4--uml-and-record-design-decisions) | [Ver figura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/assets/images/chapter4/iteration2-c4-containers.png) |
| `iteration2-shipment-sequence.png` | Registro del envío, recepción, preparación y disponibilidad para despacho. | [4.3.2.6](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#4326-sketch-views-c4--uml-and-record-design-decisions) | [Ver figura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/assets/images/chapter4/iteration2-shipment-sequence.png) |
| `iteration3-c4-containers.png` | Planificación, motor IA interno, fuentes operativas y alternativas de ruta. | [4.3.3.6](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#4336-sketch-views-c4--uml-and-record-design-decisions) | [Ver figura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/assets/images/chapter4/iteration3-c4-containers.png) |
| `iteration3-dispatch-sequence.png` | Elegibilidad, mantenimiento, alternativas, fallback, reserva y aprobación. | [4.3.3.6](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#4336-sketch-views-c4--uml-and-record-design-decisions) | [Ver figura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/assets/images/chapter4/iteration3-dispatch-sequence.png) |
| `iteration4-c4-containers.png` | Relación entre app, Trip, Tracking, Incident, Delivery y Shipment. | [4.3.4.6](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#4346-sketch-views-c4--uml-and-record-design-decisions) | [Ver figura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/assets/images/chapter4/iteration4-c4-containers.png) |
| `iteration4-tracking-sequence.png` | Inicio, reportes de ubicación, incidencias, cierre del recorrido y entrega. | [4.3.4.6](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#4346-sketch-views-c4--uml-and-record-design-decisions) | [Ver figura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/assets/images/chapter4/iteration4-tracking-sequence.png) |
| `iteration5-c4-containers.png` | Billing, proveedores externos, Operational History y Reporting. | [4.3.5.6](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#4356-sketch-views-c4--uml-and-record-design-decisions) | [Ver figura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/assets/images/chapter4/iteration5-c4-containers.png) |
| `iteration5-billing-sequence.png` | Condición de cobro, comprobante, pago y reconciliación de reintentos. | [4.3.5.6](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#4356-sketch-views-c4--uml-and-record-design-decisions) | [Ver figura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/assets/images/chapter4/iteration5-billing-sequence.png) |
| `arquitectura-tracktruck-completa.png` | Vista general de la arquitectura de TrackTruck. | [Vista general](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#vista-arquitectónica-general-de-tracktruck) | [Ver figura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/assets/images/chapter3/arquitectura-tracktruck-completa.png) |

Las vistas de la arquitectura objetivo incluyen capacidades que pueden incorporarse por incrementos. Para evaluar una entrega, se contrastan con los componentes y la configuración de la versión de código revisada. Los archivos enlazados son las imágenes disponibles en el reporte; las fuentes editables se incorporarán junto a sus figuras cuando se versionen.

**Acceso general:** [Documento principal del reporte](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md) y [Figuras de arquitectura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/tree/feature/dazai/assets/images/chapter4).

<div style="page-break-after: always;"></div>

# Links

Índice de repositorios, diseños, tableros y evidencias registrados en el proyecto. Los enlaces de Trello corresponden a las invitaciones incluidas en el informe.

| **Recurso** | **Enlace o referencia** |
| --- | --- |
| Organización del proyecto | [LogiGo / TrackTruck en GitHub](https://github.com/1ASI0657-2620-15987-G4) |
| Informe: repositorio y rama | [tracktruck-report — feature/dazai](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/tree/feature/dazai) |
| Documento principal del informe | [README.md del reporte](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md) |
| Backend C# | [tracktruck-platform — main](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/tree/main) |
| Aplicación móvil | [tracktruck-mobile — main](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile/tree/main) |
| Landing page: código | [tracktruck-website — main](https://github.com/1ASI0657-2620-15987-G4/tracktruck-website/tree/main) |
| Diseños UX/UI y prototipos | [Landing page y aplicación móvil en Figma](https://www.figma.com/design/vCqC47s66ZJhjitxluqHvS/Untitled?node-id=0-1&t=lRQvaAVcNTiV4ONG-1) |
| Componentes compartidos del backend | [Shared](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/tree/main/TrackTruck.Platform.API/Shared) |
| Biblioteca BuildingBlocks: diseño | [Diseño de TrackTruck.BuildingBlocks](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#513-pattern-based-custom-software-library); componentes actuales en [Shared](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/tree/main/TrackTruck.Platform.API/Shared) |
| Product Backlog | [Tablero del Product Backlog](https://trello.com/invite/b/6a9f35b637f25ac414075cf7/ATTIf84a9d213de599cd378224b9c2fa3fe4F4197A6F/mi-tablero-de-trello) |
| Iteración ADD 1 | [Tablero de la Iteración 1](https://trello.com/invite/b/6ac84cc391ecbbd25f3fd0d3/ATTI97b4450368046dc64bf149328a4c1591125F1969/tracktruck-iteracion-1-diseno-de-arquitectura); [Iteración 1 en el informe](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#431-iteration-1-global-system-structure) |
| Iteración ADD 2 | [Tablero de la Iteración 2](https://trello.com/invite/b/6ac84e48b10b83160de2d45e/ATTI6f6e2e7b29b94f97f7810c8e1176bec35BBCC523/tracktruck-iteracion-2-shipment-warehouse-y-dispatch); [Iteración 2 en el informe](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#432-iteration-2-shipment-and-warehouse-operations) |
| Iteración ADD 3 | [Tablero de la Iteración 3](https://trello.com/invite/b/6ac85027fdd2ae7e47cb9609/ATTI1f9364609742d0282f64597493c0d70a633AD43E/tracktruck-iteracion-3-planificacion-inteligente-de-despachos); [Iteración 3 en el informe](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#433-iteration-3-intelligent-dispatch-planning-and-resource-assignment) |
| Iteración ADD 4 | [Tablero de la Iteración 4](https://trello.com/invite/b/6ac851ed986af29a616e9d68/ATTI3335c368a8c996bd1f7ac36a3f4afe5c251EDFB5/tracktruck-iteracion-4-seguimiento-de-viajes-y-entregas); [Iteración 4 en el informe](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#434-iteration-4-trip-execution-tracking-and-delivery) |
| Iteración ADD 5 | [Tablero de la Iteración 5](https://trello.com/invite/b/6ac8537744e9cde920dd169b/ATTI92be952d15cbe2a205313c3c7d3920c740483926/tracktruck-iteracion-5-facturacion-historial-y-reportes); [Iteración 5 en el informe](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#435-iteration-5-billing-operational-history-and-analytics) |
| Sprint Backlog 1 | [Tablero actualizado del Sprint Backlog 1](https://trello.com/invite/b/6ae0a29f22ab3c2547e7db57/ATTI24f79af3e643afcc3b63eb4777bda328D4CF5C11/tracktruck-sprint-backlog-1) |
| Kanban del Sprint 1 | [Tablero Kanban del Sprint 1](https://trello.com/invite/b/6ac872b881eb3c6497f3555a/ATTIc0666f9e02553987528127d82e89c2cd65903E70/tracktruck-sprint-1-kanban) |
| Sprint 1: evidencias del informe | [Sección del Sprint 1](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#531-sprint-1); [Evidencias del Capítulo V](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/tree/feature/dazai/assets/images/chapter5) |
| Sprint 2 / AV2: estado del avance | [Estado en el Product Backlog](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#34-product-backlog); [Registro TB1 y AV2](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#student-outcome) |
| Pruebas unitarias backend | [Pruebas unitarias](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/tree/main/TrackTruck.UnitTests) |
| Pruebas de integración y aceptación | [Integración y Gherkin](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/tree/main/TrackTruck.IntegrationTests) |
| Pruebas instrumentadas Android | [Pruebas Android](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile/tree/main/app/src/androidTest/java/com/tracktruck/app) |
| Configuración del backend y entorno de revisión | [Configuración del backend](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/blob/main/README.md); [Dockerfile](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/blob/main/Dockerfile); [Railway](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/blob/main/TrackTruck.Platform.API/railway.toml); [Arranque y health check](https://github.com/1ASI0657-2620-15987-G4/tracktruck-platform/blob/main/TrackTruck.Platform.API/Program.cs) |
| Compilación y versión del APK | [Compilación y versión Android](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile/blob/main/app/build.gradle.kts); [Configuración de la app](https://github.com/1ASI0657-2620-15987-G4/tracktruck-mobile/blob/main/README.md) |
| Evidencia de despliegue registrada | [Software Deployment Evidence](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/README.md#5316-software-deployment-evidence-for-sprint-review); [Captura del servicio MySQL](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/assets/images/chapter5/sprint1-deployment-evidence.png) |
| Figuras de arquitectura en el reporte | [Figuras de arquitectura](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/tree/feature/dazai/assets/images/chapter4); [Vista arquitectónica general](https://github.com/1ASI0657-2620-15987-G4/tracktruck-report/blob/feature/dazai/assets/images/chapter3/arquitectura-tracktruck-completa.png) |