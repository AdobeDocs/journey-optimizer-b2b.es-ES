---
title: Alinear las exclusiones de correo electrónico con [!DNL Marketo Engage]
description: Aprenda a mantener las cancelaciones de suscripción de correo electrónico alineadas entre [!DNL Journey Optimizer B2B Edition], [!DNL Experience Platform] y una instancia de producción [!DNL Marketo Engage].
feature: Setup, Channels
role: Admin, User
autotag-review: '2026-10-06T17:03:28.864Z'
TQID: 'https://experienceleague.adobe.com/u8z1-RuRtIAz1Ejr2hE5hT7-h4BziipgnhVYar50Bzo'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: 4515ee43-e3ce-55db-9ba1-60b2b42b9d75
    internal-label: Privacy
  - id: a4b836d9-ffdd-4df3-a62a-f78b830cf059
    internal-label: Journeys
  - id: d77af7eb-afc3-53f3-a50c-dabc0d05ecfd
    internal-label: Channels
  - id: f01b5556-e951-40ba-8625-2e3001864f2b
    internal-label: Communication channels
subfeature_v2:
  - id: ff0c35fa-aa7e-4050-a37c-198fcacd09e6
    internal-label: Email channel
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: bf630917cb9c6c5542dcbde3f9fd5707c87ca636
workflow-type: tm+mt
source-wordcount: '1219'
ht-degree: 1%
---
# Alinear las exclusiones de correo electrónico con [!DNL Marketo Engage] {#align-opt-outs}

Si también usa una instancia de producción [!DNL Marketo Engage], puede mantener las exclusiones de correo electrónico (cancelaciones de suscripción) alineadas entre [!DNL Journey Optimizer B2B Edition], [!DNL Experience Platform] y [!DNL Marketo Engage]. Una persona que cancela la suscripción en un sistema se suprime en todos ellos. Una instancia de producción [!DNL Marketo Engage] es opcional, por lo que esta página se aplica solamente si utiliza una. Para obtener información sobre cómo [!DNL Journey Optimizer B2B Edition] evalúa el consentimiento al enviar, consulte [Preferencias de consentimiento](./channels-consent-preferences.md).

## Sistemas implicados {#align-systems}

| Sistema | Función en la alineación de exclusión |
| --- | --- |
| [!DNL Experience Platform] ([!DNL Real-Time CDP]) | Almacén de perfiles y origen de verdad de [!DNL Journey Optimizer B2B Edition]. Contiene el atributo de consentimiento que actualizan todas las fuentes. |
| [!DNL Journey Optimizer B2B Edition] | Envía un correo electrónico y captura las cancelaciones de suscripción mediante un evento de cancelación de suscripción de correo electrónico. |
| [!DNL Marketo Engage] instancia aprovisionada para [!DNL Journey Optimizer B2B Edition] | Una instancia en segundo plano que activa la entrega de correo electrónico y los flujos de trabajo de [!DNL Journey Optimizer B2B Edition]. No está orientado al cliente y no lo utiliza directamente. |
| Instancia de producción [!DNL Marketo Engage] | Su instancia principal [!DNL Marketo Engage]. Puede ejecutar acciones activadas desde [!DNL Journey Optimizer B2B Edition], pero no comparte datos con [!DNL Journey Optimizer B2B Edition]. Sus datos llegan a [!DNL Experience Platform] únicamente cuando se configura como conexión de origen. |

El diagrama siguiente muestra cómo se mueven las exclusiones entre estos sistemas para cada opción de alineación descrita más adelante en esta página.

![Tres opciones alinean el consentimiento de correo electrónico entre los correos electrónicos de recorrido, [!DNL Marketo Engage] y [!DNL Experience Platform].](./assets/opt-out-alignment-overview.svg){width="800" zoomable="yes"}

## Almacenamiento del consentimiento {#align-consent-storage}

Todos los orígenes actualizan un único atributo de consentimiento (inclusión o exclusión) en el perfil [!DNL Experience Platform]. [!DNL Journey Optimizer B2B Edition] y [!DNL Marketo Engage] escriben en el mismo atributo. Por otro lado, se genera un evento de cancelación de suscripción cuando una persona se excluye a través de un correo electrónico, en [!DNL Journey Optimizer B2B Edition] y [!DNL Marketo Engage].

| Sistema | Campo | Valores |
| --- | --- | --- |
| [!DNL Experience Platform] (origen de verdad de [!DNL Journey Optimizer B2B Edition]) | `consents.marketing.email.val` | `n` (no optó) o ningún valor |
| [!DNL Marketo Engage] | `unsubscribed` | `TRUE` / `FALSE` |

La conexión de origen [!DNL Marketo Engage] asigna `unsubscribed` a `consents.marketing.email.val`. `TRUE` se convierte en `n`. `FALSE` no genera ningún valor, que [!DNL Journey Optimizer B2B Edition] trata como opted in.

>[!CAUTION]
>
>Los campos utilizan diferentes formatos y significados de valor. Por ejemplo, en [!DNL Marketo Engage] `unsubscribed = TRUE` significa que la persona se excluyó, mientras que en [!DNL Experience Platform] `val = n` significa que la persona se excluyó. Asigne los valores cuidadosamente.
>
>Dado que [!DNL Journey Optimizer B2B Edition] y [!DNL Marketo Engage] escriben en el mismo atributo de consentimiento, la sincronización solo en el atributo puede hacer que la última actualización sobrescriba las anteriores y cree bucles de comentarios. Las siguientes opciones lo evitan sincronizándose desde el evento de cancelación de suscripción o desde un solo origen.

## Programación de sincronización {#align-sync-schedule}

[!DNL Journey Optimizer B2B Edition] y [!DNL Experience Platform] sincronizan el consentimiento en segundo plano según una programación asimétrica:

* [!DNL Journey Optimizer B2B Edition] a [!DNL Experience Platform]: aproximadamente cada 4 horas
* [!DNL Experience Platform] a [!DNL Journey Optimizer B2B Edition]: aproximadamente cada 24 horas

Los datos de [!DNL Marketo Engage] que ingresan a [!DNL Experience Platform] a través de una conexión de origen se transmiten en aproximadamente cada 15 minutos.

>[!NOTE]
>
>Las latencias de esta página son valores aproximados observados durante las pruebas. No son compromisos de nivel de servicio.

## Opciones de alineación {#align-options}

Las siguientes opciones abarcan ambas direcciones de sincronización. Las opciones 1 y 2 envían exclusiones de [!DNL Journey Optimizer B2B Edition] a [!DNL Marketo Engage]. La opción 3 envía exclusiones de [!DNL Marketo Engage] a [!DNL Journey Optimizer B2B Edition] y también admite la inclusión.

| | Opción 1: Acción de Recorrido | Opción 2: activación de audiencia | Opción 3: [!DNL Marketo Engage] cancelar la suscripción de la página |
| --- | --- | --- | --- |
| Dirección | [!DNL Journey Optimizer B2B Edition] a [!DNL Marketo Engage] | [!DNL Journey Optimizer B2B Edition] a [!DNL Marketo Engage] | [!DNL Marketo Engage] a [!DNL Journey Optimizer B2B Edition] |
| Dónde se captura la cancelación de la suscripción | [!DNL Journey Optimizer B2B Edition] | [!DNL Journey Optimizer B2B Edition] | [!DNL Marketo Engage] |
| Latencia aproximada | Unos 30 minutos | Alrededor de 24-48 horas | Unas 24 horas |

### Opción 1: Acción de Recorrido {#align-option-journey}

Un recorrido de [!DNL Journey Optimizer B2B Edition] personas escucha el evento de cancelación de suscripción y llama directamente a una campaña [!DNL Marketo Engage]. Esta opción es la más rápida y proporciona una supresión casi en tiempo real. El cambio vuelve a [!DNL Experience Platform] a través de la conexión de origen [!DNL Marketo Engage] existente.

![Un recorrido de personas solicita una campaña de [!DNL Marketo Engage] para registrar un correo electrónico de cancelación de suscripción y sincronización del consentimiento.](./assets/opt-out-option-1-journey-action.svg){width="800" zoomable="yes"}

**Flujo de datos:**

1. Una persona cancela la suscripción mediante un correo electrónico de [!DNL Journey Optimizer B2B Edition]. Esto genera el evento `directMarketing.emailUnsubscribed`, con ámbito de `mailingKey.sourceType`.
1. El recorrido de una persona escucha el evento y ejecuta la acción **Solicitar campaña**.
1. Una campaña de déclencheur en la instancia de producción [!DNL Marketo Engage] ejecuta un paso de flujo de **Cambiar valor de datos** que establece `unsubscribed` en `TRUE`.
1. La actualización vuelve a [!DNL Experience Platform] a través de la conexión de origen [!DNL Marketo Engage].

La cancelación de la suscripción también llega a [!DNL Experience Platform] directamente a través de la sincronización en segundo plano desde [!DNL Journey Optimizer B2B Edition] (aproximadamente 4 horas).

**Latencia:** Unos 30 minutos. Esto incluye [!DNL Journey Optimizer B2B Edition] a [!DNL Marketo Engage] (casi en tiempo real), la campaña inteligente [!DNL Marketo Engage] y [!DNL Marketo Engage] a [!DNL Experience Platform] (aproximadamente 15 minutos).

**Lo que configuró:**

* En [!DNL Journey Optimizer B2B Edition]: la integración con la instancia de producción [!DNL Marketo Engage], la configuración de evento XDM para `emailUnsubscribed` (incluido `mailingKey.sourceType`) y un recorrido de persona con la acción **Solicitar campaña**.
* En [!DNL Marketo Engage]: un programa operativo con una campaña de déclencheur en **Solicitar campaña** que ejecuta **Cambiar valor de datos**.

**Beneficios:**

* La más rápida de las tres opciones.
* El ámbito se ha eliminado `sourceType`, por lo que solo se propagan las cancelaciones de suscripción que se originan en [!DNL Journey Optimizer B2B Edition].

**Consideraciones:** Debe generar y mantener una acción de recorrido y una campaña inteligente de recepción.

### Opción 2: activación de audiencia {#align-option-audience}

[!DNL Experience Platform] crea una audiencia a partir del evento de cancelación de suscripción y la activa en [!DNL Marketo Engage]. La lógica se encuentra en [!DNL Experience Platform]. Se requiere un criterio basado en el tiempo para admitir la inclusión.

![[!DNL Experience Platform] activa una audiencia de cancelación de suscripción a [!DNL Marketo Engage], donde una campaña registra exclusiones.](./assets/opt-out-option-2-audience-activation.svg){width="800" zoomable="yes"}

**Flujo de datos:**

1. Una persona cancela la suscripción mediante un correo electrónico de [!DNL Journey Optimizer B2B Edition] y el evento de cancelación de suscripción se envía a [!DNL Experience Platform].
1. En [!DNL Experience Platform], se crea una audiencia en el evento de cancelación de suscripción, utilizando un criterio basado en el tiempo para la inclusión.
1. La audiencia se ha activado para [!DNL Marketo Engage] a través del destino [!DNL Marketo Engage].
1. Una campaña inteligente [!DNL Marketo Engage] lee la pertenencia a la audiencia y establece `unsubscribed` en `TRUE`.

**Latencia:** Entre 24 y 48 horas. Esto incluye de [!DNL Journey Optimizer B2B Edition] a [!DNL Experience Platform] (alrededor de 4 horas), [!DNL Experience Platform] segmentación por lotes (cada 24 horas), activación (alrededor de 2 horas), la campaña inteligente [!DNL Marketo Engage] y de [!DNL Marketo Engage] a [!DNL Experience Platform] (alrededor de 15 minutos).

**Lo que configuró:**

* En [!DNL Experience Platform]: una audiencia basada en el evento de cancelación de suscripción (no en el atributo de consentimiento compartido), un criterio basado en el tiempo para la inclusión y un destino [!DNL Marketo Engage] con activación.
* En [!DNL Marketo Engage]: una campaña inteligente que lee la pertenencia a audiencias y ejecuta **Cambiar valor de datos**.

**Beneficios:**

* Se basa en el evento en lugar de en el atributo compartido, lo que evita bucles de comentarios.
* El criterio basado en el tiempo elimina a las personas de la audiencia de cancelación de suscripción cuando vuelven a incluirse.

**Consideraciones:**

* Más lento que las otras opciones, ya que depende de la programación de segmentación por lotes.
* Más sistemas para alinear ([!DNL Journey Optimizer B2B Edition] con [!DNL Experience Platform], [!DNL Experience Platform] con [!DNL Marketo Engage] y [!DNL Marketo Engage] con [!DNL Experience Platform]).

### Opción 3: [!DNL Marketo Engage] cancelar la suscripción de la página {#align-option-marketo-page}

En lugar de usar una página de cancelación de suscripción de [!DNL Journey Optimizer B2B Edition], use la página de cancelación de suscripción de [!DNL Marketo Engage] en la instancia de producción. Cuando una persona cancela la suscripción, [!DNL Marketo Engage] establece el campo `unsubscribed` de la persona en `TRUE`. La conexión de origen [!DNL Marketo Engage] sincroniza el registro de persona con [!DNL Experience Platform] y asigna el campo al atributo de consentimiento. La sincronización en segundo plano pasa el cambio a [!DNL Journey Optimizer B2B Edition].

![[!DNL Marketo Engage] cancela la suscripción de perfiles de actualización de [!DNL Experience Platform] para suprimir correos electrónicos de recorrido.](./assets/opt-out-option-3-marketo-unsubscribe-page.svg){width="800" zoomable="yes"}

**Flujo de datos:**

1. Una persona cancela la suscripción a través de la página de cancelación de suscripción de [!DNL Marketo Engage] (o a través de un formulario web o una actualización de CRM). [!DNL Marketo Engage] establece `unsubscribed` en `TRUE` en el registro de persona.
1. La conexión de origen [!DNL Marketo Engage] sincroniza el registro de persona a [!DNL Experience Platform] y asigna `unsubscribed` a `consents.marketing.email.val` (establecido en `n`).
1. La sincronización en segundo plano pasa el atributo de consentimiento actualizado de [!DNL Experience Platform] a [!DNL Journey Optimizer B2B Edition].
1. La persona se ha suprimido en [!DNL Journey Optimizer B2B Edition].

**Latencia:** Aproximadamente 24 horas. Esto incluye de [!DNL Marketo Engage] a [!DNL Experience Platform] (aproximadamente 15 minutos) y de [!DNL Experience Platform] a [!DNL Journey Optimizer B2B Edition] (aproximadamente 24 horas).

**Lo que configuró:** Las opciones de cancelación de suscripción de [!DNL Marketo Engage] existentes (correo electrónico, formulario web o CRM) y la conexión de origen de [!DNL Marketo Engage] existente en [!DNL Experience Platform].

**Beneficios:**

* Reutiliza la conexión de origen existente, por lo que se necesita poca configuración nueva.
* Proporciona una ruta para las cancelaciones de suscripción y la inclusión.

**Consideraciones:**

* Las cancelaciones de suscripción que se produzcan en la página de cancelación de suscripción de [!DNL Marketo Engage] no se incluyen en los informes de correo electrónico de [!DNL Journey Optimizer B2B Edition].
* La aplicación en [!DNL Journey Optimizer B2B Edition] tarda unas 24 horas, debido a la sincronización en segundo plano de [!DNL Experience Platform].

## Recomendación de inclusión {#align-opt-in}

Mantener la inclusión en la ruta [!DNL Marketo Engage]. El nuevo consentimiento se origina en [!DNL Marketo Engage] y fluye a través de la misma ruta de conexión de origen que la Opción 3, en lugar de hacerlo a través de un centro de preferencias independiente integrado en [!DNL Journey Optimizer B2B Edition].

![[!DNL Marketo Engage] opciones de inclusión actualizan los perfiles de [!DNL Experience Platform] para restaurar la idoneidad para los correos electrónicos de recorrido.](./assets/opt-in-marketo-route.svg){width="700" zoomable="yes"}

1. Una persona vuelve a participar a través de un formulario web de [!DNL Marketo Engage], o un representante de ventas actualiza el registro en CRM.
1. La conexión de origen [!DNL Marketo Engage] sincroniza el registro de persona con [!DNL Experience Platform]. Con `unsubscribed` establecido en `FALSE`, el atributo de consentimiento se borra y la persona se trata como aceptada.
1. La persona es elegible para recibir correo electrónico de [!DNL Journey Optimizer B2B Edition] nuevamente.

Esta ruta reutiliza la configuración existente, mantiene un único origen para el reconsentimiento y evita la escritura del atributo de consentimiento compartido desde varios sistemas, que es donde se producen los riesgos de sobrescritura y bucle de comentarios. Si utiliza la opción 2, utilice también el criterio basado en el tiempo de la audiencia para que las personas que acepten volver a entrar abandonen la audiencia de cancelación de suscripción.
