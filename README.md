# Entrenador Airbus A400M Atlas v1

Simulador de vuelo de una sola página (HTML + Three.js r128), estilo «C172 básico» pero con el transporte táctico A400M.

## Instalar
Sube la carpeta tal cual a GitHub Pages (index.html, manifest.json, sw.js e iconos en la raíz). En iPhone: Safari → Compartir → Añadir a pantalla de inicio.

## Qué incluye
- Ficha de presentación del A400M (misión, motores, mandos, dimensiones, actuaciones).
- 4 palancas de gases independientes (línea ámbar = ralentí, zona roja = reversa), botón SYNC (tecla T), reversa con N.
- Arranque de motores, sidestick, flaps 0/1/2/FULL, spoilers, tren, freno.
- Fallo de motor individual (botones 1–4, ARREGLAR) con hélice embanderada y guiñada asimétrica.
- 21 lecciones (arranque → aproximación, motor parado, tren de emergencia, VOR), escenarios, checklists.
- Pista de 2 400 m en valle de alta montaña.

## Aviso
Coeficientes, posiciones de flaps y límites son estimaciones para un modelo didáctico, no datos oficiales. No sirve para entrenamiento real.

## Cambios v5 — datos del TCDS EASA A.169 (ed. 07, 28-11-2025) y power-back (informe BEA-É A-2024-15-I)
- **Fichas y límites** con el certificado de tipo: MTOW 137 500 kg, MTW 137 900 kg, MLW 121 500 kg, MZFW 109 600 kg, masa mínima 78 000 kg; VMO 300 kt / M 0,72; techo 35 000 ft; despegue/aterrizaje hasta 8 500 ft; viento en cola ≤ 10 kt; pendiente de pista ±2 %; potencia por motor 7 971 kW (continua máx.) / 8 251 kW (despegue); combustible 62 267 L (48,9 t). En el código: `LIM`, `FUEL_MAX`, `Pmax`, `Vne`. Aviso «TECHO CERTIFICADO 35 000 FT» por encima de 35 000 ft.
- **Lección nueva «Marcha atrás con las hélices (power-back)»**, basada en el suceso de Darwin (1-ago-2024: 99,4 t, retroceso a 7 kt, frenazo, morro a 8° arriba, rampa contra el suelo). Se retrocede ≈ 30 m con la inversión, sin frenos, flaps 0, ≤ 8 kt, ≤ 2 min de inversión, y se detiene el avión adelantando las palancas (recomendación del BEA-É). En el modelo: el empuje inverso a baja velocidad se reduce (`PB_K`), y frenar yendo hacia atrás cabecea el avión hacia arriba (toca la cola a partir de ≈ 7–8 kt).
- **Límites honestos**: el TCDS no contiene tablas de despegue, pérdida ni ascenso, así que la **aerodinámica y las actuaciones del modelo siguen siendo estimaciones** (v1–v4); solo se actualizaron límites, masas y potencias. El empuje inverso en power-back y el cabeceo con frenos son modelos didácticos ajustados a las cifras del informe, no datos del FCOM. La URL de OCCAR no se pudo usar.
- **Informe de excedencias** al final de cada lección (informativo, no puntúa): VMO 300 kt, MMO 0,72, techo 35 000 ft, MTOW/MLW, toma > 600 ft/min, inversión en tierra > 2 min acumulados. Límites de motor/hélice (TGT 997 °C / 1 015 °C 20 s, NH 102,2 %, NP 864 rpm, hélice 948 rpm: TCDS EASA E.033 y P.012) **no** se evalúan: el simulador no modela esas magnitudes. Las directivas A400M61.0001, MT22.0202 y MT72.0209 no son públicas, así que no se ha inventado ningún umbral a partir de ellas.

## Cambios v6 — ayudas de pilotaje en pantalla (portadas del C172 v8)
La física no cambia. Cuatro botones nuevos bajo los pedales (y en Ajustes → Ayudas de pilotaje; activas por defecto en móvil/tableta, apagadas en ratón y teclado):
- TIMÓN A: pedal automático (anula el derrape y la guiñada adversa).
- ALAS: al soltar el mando de alabeo vuelve a 0° y limita el alabeo (límite: 35°).
- TRIM A: al soltar el mando de cabeceo mantiene la actitud/velocidad (compensador automático).
- VEL: recorta el recorrido de los mandos por encima de 150 kt (efecto ∝ V²), mínimo 50 %.
Se apagan en el suelo y en las lecciones. Prueba en banco (crucero, alabeo 0,45 durante 3 s y soltar): sin ayudas el avión queda en espiral descendente; con ayudas vuelve a alas niveladas y mantiene el cabeceo.

## Cambios v7 — identidad visual propia (cabina de cristal)
Interfaz: superficies planas, líneas finas, cian/verde/ámbar/magenta. Los ocho instrumentos redondos son pantallas planas (cinta de velocidad con VMO y Mach, horizonte plano, cinta de altitud con FL y QNH, derrape y tasa de alabeo, arco de rumbo, escala V/S, barras NG e ITT). Mismos datos y celdas; icono nuevo. En móvil las celdas son pequeñas: la lectura fiable son los valores numéricos de debajo.
Cabina 3D ampliada (ya tenía HUD dobles, 9 pantallas, pedestal y sidesticks): visera con piel cosida, cejilla de avisos, botones MASTER WARNING/CAUTION, limpiaparabrisas aparcados, parasoles, ventanillas laterales con marco y paneles de puerta.

## Cambios de esta versión — manejo táctil

- **Ayuda visual de aproximación** (activable en Ajustes): tarjeta con velocidad objetivo en grande y «ahora N · OK / REDUCE / AÑADE», cruz de eje y senda (3°) hacia la pista 36, distancia y rumbo. Solo aparece en final corta, en vuelo libre; no en lecciones.
- **Giroscopio**: zona muerta ajustable (0–8°, por defecto 2°) además del botón «Centrar» de un toque.
- **Modo una mano** (botón «1 MANO», rota: desactivado → mano derecha → mano izquierda): mando a un lado, botones grandes, panel con lo esencial (VEL, ALT, V/S, RUMBO, GAS y flaps). Activa las ayudas de coordinación y alas niveladas.
- **Pausa automática** al salir de la app o con una llamada; la etiqueta «PAUSA» es táctil para reanudar.
- **Gráficos bajos** (Ajustes → recarga): sin antialias, resolución 1×, tope de 30 fps para que el móvil no se caliente.
- **Vibración** en pérdida y en toma: solo Android. iPhone/Safari no tiene API de vibración.
- Sin probar en móvil real: verificado en navegador sin pantalla (aproximación, pausa, una mano, gráficos bajos, 0 errores).
