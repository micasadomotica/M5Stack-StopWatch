# Plan de la pantalla Radar

Estado: primera implementación local de la integración y la pantalla de selección.
El firmware instalado sigue sin modificarse. La integración está en el directorio
hermano `dragon-ball-radar-ha`, preparada para un repositorio independiente.

## Navegación acordada

Desde la pantalla principal, botón naranja (`button_a`, GPIO2, `Button Yellow`):

- Pulsación simple: abrir Radar.
- Dos pulsaciones rápidas: abrir Dispositivos.
- Pulsación larga de 700 ms: conservar acceso a la alarma.
- Ventana propuesta para distinguir doble pulsación: 300 ms. La simple debe
  esperar a que cierre esa ventana para no ejecutar ambas acciones.
- Con pantalla apagada, la primera pulsación solo despierta el dispositivo.
- Conservar navegación interna actual y ofrecer vuelta a inicio desde Radar.

## Personas automáticas

- Home Assistant obtiene las entidades `person` con `device_trackers` no vacío.
- Mostrar una entrada por persona, con su nombre visible; no duplicar sus móviles.
- Una persona sin trackers queda excluida y aparece automáticamente cuando se le
  asigne uno. La lista se actualiza sin recompilar firmware.
- Tener tracker asignado y tener posición utilizable son condiciones distintas.
  Mantener la persona en la lista si pierde ubicación, mostrando «Sin ubicación».
- Usar la posición publicada por `person` inicialmente. Si tiene varios trackers,
  HA decide la fuente; no asumir que siempre aporta coordenadas GPS.
- Enviar al radar identificador, nombre, disponibilidad, coordenadas válidas,
  precisión cuando exista y fecha de actualización de la posición. No usar la
  hora de cualquier cambio de atributo como garantía de una posición reciente.
- No inventar posiciones ni representar una coordenada antigua como actual.

## Hasta cinco trackers adicionales

Requisito: cinco ranuras opcionales e independientes de las personas, configurables
desde Home Assistant para llaves, mascotas u otros objetos.

- Nombres de controles: «Radar · Tracker 1» a «Radar · Tracker 5».
- Cada desplegable permite elegir `device_tracker` o «Ninguno».
- Mostrar nombre amigable e identificador para distinguir nombres repetidos.
- Guardar entity_id como referencia, persistir las elecciones en HA y evitar
  duplicados entre ranuras. Las ranuras vacías no aparecen en el dispositivo.
- Un tracker sin coordenadas puede figurar como objetivo, pero se muestra
  «Sin ubicación GPS» y no se dibuja un punto en el minimapa.
- Actualizar catálogo al añadir, eliminar o renombrar trackers. Si desaparece
  uno seleccionado, avisar sin sustituirlo por otro automáticamente.

## Arquitectura propuesta, por concretar al implementar

Home Assistant administra el catálogo, las elecciones y las actualizaciones;
ESPHome recibe los objetivos y dibuja la pantalla. Usar la API nativa de ESPHome
para enviar datos mediante acciones definidas por el firmware, sin incrustar un
token de administrador de HA en el dispositivo.

Un `select` estándar de ESPHome no descubre por sí solo el registro de trackers
de HA: sus opciones se declaran en la configuración. Para desplegables dinámicos
y persistentes se propone una integración complementaria en HA, con cinco
entidades select de configuración vinculadas al dispositivo físico existente.
Verificar esa vinculación en el registro antes de implementar; no crear un
segundo dispositivo con el mismo nombre ni modificar internamente ESPHome.
Alternativa más sencilla: helpers en un panel, si se renuncia a que los cinco
controles figuren directamente en la ficha del dispositivo.

La sincronización debe ocurrir al conectar/reconectar el radar, al modificar
la selección y cuando cambien los datos relevantes. Limitar tamaño y frecuencia
de mensajes; conservar identidad de selección aunque cambie el orden de la lista.

## Alta y persona asociada

Requisito acordado: al registrar cada radar, ofrecer un selector de persona de HA
para asociar su portador habitual. Guardar la asociación por radar, editable después
desde las opciones de la integración. Permitir dejarla sin asignar; en ese caso el
modo relativo indicará «Selecciona portador» en vez de asumir un origen.

En el minimapa futuro, la posición de esa persona será el origen y se representará
con el triángulo rojo centrado. Los objetivos se colocarán respecto a ese origen.
Sin coordenadas válidas y recientes del portador, no calcular distancias nuevas.
Asociar una persona no demuestra que esa persona lleve físicamente el radar.
La detección automática del portador sigue siendo una fase posterior.
Propuesta inicial: mapa orientado al norte; no interpretar el triángulo como rumbo
real sin una fuente de orientación adecuada.

## Distribución de la integración

La integración se alojará en el GitHub de micasadomotica, preparada para instalarse
desde HACS/Marketplace. Propuesta: repositorio propio para la integración,
separado del fork de firmware, con `custom_components/dragon_ball_radar`, versiones,
documentación y validaciones de publicación. La instalación como repositorio
personalizado no implica inclusión automática en el catálogo público.
No publicar datos reales de personas, coordenadas ni credenciales.

## Uso fuera de casa: investigación pendiente

Objetivo solicitado: enlace BLE entre radar y móvil, con el móvil actuando como
puente a HA por Internet. La documentación revisada de Companion describe sensores
Bluetooth y balizas, pero no ofrece un puente genérico para nuestro protocolo BLE.
No asumir que instalar la integración mediante HACS añade esa función al móvil.

Para cumplir el enlace BLE habrá que desarrollar una aplicación puente móvil o
una función en Companion que sea aceptada por el proyecto. El diseño debe incluir
autenticación de acceso a HA, autorización del enlace BLE, reconexión y pruebas
con pantalla del móvil apagada. Elegir Android/iOS antes de cerrar la arquitectura.
Separar el formato de datos Radar del transporte para reutilizarlo por Wi-Fi o BLE.

Alternativa a evaluar para prototipo: punto de acceso Wi-Fi del móvil. El hotspot
por sí solo no permite a HA iniciar una conexión hacia el ESP32 remoto; hace falta
enrutamiento adecuado o un transporte saliente autenticado. Una URL remota de HA
no transporta automáticamente la API nativa de ESPHome.

## Fases posteriores

- Minimapa a partir del objetivo seleccionado en Radar; decidir si el mapa lleva calles
  o es un plano relativo antes de escoger proveedor y renderizado.
- Usar la asociación del alta como portador; añadir detección automática más adelante.
- Distancia al objetivo calculada con posiciones válidas y suficientemente recientes.
- Uso fuera de casa: el radar necesitará conectividad con HA (por ejemplo, un
  punto de acceso móvil y una ruta de acceso adecuada). Tener un tracker en HA
  no proporciona por sí solo conexión al dispositivo portátil.

## Comprobaciones al implementar

- Pulsación doble no abre Radar antes de Dispositivos.
- Despertar pantalla no dispara acciones de navegación adicionales.
- Personas sin tracker excluidas; personas temporalmente sin posición visibles.
- Cinco ranuras persistentes, sin duplicados y con opción de vaciarlas.
- No duplicar personas por cada tracker asociado.
- Reconexión recupera catálogo y selección; datos sin posición no generan puntos.
- Validar y compilar antes de instalar. No flashear por el mero hecho de editar este plan.

## Primera implementación

- Formulario de alta por dispositivo ESPHome con portador opcional.
- Seis selectores persistentes en una ficha de configuración enlazada: portador y
  cinco trackers. HA 2026.8+ separa las fichas por entrada de integración.
- Catálogo automático, referencias actualizadas al renombrar entidades y aviso de
  referencias desaparecidas. No se asigna ninguna persona o mascota por defecto.
- Acción nativa ESPHome `radar_sync`, protocolo JSON v1 y sensor `Radar API` para
  identificar la acción sin depender del nombre visible del dispositivo.
- Pantalla Radar con lista, portador y estado GPS. La selección permanece por ID
  durante las sincronizaciones; tras reiniciar el firmware se elige el primero.
- Pulsación simple/doble separada; el gesto de despertar queda fuera del detector.
- Límite explícito de 32 objetivos totales y cinco ranuras adicionales; aviso de
  desbordamiento en pantalla. Reenvío cada 30 s y aviso tras 90 s sin datos.
- No se calcula distancia ni se dibuja un minimapa en esta fase. La antigüedad GPS
  se considera desconocida; `last_updated` no se usa como fecha de posición.

## Referencias

- https://esphome.io/components/binary_sensor/#on_multi_click
- https://www.home-assistant.io/integrations/person/
- https://esphome.io/components/select/template/
- https://esphome.io/components/api/
