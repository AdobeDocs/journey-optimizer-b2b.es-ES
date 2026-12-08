---
title: Administración de campos XDM
description: Utilice la administración de campos XDM para controlar los datos disponibles para Journey Optimizer B2B edition.
feature: Data Management, Integrations
role: User
exl-id: 4f0f2c79-3831-47ab-b5ed-d5534be000d5
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: c8f3fb27-3167-48ac-a66a-fa4bc3f58dda
    internal-label: Integrations
  - id: f2da1b69-6919-4386-a5d2-9c7b5c9033db
    internal-label: Data management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b23e006f-0a29-4f1d-8fd0-77aa56f3d12b
    internal-label: Data modeling
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
autotag-review: 2026-03-27T22:30:01.860Z
TQID: https://experienceleague.adobe.com/csxH8-xWFB4SJT7s5Omra8tNnz4VsiJuNr3Ujzt-YC4
source-git-commit: d2a9548d3dd6c9b5e7b372399585d9586afe2091
workflow-type: tm+mt
source-wordcount: '1327'
ht-degree: 61%
---
# Administración de campos XDM

Los campos XDM (Experience Data Model) son elementos de esquema que proporcionan datos a la aplicación [!DNL Journey Optimizer B2B Edition]. Utilice campos XDM como filtros y restricciones en nodos de recorrido, grupos de compra y para funciones de contenido, como personalización de correo electrónico y contenido condicional.

Los esquemas definen campos basados en perfiles XDM estándar. Las configuraciones XDM estándar incluyen Perfil individual, Cuenta empresarial y Evento de experiencia. Los esquemas relacionales también definen campos que permiten modelar datos estructurados de manera similar a las bases de datos relacionales tradicionales.

Los esquemas de Adobe Experience Platform (AEP) suelen contener muchos campos en jerarquías complejas. Recorrer los árboles de esquema XDM lleva tiempo. La administración de campos XDM optimiza la selección de campos al mostrar solo los campos relevantes para los recorridos, los grupos de compra y la personalización.  Los administradores habilitan estos campos para usarlos en Journey Optimizer B2B edition, incluidos los que son de solo lectura o editables.

Los administradores que comprenden XDM y colaboran con los ingenieros de datos o las partes interesadas en el modelado de datos de la plataforma de datos del cliente (CDP) B2B, siguen los siguientes pasos para configurar los campos XDM de [!DNL Journey Optimizer B2B Edition].

## Acceso a configuraciones de XDM

1. En el panel de navegación izquierdo, elija **[!UICONTROL Administración]** > **[!UICONTROL Configuración]**.

1. Haga clic en **[!UICONTROL Configuraciones de XDM]** en el panel intermedio.

   * Utilice las fichas **[!UICONTROL Estándar]** y **[!UICONTROL Relacional]** para agregar nuevos campos y hacer que estén disponibles en Journey Optimizer B2B edition.

   * Use la ficha **[!UICONTROL Eventos]** para [seleccionar eventos de experiencia de AEP específicos y sus campos asociados](./configure-aep-events.md) para usarlos en los nodos de eventos de recorrido.

## Tipos de campo y límites admitidos {#field-types-limits}

[!DNL Journey Optimizer B2B Edition] asigna cada campo XDM que seleccione a un tipo de campo compatible. El tipo de destino puede tener un límite más estricto que el esquema XDM. Por ejemplo, un campo de cadena XDM no tiene un límite de longitud predeterminado, pero [!DNL Journey Optimizer B2B Edition] limita los valores de cadena a 255 o 2000 caracteres.

En la tabla siguiente se enumeran los tipos XDM admitidos y los límites aplicables a sus valores:

| Tipo de XDM | Tipo de Journey Optimizer B2B Edition | Límite |
| --- | --- | --- |
| Cadena | Cadena | 255 caracteres para [campos XDM predeterminados](./field-mapping.md). 2000 caracteres para otros campos administrados. |
| Número (doble) | Flotante | Los valores decimales se pueden redondear. |
| Entero, largo, corto, byte | Entero | De -2.147.483.648 a 2.147.483.647 |
| Booleano | Booleano | `true` o `false` |
| Fecha | Fecha | De 1000 a 9999 |
| Fecha/Hora | Fecha/Hora | De 1000 a 9999 |

No se admiten los tipos de objeto, asignación y matriz. Los campos de enumeración utilizan el límite de su tipo subyacente. Por ejemplo, un campo de enumeración de cadena utiliza el límite de cadena.

Para los atributos de cadena personalizados de persona, se recortan los valores superiores a 2000 caracteres. La sincronización de cuenta y oportunidad rechaza los valores por encima del límite con el error 610.

## Selecciones de campos

>[!IMPORTANT]
>
>Puede actualizar la selección de campos en cualquier momento seleccionando nuevos campos o anulando la selección de los campos que ya no necesite. Cuando publica un recorrido con este esquema, bloquea la estructura del esquema. No se admite la eliminación o el cambio de nombre del esquema, la adición de nuevos campos o el cambio de tipos de campos, lo que podría provocar errores de recorrido.

Utilice la siguiente guía para realizar selecciones de campo:

* Solo campos de Select con [tipos de campo admitidos](#field-types-limits), y asegúrese de que sus valores se mantengan dentro de los límites de cada tipo.
* Solo puede agregar campos nuevos después de utilizar un esquema en un recorrido.
* Eliminar, cambiar el nombre o los tipos de campo pueden causar problemas de funcionalidad de recorrido. Tenga cuidado al manipular esquemas.
* No cambie el nombre ni elimine esquemas, ni modifique claves en esquemas relacionales.

### Esquemas estándar

En la ficha _[!UICONTROL Estándar]_, puede editar _Campos administrados_ y _Campos actualizables_ para las clases estándar:

* Los campos administrados aparecen en los recorridos, los grupos de compra y las funciones de personalización.
* Los campos actualizables sirven como restricciones para los nodos de recorrido _Actualizar perfil de cuenta_ y _Actualizar perfil de persona_.

![Pestaña de clases estándar que muestra la configuración XDM](./assets/xdm-standard.png){width="600" zoomable="yes"}

La lista incluye dos clases:

* **[!UICONTROL Perfil individual de XDM]**
* **[!UICONTROL Cuenta empresarial de XDM]**

La información de clase mostrada incluye:

* Número de campos administrados
* Número de campos actualizables
* Hora de la última actualización

Para seleccionar campos del esquema de unión, haga clic en el nombre de clase para abrir el cuadro de diálogo de selección Campos administrados. O bien, haga clic en el _menú Más_ (**...**) y elija entre los campos Managed y Updatable.

![Haga clic en el icono del menú Más para elegir entre campos administrados y campos actualizables](./assets/xdm-classes-standard-more-menu.png){width="550" zoomable="yes"}

>[!NOTE]
>
>Un campo debe ser _Administrado_ antes de que pueda ser _Actualizable_. Los _campos actualizables_ que seleccione deben existir en el esquema proporcionado por el usuario. Es posible que el esquema no incluya campos obligatorios, excepto para los campos definidos por el sistema.

#### Campos administrados

Al elegir **[!UICONTROL Campos administrados]**, el cuadro de diálogo _Seleccionar campos_ enumera todos los campos configurables.

1. Select hasta 100 campos para cada esquema XDM.

   Utilice el campo _[!UICONTROL Buscar]_ para filtrar la lista mostrada por nombre. Use el control deslizante **[!UICONTROL Mostrar solo los campos seleccionados]** para revisar las selecciones actuales.

   ![Cuadro de diálogo de selección de campos administrados para esquemas XDM estándar que muestran opciones de campos configurables](assets/xdm-standard-managed-fields.png){width="450" zoomable="yes"}

1. Haga clic en **[!UICONTROL Guardar]** para confirmar las selecciones.

#### Campos actualizables

Para elegir qué campos se modifican mediante las acciones de recorrido **[!UICONTROL Actualizar perfil de cuenta]** o **[!UICONTROL Actualizar perfil de persona]**, establezca los campos actualizables.

Antes de configurar campos actualizables, deben residir en un conjunto de datos personalizado. Para ver un tutorial del flujo de trabajo del conjunto de datos personalizado, consulte [Crear conjuntos de datos e ingerir datos](https://experienceleague.adobe.com/es/docs/journey-optimizer-learn/tutorials/data-management/create-datasets-and-ingest-data#){target="_blank"}, y use la opción **[!UICONTROL Crear conjunto de datos a partir del esquema]**. Este conjunto de datos se utiliza para aislar campos actualizables. Todos los campos actualizables deben estar en este conjunto de datos.

>[!IMPORTANT]
>
>Protecciones para campos actualizables:
>
>* Esquemas: el esquema debe utilizar la identidad principal de la persona B2B (`b2b.personKey.sourceKey`). En la clase Perfil individual de XDM, cualquier campo requerido en el esquema debe estar definido por el sistema, como `identityMap` o `personID`.
>* Conjuntos de datos: no utilice un conjunto de datos que ya esté en uso para otro propósito. Se recomienda crear conjuntos de datos específicos para almacenar campos actualizables. Utilice un conjunto de datos independiente para cada esquema XDM.

Cree un conjunto de datos para Perfil individual y otro para Cuenta empresarial. Seleccione cada nuevo conjunto de datos durante el proceso de configuración:

1. Para **[!UICONTROL Conjuntos de datos]**, seleccione el nuevo origen de datos que creó.

1. Elija los campos del conjunto de datos seleccionado.

   ![Cuadro de diálogo para seleccionar campos actualizables de conjuntos de datos en la configuración de esquema XDM](./assets/xdm-select-updateable.png){width="450" zoomable="yes"}

1. Haga clic en **[!UICONTROL Guardar]** para aplicar los cambios.

### Esquemas relacionales

Los esquemas relacionales permiten crear clases de datos personalizadas. Con acceso a varios conjuntos de datos, puede crear clases adaptadas específicamente a sus necesidades de datos. Use [esquemas relacionales](https://experienceleague.adobe.com/es/docs/experience-platform/xdm/schema/relational#) para entidades comerciales, como compras, licencias y registros de eventos, en las decisiones de recorrido y la personalización del correo electrónico. Puede seleccionar hasta 20 esquemas y hasta 50 campos por esquema.

Existen varias funciones que admiten el uso de los campos y esquemas relacionales configurados:

* [Personalización de contenido](../content/personalization.md#custom-datasets)
* [Recorrido de decisiones (rutas divididas)](../journeys/split-merge-paths-nodes.md#custom-data-filtering)
* [Funciones de grupo de compra](../buying-groups/buying-groups-role-templates.md#add-the-template-roles) (solo persona B2B)

>[!NOTE]
>
>Actualmente, esta función admite casos de uso de objetos personalizados relacionados con cuentas y personas, y tiene previsto admitir más casos de uso de objetos estándar en el futuro.

Puede crear esquemas relacionales mediante el editor de esquemas (vaya a **[!UICONTROL Administración de datos]** > **[!UICONTROL Esquemas]** en el panel de navegación izquierdo).

>[!BEGINSHADEBOX]

**Requisitos de esquema**

Al [crear un esquema para utilizarlo con [!DNL Journey Optimizer B2B Edition]](https://experienceleague.adobe.com/es/docs/platform-learn/tutorials/schemas/create-schemas-for-b2b-data), se requieren los siguientes valores de configuración:

* Comportamiento: Registro
* Segmentación: habilitada
* Tipo de relación: varios a uno
* Esquema de referencia: Cuenta B2B o Persona B2B
* Campos obligatorios: Clave principal, clave externa y descriptor de versión
* Conjunto de datos asociado: definido y asignado al esquema

>[!ENDSHADEBOX]

Para seleccionar campos de esquema relacional para usarlos en [!DNL Journey Optimizer B2B Edition]:

1. Seleccione la pestaña **[!UICONTROL Relacional]** para ver los esquemas.

   ![La pestaña Esquemas relacionales del Editor de esquemas muestra campos de entidad empresarial para Adobe Journey Optimizer B2B edition](assets/xdm-relational.png){width="600" zoomable="yes"}

1. Haga clic en **[!UICONTROL Seleccionar esquema XDM relacional]**.

   >[!NOTE]
   >
   >En esta versión de la funcionalidad beta, solo se admiten _objetos personalizados de cuenta y personas varios a uno_.

1. Seleccione un esquema relacional y haga clic en **[!UICONTROL Siguiente]**.

   ![Seleccionar un esquema relacional en el cuadro de diálogo](./assets/xdm-classes-relational-select-schema-dialog.png){width="500" zoomable="yes"}

1. Introduzca un área de nombres o utilice la predeterminada. Haga clic en **[!UICONTROL Next]**.

   Solo puede establecer el área de nombres una vez y no puede revertir esta acción.

   ![El espacio de nombres predeterminado en el cuadro de diálogo Crear espacio de nombres](./assets/xdm-classes-relational-create-namespace.png){width="400" zoomable="yes"}

1. Revise los campos de esquema relacional.

   Haga clic en el icono _Información_ ![Icono de información](../assets/do-not-localize/icon-info-light.svg) para ver los metadatos del campo.

1. Seleccione los campos que desea habilitar para recorridos y personalización.

   La plataforma selecciona automáticamente los siguientes campos obligatorios:

   * Clave extranjera
   * Clave principal
   * Descriptor de versión

   Utilice el campo _[!UICONTROL Buscar]_ para filtrar la lista mostrada por nombre. Use el control deslizante **[!UICONTROL Mostrar solo los campos seleccionados]** para revisar las selecciones actuales.

   ![Seleccionar campos para el esquema relacional en el cuadro de diálogo](./assets/xdm-classes-relational-select-schema-fields.png){width="500" zoomable="yes"}

1. Haga clic en **[!UICONTROL Guardar]**.
