---
theme: default
themeConfig:
  brand: red
title: Portal de Accesos MSC — Evaluación 4 | Proyecto Integrado INACAP
info: |
  ## Portal de Accesos MSC
  Evaluación 4 · Proyecto Integrado (TIHV43) · INACAP.
  Docente: Edgar López.
author: Pablo Herrera, Sabrina Silva, Jesús Rincón, Abraham Tapia
keywords: rbac,msc,inacap,eva4
fonts:
  sans: INACAP Nueva Sans
  serif: INACAP Nueva Serif
  provider: none
highlighter: shiki
lineNumbers: false
drawings:
  persist: false
transition: slide-left
mdc: true
colorSchema: light
layout: cover
class: text-left
---

<div class="eyebrow anim-fade-up">Proyecto Integrado · TIHV43 · Evaluación 4 · Grupo G07 · LCS SpA</div>

<h1 class="!text-5xl mt-4 anim-fade-up" style="animation-delay: 150ms">
  Portal de Accesos <span class="brand-gradient brand-gradient-flow">MSC</span>
</h1>

<p class="mt-4 text-xl text-ink/80 anim-fade-up" style="animation-delay: 300ms">
  Un solo lugar para dar, quitar y explicar cada permiso
</p>

<p class="mt-8 text-sm font-semibold text-ink anim-fade-up" style="animation-delay: 450ms">
  Pablo Herrera · Sabrina Silva · Jesús Rincón · Abraham Tapia
</p>

<p class="text-sm text-ink-soft anim-fade-up" style="animation-delay: 550ms">Docente: Edgar López</p>

<!--
PABLO · 0:20
Buenas tardes. Somos LCS SpA, grupo G07: Pablo, Sabrina, Abraham y Jesús. Venimos a mostrar por qué MSC debería cambiar la forma en que administra sus accesos, y qué construimos para lograrlo.
-->

---

<div class="eyebrow">La problemática</div>

<h1 class="!text-3xl">Permisos repartidos, difíciles de revocar a tiempo</h1>

<div class="mt-3 grid grid-cols-3 gap-3">
  <CountStat still :value="1000" prefix="~" label="usuarios" caption="De dos razones sociales de MSC Chile" icon="i-mdi-account-group" />
  <CountStat still :value="37" label="aplicaciones" caption="Cada una pregunta qué puede hacer cada persona" icon="i-mdi-apps" />
  <CountStat still :value="94" suffix=" %" label="dependen" caption="De un control central: una aplicación de escritorio antigua" icon="i-mdi-link-variant" />
</div>

<div class="mt-4">
  <ScatteredAccess />
</div>

<!--
PABLO · 1:20
MSC Chile tiene cerca de mil usuarios y 37 aplicaciones. El 94 % de ellas depende de un control de acceso central que hoy es una aplicación de escritorio en VB.NET.
El problema real es que los permisos están repartidos entre Active Directory, ese sistema y las APIs. Si una persona se va o cambia de cargo, revocar a tiempo es difícil, y después es difícil demostrar qué se hizo.
-->

---

<div class="eyebrow">La problemática</div>

<h1 class="!text-3xl">Cuatro dolores del día a día</h1>

<div class="mt-5 grid grid-cols-2 gap-4">
  <div class="card anim-fade-up flex items-center gap-4 p-5">
    <PainArt kind="boxes" />
    <div>
      <h3 class="!text-lg">Casilla por casilla</h3>
      <p class="!my-1 text-sm text-ink/80">Cada ingreso o cambio de puesto obliga a marcar decenas de permisos, uno a uno.</p>
    </div>
  </div>
  <div class="card anim-fade-up flex items-center gap-4 p-5" style="animation-delay: 200ms">
    <PainArt kind="windows" />
    <div>
      <h3 class="!text-lg">Doble ventana</h3>
      <p class="!my-1 text-sm text-ink/80">Para copiar el acceso de un compañero se abren dos instancias y se comparan a mano.</p>
    </div>
  </div>
  <div class="card anim-fade-up flex items-center gap-4 p-5" style="animation-delay: 400ms">
    <PainArt kind="revoke" />
    <div>
      <h3 class="!text-lg">Revocar y auditar</h3>
      <p class="!my-1 text-sm text-ink/80">Cuesta cortar un acceso a tiempo y explicar quién lo dio y por qué.</p>
    </div>
  </div>
  <div class="card anim-fade-up flex items-center gap-4 p-5" style="animation-delay: 600ms">
    <PainArt kind="password" />
    <div>
      <h3 class="!text-lg">Contraseñas expuestas</h3>
      <p class="!my-1 text-sm text-ink/80">Se guardan de forma reversible, se ven en pantalla y suelen ser «nombre.apellido».</p>
    </div>
  </div>
</div>

<!--
PABLO · 1:20
En el día a día esto se traduce en cuatro dolores. Uno: los permisos se marcan casilla por casilla. Dos: para copiar el acceso de un compañero se abren dos ventanas y se comparan a ojo. Tres: cortar un acceso a tiempo y explicar quién lo entregó es complicado. Y cuatro, que encontramos al analizar el código antiguo: las contraseñas se pueden recuperar y ver en pantalla.
-->

---
clicks: 4
---

<div class="eyebrow">La solución</div>

<h1 class="!text-3xl">Qué hace el sistema</h1>

<SystemTour :step="$clicks" />

<p class="mt-3 text-center text-sm font-semibold text-brand-red-dark">
  El permiso no se copia persona por persona: se calcula, y la revocación siempre gana.
</p>

<!--
PABLO · 0:50
Esta es nuestra respuesta: un portal web, con pantallas reales. Cada persona ve sus propios permisos.
[click] El equipo de TI busca colaboradores, revisa su ficha y los da de baja.
[click] El acceso se arma una vez, en el perfil de cada cargo.
[click] Para dar a alguien el mismo acceso que un compañero, se compara y se clona en una sola pantalla.
[click] Y los casos especiales son excepciones, con motivo y vigencia. Un caso: a quien reemplaza a un compañero se le concede Anular factura con fin el jueves; desde las 21:00 del jueves en Chile ya no vale, sin que nadie tenga que quitarlo.
Sabrina les muestra cómo se decide cada permiso.
-->

---
clicks: 3
---

<div class="eyebrow">La solución</div>

<h1 class="!text-3xl">Cómo se decide un permiso</h1>

<PermissionFormula :step="$clicks" />

<div v-click="3" class="mt-6 rounded-xl bg-brand-navy px-5 py-3 text-center text-base font-semibold text-white">
  Si está concedido y revocado a la vez, queda revocado. Cambiar un perfil cambia a todos los que lo tienen.
</div>

<!--
SABRINA · 1:10
El cálculo es simple de explicar: parte por lo que da el perfil.
[click] Más lo concedido: a esta persona se le agrega Anular factura.
[click] Menos lo revocado: se le quita Exportar, aunque su perfil lo dé. La revocación gana siempre.
[click] Como se calcula y no se copia, si se modifica un perfil, el cambio alcanza a todas las personas que lo tienen. La API además permite aplicar un cambio solo a algunas: en ese caso se crean excepciones individuales y el perfil no se toca. El cálculo ocurre en el servidor, no en la pantalla.
-->

---

<div class="eyebrow">La solución</div>

<h1 class="!text-3xl">Excepciones: con motivo, con responsable y con fin</h1>

<ExceptionRecord />

<!--
SABRINA · 1:00
Cada excepción queda en la tabla excepcion_usuario_transaccion: a quién, qué permiso, si concede o revoca, el motivo, el ticket, desde cuándo, hasta cuándo y quién la creó. Si se revoca antes de tiempo, queda quién y cuándo.
Cuando es permanente se guarda con fin 31 de diciembre de 2999. Así la columna nunca está vacía y la regla es siempre la misma: está vigente si el fin es mayor que ahora. Hacia afuera, la API lo devuelve como sin vencimiento.
Al vencer no hay que borrar nada: simplemente deja de aplicarse.
-->

---
clicks: 3
---

<div class="eyebrow">En vivo</div>

<h1 class="!text-3xl">Tres acciones que se entienden</h1>

<DemoActions :step="$clicks" />

<p class="mt-5 text-center text-sm text-ink-soft">
  Antes y después de cada acción miramos «Mis permisos» con la cuenta del colaborador.
</p>

<!--
SABRINA · 1:50 (demo, Jesús maneja el equipo)
[click] Primero miramos Mis permisos del colaborador. Concedemos un permiso que su perfil no tiene: recarga y aparece.
[click] Ahora revocamos uno que sí le da el perfil: recarga y desaparece.
[click] Tercero, la vigencia. Esta excepción vence en dos minutos (se creó al empezar la demo). Vale mientras el fin sea mayor que la hora actual. Recargamos: ya no está, y en Excepciones aparece como vencida. Nadie tuvo que acordarse de quitarla.
OJO: desde la pantalla la fecha «Hasta» vence a las 23:59 UTC, o sea 20:59 en Chile. Para el vencimiento en vivo se usa el script de la demo.
Al terminar: Abraham les cuenta por qué además es rápido.
-->

---
clicks: 4
---

<div class="eyebrow">Por qué es confiable</div>

<h1 class="!text-3xl">Rápido, sin mostrar permisos viejos</h1>

<CacheFlow :step="$clicks" />

<!--
ABRAHAM · 1:20
Las aplicaciones satélites preguntan por una API, cada una con su clave: solo ve lo de su propio sistema. Migrar las 37 es el paso de cada equipo.
[click] La primera vez, el permiso se calcula en SQL Server y se guarda en Redis.
[click] Después sale de la caché: máximo cinco minutos, y nunca más allá del vencimiento de la primera excepción. Lo comprueba la prueba Permisos_Should_ExpireWithTheFirstException_WhenItEndsSooner.
[click] Si cambia un perfil, sube la versión y todos se recalculan; si cambia una persona, se borra su entrada.
[click] Y si Redis no responde, se consulta SQL Server.
-->

---

<div class="eyebrow">Lo ofrecido y lo entregado</div>

<h1 class="!text-3xl">Qué prometimos y con qué llegamos</h1>

<DeliveryList />

<!--
ABRAHAM · 1:10
Esto es lo que ofrecimos frente a lo que entregamos. Los perfiles, comparar y clonar, las excepciones, las bajas y las credenciales seguras están. La auditoría se registra junto con cada cambio; todavía no tiene pantalla en el portal.
Lo que queda abierto lo decimos de frente: la medición del P95 con prueba de carga está diseñada, pero no ejecutada. Es el siguiente paso.
-->

---

<div class="eyebrow">Por qué es confiable</div>

<h1 class="!text-3xl">No es una maqueta: está en línea</h1>

<div class="mt-4 grid grid-cols-3 gap-3">
  <CountStat :duration="3000" :value="58" label="archivos de prueba" caption="De backend: servicios, endpoints y satélites" icon="i-mdi-test-tube" />
  <div class="card anim-fade-up border-t-4 border-brand-red p-4" style="animation-delay: 400ms; animation-duration: 1.2s">
    <div class="i-mdi-book-open-page-variant anim-float text-3xl text-brand-red" style="animation-duration: 11s" />
    <div class="mt-2 text-base font-bold text-ink">Manuales</div>
    <div class="text-sm text-ink-soft">De usuario, por rol y con capturas, y de despliegue</div>
  </div>
  <div class="card anim-fade-up border-t-4 border-brand-red p-4" style="animation-delay: 800ms; animation-duration: 1.2s">
    <div class="i-mdi-backup-restore anim-float text-3xl text-brand-red" style="animation-duration: 11s" />
    <div class="mt-2 text-base font-bold text-ink">Vuelta atrás</div>
    <div class="text-sm text-ink-soft">Guía escrita para volver a la versión anterior</div>
  </div>
</div>

<ReleasePipeline />

<div class="anim-fade-up mt-5 rounded-xl bg-brand-navy px-5 py-3 text-center text-base font-semibold text-white" style="animation-delay: 3s; animation-duration: 1.2s">
  Sitio publicado: lcs.alumnos.itlopez.com
</div>

<!--
ABRAHAM · 0:40
El sistema está publicado. Cada versión se compila, se prueba y se publica automáticamente en IIS; hay 58 archivos de prueba de backend, guía de despliegue, guía de vuelta atrás y manual de usuario por rol.
Cierra Jesús, con lo que pasa cuando alguien se va.
-->

---
clicks: 4
---

<div class="eyebrow">En vivo</div>

<h1 class="!text-3xl">Baja y reactivación con reglas</h1>

<AccountLifecycle :step="$clicks" />

<!--
JESÚS · 3:00 (diapositiva + demo)
Bueno, ahora volvemos a algo que dijimos al principio: ¿qué pasa cuando una persona se va de la empresa? Su cuenta no puede quedar abierta. Para eso tenemos dos formas de darla de baja. Una es a mano, desde la pantalla de Colaboradores. La otra es por sincronización, que es cuando Active Directory le avisa a nuestro sistema.
[click] Si el directorio avisa que alguien salió, el sistema da de baja la cuenta y le cierra la sesión.
[click] Y si después avisa que esa persona volvió, la cuenta se activa de nuevo. Ojo, que eso pasa solamente con las cuentas que el mismo directorio había dado de baja.
[click] Cuando la baja se hace a mano es distinto. El sistema pide escribir el motivo, y esa cuenta no se vuelve a activar sola.
[click] Y por último, pusimos dos frenos por si algo sale mal. Hay cuentas protegidas, como la del súper administrador, que no se dan de baja así nomás: quedan para que alguien las revise. Y si de repente llegan demasiadas bajas juntas, el sistema rechaza todo el grupo, porque lo más probable es que haya un error.
DEMO: baja y reactivación del colaborador por sincronización, e intento de baja del súper administrador (responde REQUIERE_REVISION).
-->

---

<div class="eyebrow">En resumen</div>

<h1 class="!text-3xl">Por qué cambiar</h1>

<BeforeAfter />

<div class="anim-fade-up mt-4 rounded-xl bg-brand-navy px-5 py-3 text-center text-base font-semibold text-white" style="animation-delay: 6.5s; animation-duration: 1.2s">
  Menos trabajo manual, y una respuesta clara: ¿quién puede hacer qué, y por qué?
</div>

<!--
JESÚS · 0:55
Bueno, para ir cerrando. Hoy los permisos se marcan uno por uno. Si quieres comparar dos usuarios, tienes que abrir dos ventanas y mirar a ojo. Y si alguien pregunta por qué una persona tiene cierto acceso, cuesta harto responderle.
Con el portal eso cambia. A la persona se le asigna un perfil y ya queda con lo que necesita. La comparación se hace en una sola pantalla. Si le quitamos un permiso, eso manda por sobre el perfil. Cada cambio queda guardado con su motivo, y las contraseñas ya no se pueden leer.
En el fondo, es menos trabajo a mano. Y cuando pregunten quién puede hacer qué, y por qué, ahora sí hay cómo responder.
-->

---
layout: end
class: text-center
---

<div class="eyebrow">Portal de Accesos MSC · Grupo G07</div>

<h1 class="!text-5xl mt-4">¡Muchas <span class="brand-gradient brand-gradient-flow">gracias</span>!</h1>

<p class="mt-4 text-xl text-ink/80">¿Preguntas?</p>

<!--
JESÚS
Y eso sería. Muchas gracias. Si tienen alguna pregunta, la respondemos.
-->
