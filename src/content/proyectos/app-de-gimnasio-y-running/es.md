---
fig: 2
title: "App de gimnasio y running"
summary: "App web para el iPhone que registra gimnasio y running, sugiere el próximo peso y arma el plan semanal con Claude, con fuentes citadas."
date: 2026-10-29
categories:
  - vibe-code
cover: ./portada.jpg
coverAlt: "Tres pantallas de la app: el plan de la semana con la cuenta regresiva a una carrera, un entrenamiento con el peso sugerido y la ficha de un ejercicio con el mapa de músculos."
repo: "https://github.com/BrunoFrankenstein/gym"
tags:
  - JavaScript
  - PWA
  - Claude Code
  - Strava
  - Apple Watch
  - RepDB
---

Es una app web para el iPhone que registra gimnasio y running, sugiere el peso de la próxima serie y arma el plan de la semana con Claude, que justifica cada cambio con una fuente. No tiene servidor ni cuentas: son archivos de HTML y JavaScript publicados en GitHub Pages. La primera versión es del 25 de octubre de 2026; el 29 ya iban once. Se puede [probar en el teléfono](https://brunofrankenstein.github.io/gym/).

> Las capturas son de la app real, con datos de ejemplo. Los pesos y las carreras que se ven no son míos, y acá no muestro resultados de entrenamiento.

## La motivación

Quería la fuerza y el running en un mismo lugar, porque se condicionan: una sesión pesada de piernas compromete los intervalos del día siguiente. Y quería que el plan saliera de mis datos, no de una rutina genérica.

- **Con lo que hay.** El plan usa solo las máquinas del gimnasio, los días disponibles y las carreras anotadas.
- **Con el porqué.** Si el plan sube un peso o suma kilómetros, tiene que decir por qué y en qué estudio se apoya.
- **Sin Mac ni App Store.** Una PWA se instala desde Safari y se abre a pantalla completa.
- **Sin pagar una API.** El intercambio con Claude es por copiar y pegar, así que alcanza con la suscripción.
- **Con los datos en el teléfono.** El respaldo es un archivo que se exporta a mano.

## Cómo funciona

![Diagrama del circuito: la app reúne perfil, máquinas, carreras e historial; el pedido se copia a Claude, que devuelve el plan en JSON; el plan se entrena y las series vuelven a la app. Strava y RepDB alimentan la app y el plan llega al Apple Watch.](./01-circuito.jpg)
*El circuito de una semana. Cada vuelta le da a Claude más historial para ajustar la siguiente.*

Hay dos niveles de ayuda. En el gimnasio, una regla local sugiere el peso al instante y sin internet. Una vez por semana, Claude mira todo el contexto y arma el plan completo.

## La pantalla de entrenamiento

![Pantalla de un entrenamiento con cuatro puntos numerados: la última vez que se hizo el ejercicio, la sugerencia de la app, una serie completada y el consejo de Claude.](./02-entrenar.jpg)
*Los pesos en gris o ya cargados son la sugerencia; tocar ✓ la acepta.*

1. **La última vez:** peso × repeticiones, y el RIR después de la arroba.
2. **La sugerencia de la app,** con su motivo.
3. **La serie:** peso, repeticiones y RIR. Con los campos vacíos, ✓ carga lo sugerido.
4. **El consejo de Claude** para ese ejercicio, si el plan lo trae.

## Cuándo subir el peso

La regla es la doble progresión: primero se suman repeticiones con el mismo peso y, cuando todas las series llegan al tope del rango sin ir al fallo (el punto en que no sale una repetición más), se sube un escalón y se vuelve al piso.

![Dos gráficos sobre 14 sesiones simuladas: las repeticiones suben de 8 a 12 y vuelven a 8; en ese momento el peso pasa de 100 a 105 kg y después a 110 kg.](./03-doble-progresion.jpg)
*Ejemplo simulado con la función real de la app: rango de 8 a 12, escalón de 5 kg y todas las series con RIR 2. En la práctica no sale tan parejo.*

Si se llega al tope pero demasiado cerca del fallo, el peso se repite. Si no se llega al piso ni yendo al fallo, baja. El escalón es el de cada máquina: sugerir 2,5 kg más no sirve si la pila de placas salta de a 5.

## La ida y vuelta con Claude

![Tres pantallas: el armado del pedido con tres modos, el texto completo del pedido y la vista previa del plan que devolvió Claude, con el botón Aplicar.](./04-pedido-y-plan.jpg)
*Armar, pegar y revisar. Nada se aplica sin pasar por la vista previa.*

La app escribe el pedido con el perfil, las máquinas, las carreras, el plan actual y las últimas cuatro semanas. Hay tres modos: plan nuevo, reorganizar la semana si salteé sesiones y revisar la progresión. Claude explica su lógica y termina con un bloque JSON, que la app puede leer:

```json
{
  "nombre": "Press de Banca con Mancuernas",
  "equipo": "Mancuernas",
  "series": 3,
  "repsMin": 8,
  "repsMax": 12,
  "rir": 2,
  "pesoKg": 20
}
```

`nombre` es el ejercicio y `equipo`, con qué se hace: así la app sabe de a cuánto puede subir el peso. Si el bloque está mal formado, la app no lo aplica y dice qué pedirle a Claude para corregirlo.

## Strava: las carreras llegan solas

![Historial con una carrera marcada como Strava y su detalle: 5 km en 32:55, frecuencia cardíaca y ritmo de cada kilómetro.](./05-strava.jpg)
*Una carrera importada, con ritmo y pulso por kilómetro.*

![Diagrama de cinco pasos: autorizar, canjear el código por un permiso de 6 horas, pedir las carreras nuevas, completar tipo, pulso y ritmo, y marcar la sesión del plan. Los pasos 3 a 5 se repiten cada vez que se abre la app.](./06-strava-paso-a-paso.jpg)
*Los dos primeros pasos se hacen una vez; los otros tres se repiten solos.*

Corro con el reloj, que ya sube cada salida a Strava. Cargar los mismos números a mano en otra app no tenía sentido. La integración habla directo desde el teléfono con Strava, sin un servidor mío en el medio.

1. **Autorizar.** Strava pregunta qué permiso darle a la app y vuelve con un código de un solo uso.
2. **Canjear.** Ese código se cambia por un permiso que dura 6 horas y otro que sirve para renovarlo. La app lo renueva sin volver a preguntar.
3. **Pedir lo nuevo.** Al abrirla, y como mucho cada 30 minutos, busca las carreras desde la última vez menos un día, por si el reloj sincronizó tarde. La primera vez trae los últimos 60 días. Las repetidas se descartan por su número de actividad.
4. **Completar.** De cada carrera pide el detalle: distancia, tiempo en movimiento, desnivel, pulso medio y máximo, y los parciales por kilómetro. Si falta el tipo, lo deduce del nombre.
5. **Marcar el plan.** Si ese día había una carrera planificada, la da por hecha.

Los parciales sirven para leer cómo salió la carrera: si el pulso sube kilómetro a kilómetro con el mismo ritmo, hay fatiga o un arranque demasiado rápido. En la captura pasa de 142 a 155 pulsaciones con un ritmo casi igual.

Las credenciales quedan en el teléfono. Al exportar un respaldo se puede elegir guardar también las de la app de Strava, para no cargarlas de nuevo en otro teléfono. El permiso para leer la cuenta no se guarda nunca: al importar, hay que volver a autorizar. El costo de no tener servidor es que cada persona tiene que crear su propia conexión en Strava, que [pide una suscripción](https://developers.strava.com/docs/getting-started/) para eso. Sin Strava, las carreras se anotan a mano y el resto funciona igual.

### Qué le llega a Claude y qué dice Strava

Cuando pido un plan, de cada carrera importada van solo los números: fecha, tipo, distancia, tiempo, ritmo, pulso, esfuerzo y parciales. No van el título, la descripción, el mapa, la ubicación ni el identificador de la cuenta. Tampoco hay un envío automático: cada uno copia sus propios datos y los pega en su propia cuenta de Claude. Yo no recibo nada.

Con eso busqué que fuera un uso personal y con lo mínimo necesario. Es un argumento de privacidad, no un permiso. La [política de la API](https://www.strava.com/legal/api_policy), vigente desde junio de 2026, restringe usar sus datos con IA aunque sean propios o anónimos, y solo exceptúa el [conector oficial de Strava](https://support.strava.com/en-us/articles/15401531-how-do-i-connect-strava-to-an-ai-assistant), que se puede usar con Claude. Esta es mi lectura de las reglas: Strava no revisó ni aprobó esta app.

## Del plan al Apple Watch

![Receta numerada para cargar un entrenamiento de 6 repeticiones de 800 metros en el Apple Watch, con calentamiento, bloque, recuperación y enfriamiento.](./07-watch.jpg)
*La receta para cargar intervalos en el reloj.*

El camino inverso no existe: una web no puede escribir en el reloj. En su lugar, la app dice qué tocar, paso por paso y en el orden en que lo pregunta el Apple Watch.

## Las fuentes

**Los ejercicios** (dibujos, músculos y pasos) son de RepDB: [Exercise data by RepDB (repdb.co)](https://repdb.co). Las siluetas del cuerpo salen de [react-native-body-highlighter](https://github.com/HichamELBSI/react-native-body-highlighter), con licencia MIT.

**La metodología** se apoya en 27 artículos y tres libros. Estas son las reglas que más pesan:

| Regla en la app | Fuente |
|---|---|
| Más series semanales, más masa muscular | [Schoenfeld 2017](https://doi.org/10.1080/02640414.2016.1210197) |
| Cerca del fallo, sin necesidad de llegar | [Refalo 2023](https://doi.org/10.1007/s40279-022-01784-y) |
| Sumar repeticiones o peso: las dos sirven | [Plotkin 2022](https://doi.org/10.7717/peerj.14142) |
| La mayor parte del running, a ritmo fácil | [Seiler 2010](https://doi.org/10.1123/ijspp.5.3.276) |
| Ninguna salida más de 10 % más larga que la mayor de los últimos 30 días | [Frandsen 2025](https://doi.org/10.1136/bjsports-2024-109380) |
| Antes de la carrera, 40 a 60 % menos volumen con la misma intensidad | [Bosquet 2007](https://doi.org/10.1249/mss.0b013e31806010e0) |
| La fuerza ayuda a correr mejor | [Blagrove 2018](https://doi.org/10.1007/s40279-017-0835-7) |

> Es una herramienta personal, no un consejo médico ni un reemplazo de un entrenador.

## Las versiones

![Gráfico de barras con las líneas agregadas en once versiones, en tres etapas: MVP, con 1392; probarla y completarla, con siete versiones de 19 a 347; y darle estilo, con 709 en el rediseño y dos ajustes.](./08-versiones.jpg)
*Las once versiones de octubre, según el historial de Git. Las líneas miden cuánto cambió, no cuánto mejoró.*

**1. El MVP.** La primera versión hacía lo mínimo para ir al gimnasio con ella: registrar series, armar planillas, anotar carreras e intercambiar el plan con Claude. Era casi todo texto.

**2. Probarla y completarla.** Después de probarla aparecieron las cosas que solo se ven usándola. Arrancaba lento, había que copiar datos que ya estaban en Strava y los intervalos no llegaban al reloj. También cambió la parte de Claude: las reglas pasaron a un Project, primero mezcladas con mi perfil y al día siguiente separadas. La metodología queda fija y lo personal viaja en cada pedido, así que cambiar de gimnasio no obliga a tocar el Project.

**3. Darle estilo.** Recién cuando funcionaba como quería me ocupé de cómo se veía: dibujos de los ejercicios, mapa de músculos y un rediseño completo.

![Cuatro pantallas comparadas: la lista de equipos y un entrenamiento en la primera versión, solo con texto, y las mismas pantallas en la versión de fin de octubre, con dibujos.](./09-antes-despues.jpg)
*Las mismas pantallas y los mismos datos, con cuatro días de diferencia.*

El cambio más grande fue cargar el gimnasio. Antes había que escribir las máquinas a mano, con su escalón de peso. Ahora se eligen tocando un dibujo, y el escalón se pregunta la primera vez que se usa la máquina, que es cuando uno la tiene delante.

![Tres pantallas: la grilla para elegir máquinas por grupo muscular, la lista de ejercicios posibles y la pregunta por el escalón de peso.](./10-catalogo.jpg)
*Del catálogo al entrenamiento. Por defecto solo aparecen los ejercicios que se pueden hacer con las máquinas elegidas.*

**4. Abrirla a otros.** En diciembre sumé el inglés, pruebas automáticas y un aviso para instalarla. El historial no se parte al cambiar de idioma: la app sabe que «Jalón al Pecho» y «Lat Pulldown» son el mismo ejercicio.

![La misma pantalla de entrenamiento en castellano y en inglés, con el mismo historial y la misma sugerencia de peso.](./11-idiomas.jpg)
*El mismo entrenamiento en los dos idiomas.*

## Lo que salió mal

- **El teléfono mezclaba versiones.** GitHub Pages permite guardar copias por diez minutos, y la app podía quedar con archivos nuevos y viejos a la vez. Ahora baja todo salteando esa copia, se recarga sola y muestra su versión.
- **Safari y la app instalada no comparten datos.** La autorización de Strava vuelve a Safari, y la app no se entera. La salida fue mostrar el código para pegarlo a mano: menos elegante, pero funciona.
- **Las carreras llegaban sin tipo.** Ni Runna ni el reloj completan ese campo en Strava. La app lo deduce del nombre: «Tempo», «Long Run», «Intervals».
- **El catálogo no podía estar en el repositorio.** La licencia de RepDB permite usarlo en una app, pero no republicarlo como base de datos. Media hora después de sumarlo lo saqué: ahora el teléfono lo baja del sitio de RepDB, y de paso pasó a 701 ejercicios.

## Cómo la construimos

Es un proyecto de Vibe Code: yo defino qué necesito y decido, y Claude Code escribe el código. Cada versión quedó en Git con el motivo del cambio, y de ahí salió esta historia.

Se eligió no usar frameworks ni compilación: lo que está en la carpeta es lo que se publica. Cada archivo tiene una sola responsabilidad y comentarios en castellano que explican el porqué, para poder retomarla más adelante.

## Estado

| Estado | Qué |
|---|---|
| Hecho | Registro por serie, planillas, plan semanal con Claude, catálogo de ejercicios, importación de Strava, receta para el Apple Watch, castellano e inglés, uso sin internet, respaldo y pruebas automáticas |
| Límites | Los datos no se sincronizan entre dispositivos y la conexión con Strava la configura cada uno |

Estado al 26 de diciembre de 2026.

## Cómo instalarla

![Código QR que abre la app, con tres pasos: abrir en Safari, tocar Compartir y elegir Agregar a inicio.](./12-instalar.jpg)
*Desde la computadora, escaneá el código con la cámara del teléfono.*

**Si estás leyendo desde el teléfono, [abrí la app acá](https://brunofrankenstein.github.io/gym/).** Es gratis y no pide cuenta.

1. En el iPhone, abrila en **Safari**.
2. Tocá **Compartir** y después **Agregar a inicio**.
3. Abrila siempre desde el ícono: así funciona sin internet y el iPhone no borra los datos.
4. En **Gimnasio**, creá el tuyo y tocá las máquinas que hay. Después, en **Claude**, pedí el primer plan.

La hice para el iPhone. En Android debería instalarse desde el menú de Chrome, pero no lo probé. Los datos quedan en tu teléfono y yo no los veo; conviene exportar un respaldo cada tanto.
