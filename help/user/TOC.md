---
user-guide-title: Documentación de la edición B2B de Journey Optimizer
user-guide-description: Obtenga información acerca de la edición B2B de Adobe Journey Optimizer y cómo puede utilizarla para organizar los recorridos de la cuenta y de los grupos de compra mediante la IA generativa integrada y automatización líder del sector.
source-git-commit: d6d06ea60fad744b200e8c6ab19c16efe8a23d24
workflow-type: tm+mt
source-wordcount: '480'
ht-degree: 77%
---

# Guía del usuario de Journey Optimizer B2B Edition {#user}

+ [Documentación de Adobe Journey Optimizer B2B Edition](guide-overview.md)
+ [Notas de la versión](./release-notes/release-notes.md)
+ Introducción {#get-started}
  + [Información general de Journey Optimizer B2B Edition](about-journey-optimizer-b2b-edition.md)
  + Configuración del entorno {#admin-setup}
    + [Configurar lista de comprobación](./setup-ultimate.md)
    + [Espacios de nombres y esquemas](./data/namespaces-schemas.md)
    + [Selección de campo XDM](./admin/xdm-field-management.md)
    + [Campos y eventos de experiencia](./admin/configure-aep-events.md)
    + [Dominios de marca](./start/branding-domains.md)
    + [Seguimiento y envío de correo electrónico](./start/email-protocols.md)
    + [Configuración de correo electrónico](./start/email-setup.md)
    + [Acciones del recorrido de Marketo Engage](./admin/marketo-actions-connect.md)
    + [Administración de usuarios](./admin/user-management.md)
  + [Incorporación del usuario](./start/get-started.md)
  + [Inicio de sesión y página de inicio](home-page.md)
+ Datos {#data}
  + [Disponibilidad de datos y tiempo de sincronización](./data/data-availability-timing.md)
  + [Conjuntos de datos exportados](./data/aep-exported-datasets.md)
  + [Consultas de conjuntos de datos](./data/aep-query-examples.md)
+ Funciones de IA {#ai-capabilities}
  + [Información general](./ai-coworker/ai-overview.md)
  + [Habilitar acceso](./ai-coworker/enable-ai-access.md)
  + [Guía de preguntas](./ai-coworker/question-guidance.md)
  + [Puntuaciones por intención](./ai-coworker/intent-scores.md)
  + CX Enterprise Coworker {#coworker-skills}
    + [Información general](./agents/coworker-overview.md)
    + [Aptitudes de audiencia para personas y cuentas B2B](./agents/audience-skills-b2b.md)
    + [Aptitudes de recorrido para B2B](./agents/journey-skills.md)
+ Paneles inteligentes {#dashboards}
  + [Panel de perspectivas](./dashboards/intelligent-dashboard.md)
  + [Tablero de participación](./dashboards/engagement-dashboard.md)
  + [Panel de participación web](./dashboards/web-engagement-dashboard.md)
  + [Informe de rendimiento del correo electrónico](./dashboards/email-performance-dashboard.md)
  + [Panel de grupos de compra](./dashboards/buying-groups-dashboard.md)
  + [panel recorridos](./dashboards/journeys-dashboard.md)
+ administración de recorrido {#journeys}
  + [Recorridos de cuenta y persona](./journeys/journeys-overview.md)
  + [Creación y publicación de un recorrido](./journeys/create-publish-journey.md)
  + {hide-from-toc}[control de tráfico de Recorrido](./journeys/journey-traffic-control.md)
  + [reentrada de recorrido](./journeys/journey-re-entry.md)
  + {hide-from-toc}[nodos de Recorrido](./journeys/journey-nodes.md)
  + Nodos del recorrido {#journey-nodes}
    + [Público de cuenta](./journeys/account-audience-nodes.md)
    + [Público de la persona](./journeys/person-audience-nodes.md)
    + [Iniciar una acción](./journeys/action-nodes.md)
    + [Escuchar un evento](./journeys/listen-for-event-nodes.md)
    + [Dividir y combinar rutas](./journeys/split-merge-paths-nodes.md)
    + [Rutas divididas de variantes](./journeys/variant-split-paths-nodes.md)
    + [Siguiente mejor ruta](./journeys/next-best-path-node.md)
    + [Espera](./journeys/wait-nodes.md)
    + [Nodos externos](./journeys/external-nodes.md)
  + [Detalles del recorrido](./journeys/journey-details.md)
+ Contenido del recorrido {#journey-content}
  + Administración de marketing de canal {#channel-marketing}
    + [Resumen del consentimiento](./content/channels-consent-preferences.md)
    + [Alineación de exclusión de correo electrónico](./content/opt-out-alignment.md)
  + [Canal de SMS](./content/sms-authoring.md)
  + [Canal de WhatsApp](./content/whatsapp-authoring.md)
  + Canal de correo electrónico {#email-channel}
    + [Añadir un correo electrónico](./content/add-email.md)
    + [Optimización del tiempo de envío](./content/email-send-time-optimization.md)
    + [Creación del correo electrónico](./content/email-authoring.md)
    + [Generar contenido de correo electrónico](./content/generate-content-emails.md)
    + [Flujos de trabajo de GenStudio](./content/genstudio-email-workflow.md)
    + [Modo oscuro para el diseño del correo electrónico](./content/email-dark-mode.md)
    + [Plantillas gobernadas](./content/email-authoring-governance.md)
    + [Deduplicación de correo electrónico](./content/email-deduplication.md)
    + [Seguimiento de correo electrónico](./content/email-tracking-manage.md)
  + Canal web {#web-channel}
    + [Información general](./content/web-experiences.md)
    + [Diseño de experiencia web](./content/web-experience-design.md)
    + [Aplicaciones de una sola página](./content/web-single-page-applications.md)
  + [Tokens personalizados](./content/personalization-my-tokens.md)
+ Públicos {#audiences}
  + [Audiencias de Experience Platform](./audiences/account-audience-overview.md)
  + [Audiencias externas de destino](./audiences/target-external-audience.md)
  + [Audiencias coincidentes con cuentas de LinkedIn](./data/linkedin-account-matched-audiences.md)
  + [Campos XDM predeterminados](./admin/field-mapping.md)
  + [Perfiles de prueba](./audiences/test-profiles.md)
+ Cuentas {#accounts}
  + Grupos de compras {#buying-groups}
    + [Información general](./buying-groups/buying-groups-overview.md)
    + [Interés de la solución](./buying-groups/solution-interests.md)
    + [Plantillas de funciones](./buying-groups/buying-groups-role-templates.md)
    + [Funciones predeterminadas y personalizadas](./buying-groups/default-custom-roles.md)
    + [Datos de la función](./buying-groups/buying-group-role-insights.md)
    + Puntuación del grupo de compras {#scoring}
      + [Puntuaciones de participación](./buying-groups/engagement-scores.md)
      + [Puntuaciones de integridad](./buying-groups/completeness-scores.md)
    + [Fases del grupo de compras](./buying-groups/buying-group-stages.md)
    + [Creación de los grupos de compra](./buying-groups/buying-groups-create.md)
    + [Exportación de cuentas](./audiences/account-list-export.md)
    + [Perspectivas en CRM](./buying-groups/incrm-insights.md)
  + Listas de cuentas {#account-lists}
    + [Información general](./accounts/account-lists.md)
    + [Uso en recorridos](./accounts/account-lists-journeys.md)
  + Listas de personas {#people-lists}
    + [Información general](./audiences/people-lists.md)
    + [Listas de personas estáticas](./audiences/people-lists-static.md)
    + [Listas de personas dinámicas](./audiences/people-lists-dynamic.md)
    + [Uso en recorridos](./audiences/people-lists-journeys.md)
  + Experiencia en ventas {#sales-experience}
    + [Detalles de la cuenta](./accounts/account-details.md)
    + [Detalles del grupo de compras](./buying-groups/buying-group-details.md)
    + [Detalles de la persona](./accounts/person-details.md)
    + [Vinculación de CRM](./accounts/crm-linking.md)
+ Administración de contenido {#content-management}
  + Correos electrónicos {#emails}
    + [Trabajo con contenido multilingüe](./content/emails-list.md)
    + Vista previa y validación {#preview}
      + [Simular contenido](./content/email-simulate-content.md)
      + [Prueba de representación de correo electrónico](./content/email-test-rendering.md)
      + [Informe de spam](./content/email-spam-report.md)
    + [Colaboración por correo electrónico](./content/email-collaboration-tools.md)
  + Recursos {#assets}
    + [Información general](./content/assets-overview.md)
    + [Metadatos de C2PA](./content/c2pa-metadata.md)
    + Activos internos {#internal-dam}
      + [Uso de recursos internos](./content/internal-image-assets.md)
      + [Edición de imágenes con Adobe Express](./content/image-edit-adobe-express.md)
    + [Recursos de imágenes de Experience Manager](./content/aem-assets.md)
  + Plantillas {#templates}
    + [Gobernanza de contenido](./content/template-content-governance.md)
    + Plantillas de correo electrónico {#email-templates}
      + [Información general](./content/email-templates.md)
      + [Creación de plantilla de correo electrónico](./content/email-template-authoring.md)
      + [Edición avanzada de HTML](./content/email-template-advanced-html.md)
      + [Convertir imagen en plantilla](./content/email-template-image-convert.md)
    + Plantillas de la página de destino (beta) {#landing-page-templates}
      + [Información general](./content/landing-page-templates.md)
      + [Diseño de plantilla de la página de destino](./content/landing-page-template-design.md)
  + Fragmentos {#visual-fragments}
    + [Información general](./content/fragments.md)
    + [Creación de fragmentos](./content/fragment-authoring.md)
  + Formularios {#forms}
    + [Información general](./content/forms.md)
    + [Diseño de formulario](./content/form-design.md)
  + Páginas de aterrizaje {#landing-pages}
    + [Información general](./content/landing-pages.md)
    + [Crear y publicar](./content/landing-pages-create-publish.md)
    + [Diseño de la página de destino](./content/landing-page-design.md)
    + [Generar contenido de página de aterrizaje](./content/generate-content-landing-pages.md)
  + Herramientas de diseño de contenido {#content-design}
    + [Módulos de contenido](./content/content-modules.md)
    + [Componentes de estructura](./content/structure-components.md)
    + [Componentes de contenido](./content/content-components.md)
    + [CSS personalizado](./content/design-custom-css.md)
  + Marcas (Beta) {#brands}
    + [Información general](./content/brands-overview.md)
    + [Administrar y crear](./content/brands-manage-create.md)
    + [Modelos de IA generativa](./content/generative-ai-models.md)
  + [Temáticas de marca](./content/brand-themes.md)
  + [IA generativa para contenido](./content/generative-ai-content.md)
  + [Evaluación de contenido](./content/content-evaluation.md)
  + [Contenido condicional](./content/conditional-content.md)
  + [Accesibilidad de contenido](./content/accessible-content.md)
  + Personalización {#personalization}
    + [Información general](./content/personalization.md)
    + [Sintaxis de personalización](./content/personalization-syntax.md)
    + [Lista de funciones del asistente](./content/personalization-helper-functions.md)
    + [Generador de scripts (Beta)](./content/script-builder.md)
+ Administración {#admin}
  + [Gobernanza](./admin/governance.md)
  + [Administración de la privacidad](./admin/privacy-management.md)
  + [Asignación de persona](./admin/persona-mapping.md)
  + Configuraciones {#configurations}
    + [Repositorios de AEM Assets](./admin/configure-aem-repositories.md)
    + [Datos de intención](./admin/intent-data.md)
    + [Ponderación de puntuación de participación](./admin/engagement-score-weighting.md)
    + [Acciones externas](./admin/configure-external-actions.md)
    + {hide-from-toc}[Configurar flujos de datos para la colección de eventos](./data/aep-event-collection.md)
  + Canales {#channels}
    + [Configuraciones de correo electrónico](./admin/configure-channels-emails.md)
    + [Configuración de SMS](./admin/configure-channels-sms.md)
    + [Configuraciones de WhatsApp](./admin/configure-channels-whatsapp.md)
    + [Configuraciones del canal web](./admin/configure-channels-web.md)
    + [Configuraciones de página de aterrizaje](./admin/configure-channels-landing-pages.md)
    + [Configuraciones de Forms](./admin/configure-channels-forms.md)
