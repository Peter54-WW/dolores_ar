Dolores AR - realidad aumentada turística con TDD

App turística: apuntas el teléfono en Dolores Hidalgo y sobre la cámara aparecen etiquetas de la Parroquia, los museos, las nieves… con su distancia. Al acercarte a menos de 40 m ganas el sello del pasaporte turístico. Incluye modo demo (para el salón, con un deslizador que simula la brújula) y modelo 3D en tu espacio (ARCore vía model_viewer_plus). Construida con TDD siguiendo el Manual paso a paso con TDD - Dolores AR: Haversine, rumbo, el salto 359° a 1°, campo de visión, filtro de la brújula, motor de RA y fuentes de datos detrás de contratos para probar sin GPS.

Reto del manual incluido: suavizarAngulo siempre en 0..360, también al cruzar el norte.


APK

Lista para instalar: apk/DoloresAR.apk (18.5 MB)

Salida de Flutter: build/app/outputs/flutter-apk/app-release.apk

Para compilarla:

flutter build apk --release --target-platform android-arm64

El APK es para teléfonos arm64 (prácticamente todos los Android de los últimos años). Para instalar: copia el .apk al teléfono, ábrelo y acepta instalar apps de origen desconocido.

Permisos que pide la app (solo al usarlos): cámara y ubicación mientras se usa. El modelo 3D se descarga de internet y la RA de superficie requiere un teléfono compatible con ARCore.


Estructura

lib/dominio/: geo (Haversine, rumbo, ángulos, campo de visión), lugar, catalogo, motor_ar, pasaporte, fuentes (contratos FuentePosicion y FuenteBrujula), excepciones.

lib/datos/: fuentes_reales (geolocator y flutter_compass), fuentes_simuladas (modo demo).

lib/presentacion/: ar_viewmodel, fondo_camara, pantalla_ar, pantalla_modelo3d, pantalla_inicio.

lib/main.dart: el arranque de la app.

test/: ayudas_geo, geo_test, motor_ar_test, pasaporte_test, ar_viewmodel_test


Evidencia del ciclo TDD

1. Rojo: las pruebas se escriben primero y fallan.

Las pruebas de test/ se escribieron antes que el código. Al correr flutter test con lib/ todavía vacía, nada compila.

![](capturas/error_01_rojo_no_compila.png)


2. Refactor: limpiar sin romper nada.

flutter analyze señaló avisos de estilo. Se corrigieron y se volvió a analizar hasta dejar flutter analyze limpio.

3. Verde: las 42 pruebas pasan.

Las 42 pruebas del proyecto pasan tras completar el ciclo de desarrollo (ver la sección Pruebas de escritorio).

4. Compilación del APK.

El APK de liberación se compila en modo release para android-arm64.


Qué cubren las pruebas

Distancia: 1° de latitud = 111.2 km, cero, simetría, triángulo 3-4-5.

Rumbo y ángulos: N, E, S, O y NE, normalizar360, camino corto con diferenciaAngular, suavizado que cruza el norte (350° a 10°), nombre cardinal.

Pantalla: posición horizontal en el campo de visión de 60° (centro, bordes, medio camino y fuera de vista), metros y kilómetros.

Motor RA: centro, fuera de vista, al girar, lado contrario, radio máximo, cruce 0°/360°, orden de lejos a cerca, escala, campo de visión más ancho.

Pasaporte: sello a 40 m o menos, una sola vez, y progreso.

ViewModel: espera GPS y brújula, calcula y actualiza lo visible, suaviza la brújula, sello una vez, errores amables y sin detalles, avisa a la pantalla en cada cambio.

Correr las pruebas:

flutter test


Pruebas de escritorio

Se corrieron en Visual Studio Code con el comando flutter test. Cada captura muestra el archivo de prueba abierto y, en la terminal, el nombre de cada prueba y el resultado. En total son 42 pruebas y todas pasan.

1. ar_viewmodel_test.dart (8 pruebas): espera del GPS y la brújula, lugares visibles al girar, suavizado de la brújula, sello una sola vez, errores amables sin detalles internos y avisos a la pantalla.

![](capturas/01_ar_viewmodel_test.png)

2. geo_test.dart (20 pruebas): distancia con Haversine, rumbo, ángulos (normalizar360, diferenciaAngular, suavizarAngulo y nombre cardinal), posición en el campo de visión de 60° y formato en metros o kilómetros.

![](capturas/02_geo_test.png)

3. motor_ar_test.dart (9 pruebas): qué lugares aparecen y dónde, al girar, con el radio máximo, al cruzar 0°/360°, el orden de dibujo, el tamaño según la distancia y un campo de visión más ancho.

![](capturas/03_motor_ar_test.png)

4. pasaporte_test.dart (5 pruebas): el sello se gana a 40 m o menos y una sola vez, y el progreso del pasaporte.

![](capturas/04_pasaporte_test.png)

5. Todas las pruebas juntas (flutter test): 42 pruebas, todas pasan.

![](capturas/05_todas_las_pruebas.png)


Capturas de la app

Tomadas en un teléfono físico con el APK instalado.

Inicio y pasaporte

![](capturas/app_01_inicio.png)

Modo demo: etiquetas

![](capturas/app_02_demo.png)

Detalle de un lugar

![](capturas/app_03_detalle.png)

Sello conseguido

![](capturas/app_04_sello.png)

Modelo 3D en tu espacio

![](capturas/app_05_modelo3d.png)

Error: sin permiso de ubicación

![](capturas/app_06_error_permiso.png)


Qué probar en la app

Modo demo: toca "Modo demo (salón de clases)" y mueve el deslizador. Resultado: las etiquetas aparecen y se desplazan.

Sello: entra al modo demo. Resultado: "¡Sello conseguido: Jardín Principal!" y una palomita en el inicio.

GPS real: toca "Explorar con GPS real" y niega el permiso. Resultado: mensaje rojo "Necesito el permiso de ubicación…".

3D: toca "Modelo 3D en tu espacio" y luego el ícono AR. Resultado: coloca el modelo en el piso (ARCore).


Cómo correr el proyecto

flutter pub get

flutter test

flutter run
