---
title: Tablero de participación web
description: Analice el comportamiento de los visitantes web con análisis de vistas de página, perspectivas regionales y segmentación industrial para informar su estrategia de contenido.
feature: Dashboards, Landing Pages
level: Beginner
role: User
exl-id: 9d067d68-fd35-4b1e-9f23-7fbb6c33ad75
autotag-review: 2026-03-30T22:41:52.137Z
TQID: 'https://experienceleague.adobe.com/Uq-9dwXH-k9Y0jmVDXoSfI29i-8gw384J8dXTG07EZk'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: f979fe0e-02fe-4599-b492-7b3df1d4e7dc
    internal-label: Intelligent Insights
  - id: 7da10825-0f0b-5df3-8450-465ae8d76951
    internal-label: Dashboards
  - id: e666e996-b2cf-4c45-8fc2-1c625212abab
    internal-label: Content management
subfeature_v2:
  - id: a96755d6-1f54-4f3f-a971-d31f83705ab7
    internal-label: Landing pages
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 33d5362f38ad8230c124c787ec99f70ce63447c4
workflow-type: tm+mt
source-wordcount: '605'
ht-degree: 13%
---
# Panel de participación web

Utilice el panel de participación web de [!DNL Adobe Journey Optimizer B2B Edition] para comprender cómo los visitantes interactúan con las páginas web. Revise las vistas de página, la cuota de vistas de visitantes conocidos y desconocidos, y la actividad por región de cuenta e industria.

Para acceder al _panel de participación en la web_, seleccione el elemento **[!UICONTROL panel]** en el panel de navegación izquierdo. A continuación, seleccione la pestaña **[!UICONTROL Participación web]** en la parte superior de la página.

![Panel de participación web](./assets/web-engagement-dashboard.png){width="700" zoomable="yes"}

## Población de panel {#dashboard-population}

El tablero cuenta las vistas de página, incluidas las vistas repetidas por el mismo visitante. Los totales de vistas de página son recuentos de actividad, no de visitantes únicos. Los porcentajes de visitantes conocidos y desconocidos representan la cuota de cada grupo en las vistas de página.

Los gráficos de región de cuenta y sector requieren una asociación de cuenta activa. Es posible que no incluyan todas las vistas que se muestran en [Vistas de página principales](#top-page-views).

A diferencia del [tablero Información general de participación](./engagement-dashboard.md), que cuenta cuentas distintas, grupos compradores y personas con actividad coincidente, este tablero mide el volumen de actividad web. Los dos paneles miden diferentes aspectos de la participación, por lo que sus totales no son directamente comparables.

## Filtrado de datos {#filter-data}

Haga clic en el icono _Filtro_ ( ![Icono de filtro](../assets/do-not-localize/icon-filter.svg) ) en la parte superior izquierda para filtrar los datos mostrados mediante cualquiera de los atributos siguientes:

* **[!UICONTROL Región de la cuenta]**: filtra los datos por una o más regiones geográficas seleccionadas que están asociadas a cuentas.
* **[!UICONTROL Sector de la cuenta]**: filtra los datos según una o más clasificaciones del sector seleccionadas asociadas a las cuentas.
* **[!UICONTROL Intervalo de fechas]**: filtra los datos por el intervalo de fechas seleccionado. El intervalo predeterminado es la fecha actual.

![Filtrar los datos mostrados por atributos](./assets/web-engagement-dashboard-filters-dialog.png){width="500"}

Select tantos valores para cada atributo como desee usar para filtrar los datos y haga clic en **[!UICONTROL Aplicar]**.

## [!UICONTROL Vistas de la página principal] {#top-page-views}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_top_page_views"
>title="Vistas de la página principal"
>abstract="Las páginas vistas con más frecuencia en su sitio web, esto le ayuda a identificar qué contenido genera la mayor cantidad de tráfico."

Esta tabla muestra las 10 páginas web más visitadas, lo que le ayuda a identificar qué contenido es el más popular entre los visitantes. Los datos incluyen:

| Columna | Descripción |
| ------ | ----------- |
| Nombre de la página | Nombre o título de la página web. |
| Vistas totales | Número total de veces que se vio la página, incluidas las vistas repetidas del mismo visitante. |
| Visitantes conocidos (%) | El porcentaje de vistas de página que se atribuyen a visitantes conocidos (identificados). |
| Visitantes desconocidos (%) | El porcentaje de vistas de página atribuido a visitantes desconocidos (anónimos). |

![Tabla de vistas de página principales](./assets/web-engagement-dashboard-top-page-views.png){width="650" zoomable="yes"}

## [!UICONTROL Vistas de página por región de cuenta] {#page-views-by-region}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_page_views_by_region"
>title="Vistas de página por región de cuenta"
>abstract="Recuentos de vistas de página por la región geográfica de las cuentas asociadas activamente."

Esta visualización muestra los recuentos de vistas de página por región de cuenta para las vistas con una asociación de cuenta activa. Utilícela para comparar la actividad web entre regiones. Pase el ratón sobre una barra del gráfico para ver los siguientes detalles:

* Nombre de la región de cuenta
* Recuento de vistas de página

![Vistas de página por región de cuenta](./assets/web-engagement-dashboard-page-views-by-account-region.png){width="500" zoomable="yes"}

## [!UICONTROL Vistas de página por sector de la cuenta] {#page-views-by-industry}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_page_views_by_industry"
>title="Vistas de página por sector de la cuenta"
>abstract="Recuentos de vistas de página por la clasificación del sector de las cuentas asociadas activamente."

Esta visualización muestra los recuentos de vistas de página por sector de cuenta para las vistas con una asociación de cuenta activa. Utilícelo para comparar la actividad web entre industrias. Pase el ratón sobre una barra del gráfico para ver los siguientes detalles:

* Nombre del sector de la cuenta
* Recuento de vistas de página

![Vistas de página por sector de la cuenta](./assets/web-engagement-dashboard-page-views-by-account-industry.png){width="500" zoomable="yes"}

## Interactúe con los datos {#engage-with-data}

Para interactuar con los datos, use _Más_ (**...**) en la parte superior derecha de cada gráfico y elija **[!UICONTROL Ver más]** para ver datos y perspectivas ampliados.

La ventana emergente que se muestra incluye un gráfico y una tabla que muestran el desglose de los datos.

Para descargar los datos, haga clic en **[!UICONTROL Descargar CSV]** en la parte superior derecha de la tabla de datos.

![Tabla de vistas de la página principal Ver más elemento emergente: haga clic en Descargar CSV](./assets/web-engagement-dashboard-top-page-views-view-more.png){width="700" zoomable="yes"}
