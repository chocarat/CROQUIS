# CROQUIS · Levantamientos

> **Aviso.** Esta aplicación se ha creado para uso personal de su autor y se publica tal cual, sin garantía de ningún tipo. Quien la utilice lo hace bajo su exclusiva responsabilidad. El autor no responde de los daños, pérdidas de datos o perjuicios derivados de su uso, ni de la exactitud de los documentos que genera, que debe revisar y firmar el técnico competente. No sustituye al criterio profesional ni a la normativa aplicable.

PWA para organizar levantamientos in situ: datos del expediente, fotos en ráfaga guardadas directamente en la carpeta, fotos de croquis con sus medidas y un Word de apoyo.

**Abrir la app:** https://chocarat.github.io/CROQUIS/index.html

## Qué hace
- Organiza cada expediente en **levantamientos** (planta baja, planta 1, cubierta…).
- Hace ráfagas de fotos que van directas a la carpeta del expediente, sin escribir pies.
- Guarda las fotos de los croquis y planos hechos a mano, con su descripción y cotas.
- Permite marcar las fotos singulares con pie, para que salgan en el Word.
- Genera un Word por levantamiento o de todo el expediente.
- Funciona sin conexión una vez instalada. Solo la generación del Word necesita internet, para cargar la librería.
- Sincroniza con una carpeta (OneDrive) para trabajar entre móvil y ordenador.

## Cómo funciona

### Sin servidor
No hay cuenta ni servidor propio. La app se descarga desde GitHub Pages y todos los datos se guardan en el navegador del dispositivo (IndexedDB). Es independiente del resto de apps de la suite, aunque comparten dominio.

### Expediente y levantamientos
Un **expediente** reúne los datos generales: nombre de la obra, tipo de elemento (vivienda, local, oficina, edificio, nave, terreno), titular, dirección, referencia catastral, descripción, plano de situación y fotografías de fachada. Cada **levantamiento** corresponde a una parte del trabajo, con su nombre, fecha, fotos, croquis y observaciones.

### La ráfaga
Es el centro de la app. La cámara se abre dentro de la app y cada disparo guarda la foto original directamente en la carpeta del expediente. Los nombres llevan un prefijo del levantamiento y la fecha y hora de la toma, por ejemplo `prefijo_20260101_103000.jpg`, así que las fotos quedan ordenadas sin escribir nada. Al terminar, la bandeja permite elegir las pocas que deben salir en el Word, ya con su pie.

### Fotos singulares y croquis
- **Fotos singulares:** las que se marcan al terminar la ráfaga o se añaden a mano. Llevan pie de foto y salen en el Word.
- **Croquis y planos:** fotografías de los croquis hechos a mano, con el escáner de documentos del móvil. Cada una lleva su descripción (planta, cotas, observaciones). Los originales se guardan en la subcarpeta `Croquis` y los croquis salen en el Word.

### Carga ligera
La lista de expedientes es solo un índice. Los datos completos de cada expediente se cargan al abrirlo y se guardan por separado. Así la app arranca rápido aunque haya muchos levantamientos con fotos.

### Carpeta de guardado
En Ajustes se elige una carpeta, normalmente dentro de OneDrive. La app escribe en ella:
- Los originales de las fotos, en `Fotos` (o `Fotos_expediente`, o una subcarpeta por expediente, según el ajuste).
- Los croquis, en `Croquis`.
- Los Word generados.
- La copia automática (`lev-autocopia.json`).
- La carpeta `Intercambio`, con un JSON por expediente.

Si en ese momento no hay permiso para escribir, las fotos quedan pendientes dentro de la app y se vuelcan con **Guardar ahora**.

### Tres tipos de copia
| Copia | Contenido | Para qué sirve |
|---|---|---|
| Copia automática | Ajustes y lista de expedientes | Recuperar la estructura |
| Exportar JSON | Copia completa, con todos los expedientes y fotos | Copia de seguridad total |
| Intercambio | Un JSON por expediente (`lev-….json`) | Pasar el trabajo entre dispositivos |

### Trabajar en varios dispositivos
Los datos generales se rellenan cómodamente en el ordenador y el levantamiento se hace en el móvil. Con **Sincronizar con la carpeta**, la app lee los JSON de `Intercambio` y trae los expedientes nuevos o actualizados. El servicio de sincronización de archivos (OneDrive, FolderSync) mueve los JSON entre dispositivos.

## Instalación
En Chrome, abre la dirección y pulsa **Instalar** en la barra de direcciones (ordenador) o **Añadir a pantalla de inicio** (móvil).

## Archivos
| Archivo | Función |
|---|---|
| `index.html` | La app completa |
| `sw.js` | Funcionamiento sin conexión |
| `manifest.json` | Datos de instalación e iconos |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Iconos |
| `guia.pdf` | Guía de uso (botón ? de la app) |

## Historial de versiones
### v2.0
- Registro y ajustes ligeros.
- Datos de cada expediente cargados al abrirlo y guardados por separado.
- Intercambio con un JSON por expediente.
- Fotos de la ráfaga guardadas directamente en la carpeta del expediente.

### v1.x
- Versiones iniciales (sin documentar).

## Autor y licencia
© 2026 Javier Peña Alcalde. Licencia MIT.
Usa [docx](https://github.com/dolanmiu/docx) (MIT) para generar el Word.
