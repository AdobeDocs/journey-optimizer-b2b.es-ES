---
title: Panel de información general de participación
description: Comprenda cómo la actividad y los filtros determinan los recuentos comprometidos y no comprometidos de cuentas, grupos de compra y personas en el panel Información general de participación.
feature: Dashboards, Engagement
role: User
exl-id: 46363ed8-755a-4368-b53c-0b3629b64934
autotag-review: 2026-03-30T22:44:41.871Z
TQID: 'https://experienceleague.adobe.com/kPDEmNYLphx3OIt8Q7LmK3Ofjsj9Gl8giNQ2aTh9H-0'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: afadf741-c5fe-42cd-8013-23bb6ff2d1bc
    internal-label: Buying Groups
  - id: f979fe0e-02fe-4599-b492-7b3df1d4e7dc
    internal-label: Intelligent Insights
  - id: 7da10825-0f0b-5df3-8450-465ae8d76951
    internal-label: Dashboards
subfeature_v2:
  - id: d5e018de-9479-48a8-96a8-176c73166631
    internal-label: Engagement
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
source-git-commit: 0bc88b797fe052d0e103d556c3dbacf1c651f558
workflow-type: tm+mt
source-wordcount: '693'
ht-degree: 5%
---
# Panel de información general de participación

Use el panel Información general de participación en [!DNL Adobe Journey Optimizer B2B Edition] para supervisar la participación en cuentas, grupos de compra y personas. Los gráficos de anillo resumen el estado de la participación y los gráficos de líneas muestran los cambios con el tiempo.

Para acceder al _panel de participación_, seleccione el elemento **[!UICONTROL panel]** en el panel de navegación izquierdo. A continuación, seleccione la pestaña **[!UICONTROL Participación]** en la parte superior de la página.

<!-- To generate a shareable PDF of your current view, click **[!UICONTROL Export]** at the top-right corner of the page. To engage with the data, use the action menu in the top-right corner. -->

![Panel de participación](./assets/engagement-dashboard.png){width="800" zoomable="yes"}

## Reglas de población de panel {#dashboard-population}

El panel cuenta cuentas distintas, grupos de compra y personas con una actividad que coincide con el intervalo de fechas y los filtros de atributos seleccionados. Los recuentos excluyen los registros eliminados y requieren las relaciones activas relevantes.

Los registros coincidentes se clasifican de la siguiente manera:

* **[!UICONTROL Participado]**: Registros con al menos una actividad de participación entrante que cumpla los requisitos durante el período de informe seleccionado.
* **[!UICONTROL No comprometido]**: Registros con actividad coincidente pero sin actividad de participación entrante correspondiente durante ese período.

El recuento [!UICONTROL No comprometido] no incluye todos los registros inactivos de la base de datos. Un registro debe tener una actividad que coincida con el intervalo de fechas seleccionado y filtros para aparecer en cualquiera de las categorías.

Estas clasificaciones son independientes de [puntuaciones de participación](../buying-groups/engagement-scores.md), que utilizan actividades y funciones ponderadas para calcular puntuaciones numéricas. El tablero utiliza una actividad correspondiente durante el periodo del informe, no un umbral de puntuación numérica.

A diferencia del [panel de participación web](./web-engagement-dashboard.md), que cuenta las vistas de página, este panel cuenta registros distintos con actividad coincidente. Los dos paneles miden diferentes aspectos de la participación, por lo que sus totales no son directamente comparables.

## Participación por cuentas / grupo de compra / personas {#engagement-accounts-buying-groups-people}

Los gráficos de círculos dividen las cuentas coincidentes, los grupos compradores o las personas en las categorías [!UICONTROL Participado] y [!UICONTROL No comprometido]. La figura central muestra el recuento total de registros coincidentes para ese gráfico.

![Participación de cuentas y personas](assets/engagement-accounts.png){width="500"}

## Cuentas / comprar grupos / personas comprometidas a lo largo del tiempo {#engagement-over-time}

Estos gráficos de líneas muestran recuentos de cuentas, grupos de compra o personas coincidentes a lo largo del tiempo. Las líneas separadas muestran los registros [!UICONTROL Participado] y [!UICONTROL No comprometido]. Pase el ratón sobre una línea para ver el recuento de una fecha determinada.

![Participación por cuentas y por personas a lo largo del tiempo](assets/engagement-accounts-over-time.png){width="500"}

## Filtrado de datos {#filter-data}

Puede filtrar los datos mostrados por intervalo de fechas y atributos.

### Filtro de intervalo de fechas {#date-range-filter}

Use el _[!UICONTROL filtro de intervalo de fechas]_ en la parte superior derecha para filtrar los datos según el intervalo de fechas.

![Filtrar los datos mostrados por intervalo de fechas](./assets/engagement-date-filter.png){width="380"}

Para el intervalo **[!UICONTROL Custom]**, haga clic en el icono _Calendario_ ( ![Icono del calendario](../assets/do-not-localize/icon-calendar.svg) ) para especificar una fecha de inicio y una de finalización. La fecha de finalización toma como valor predeterminado el día actual.

![Filtrar los datos mostrados por atributos](./assets/engagement-date-filter-custom.png){width="380"}

### Filtro de atributos {#attribute-filter}

Haga clic en el icono _Filtro_ ( ![Icono de filtro](../assets/do-not-localize/icon-filter.svg) ) en la parte superior izquierda para filtrar los datos mostrados mediante cualquiera de estos atributos:

* Interés de la solución
* Tipo de participación
* Región
* Industria
* Función de abonado del grupo de compras

![Filtrar los datos mostrados por atributos](./assets/engagement-dashboard-filters.png){width="500"}

Select tantos valores para cada atributo como desee usar para filtrar los datos y haga clic en **[!UICONTROL Aplicar]**.

## Interactúe con los datos {#engage-with-data}

Para interactuar con los datos, usa el menú _Más_ ( **...** ) en la parte superior derecha de cada gráfico.

![Datos del panel de participación - menú de acción](assets/engagement-action-menu.png){width="300"}

### Explorar en profundidad {#drill-through}

Para un gráfico circular, elige **[!UICONTROL Obtener detalles]** para obtener un análisis detallado de los datos de participación de cada grupo.

Los filtros globales (intervalo de fechas y atributos) aplicados al panel se transfieren. Haga clic en el icono _Filtro_ ( ![Icono de filtro](../assets/do-not-localize/icon-filter.svg) ) en la parte superior izquierda para [cambiar los filtros de atributo](#filter-data) para la vista de obtención de detalles. Use el selector de intervalo de fechas en la parte superior derecha para [cambiar el intervalo de fechas](#date-range-filter) para la vista de obtención de detalles.

![Obtener detalles para acceder a los datos del gráfico](./assets/engagement-buying-groups-drill-through.png){width="700" zoomable="yes"}

| Participación por cuentas | Participación por grupos de compras | Participación por personas |
| ---------------------- | --------------------------- | -------------------- |
| <li>Nombre de cuenta <li>Estado <li>Personas comprometidas (número)<li>Actividades de participación (número) <li>Último compromiso (fecha) | <li>Grupo de compras <li>Cuenta <li>Interés de la solución <li>Estado <li>Actividades de participación (número) | <li>Nombre <li>Estado <li>Correo electrónico (dirección) <li>Actividades de participación (número) <li>Último compromiso (fecha) |

Puede hacer clic en el icono de menú _Más_ ( **...** ) en la parte superior derecha y elegir **[!UICONTROL Ver más]** para [ver datos y perspectivas ampliados](#view-more).

### Ver más {#view-more}

Elija **[!UICONTROL Ver más]** para obtener datos y perspectivas ampliados.

![Participación de cuentas y personas](./assets/engagement-buying-groups-time-view-more.png){width="700" zoomable="yes"}

Según el gráfico, hay datos ampliados para lo siguiente:

| Participación por cuentas / comprar grupos / personas | Cuentas/grupos de compra/personas comprometidas a lo largo del tiempo |
| ----------------------------------------------- | -------------------------------------------------- |
| <li>Comprometido <li>Sin participación | <li>Fecha <li>Cuentas / Grupos de compra / Personas (número) <li>Comprometido/No comprometido |

Para copiar los datos extendidos, haga clic en **[!UICONTROL Descargar CSV]** en la parte superior derecha.
