# Control de Calidad — Recepción de Vehículos (La Paz)

App de una sola página (HTML/CSS/JS, sin frameworks ni instalación) para registrar
la inspección de calidad de motos y autos eléctricos que llegan a la sucursal de
La Paz desde la central de Cochabamba.

## Qué hace
- Registra **VIN**, **modelo**, **tipo de vehículo**, **responsable** y **kilometraje**.
- Checklist técnico con 10 puntos (batería, frenos, luces, llantas, documentos, etc.),
  cada uno calificable como **Bien / Observado / Malo**.
- Permite **tomar o subir fotos** (usa la cámara en celular gracias a `capture="environment"`)
  y las adjunta al registro.
- Guarda un **historial filtrable** por tipo, estado o búsqueda de VIN/modelo.
- Cada registro se puede **exportar/imprimir como reporte** (botón "Exportar / Imprimir").
- Botón para exportar **todo el historial como respaldo en JSON**.

## Cómo subirlo a GitHub Pages (gratis, en 5 minutos)
1. Crea un repositorio nuevo en GitHub (por ejemplo `qc-vehiculos-lapaz`).
2. Sube el archivo `index.html` (y este `README.md`) al repositorio.
3. Ve a **Settings → Pages**.
4. En "Source" elige la rama `main` y la carpeta `/ (root)`, luego **Save**.
5. En un par de minutos GitHub te dará un link tipo:
   `https://tu-usuario.github.io/qc-vehiculos-lapaz/`
6. Comparte ese link con el equipo que recibe los vehículos — funciona desde el
   celular directamente en el navegador, no necesita instalar nada.

## Importante sobre los datos
Esta versión guarda los registros en el **navegador de cada persona** (localStorage),
no en un servidor compartido. Esto significa:
- Es perfecto para empezar rápido y probarlo sin costo ni backend.
- **Cada persona que abra el link en su propio celular/computadora verá solo
  sus propios registros**, no los de sus compañeros.
- Para tener un historial compartido entre todos los asesores (recomendado a
  mediano plazo), lo ideal sería conectar la app a una base de datos simple
  (por ejemplo Google Sheets, Airtable o Firebase). Si quieres, puedo ayudarte
  a dar ese siguiente paso más adelante.

Por eso, mientras tanto, se recomienda usar el botón **"Exportar respaldo (JSON)"**
regularmente para no perder información, o centralizar la carga de vehículos en
un solo dispositivo/usuario designado.

## Personalizar el checklist
Los puntos de inspección están en el archivo `index.html`, dentro de la lista
`CHECKLIST_ITEMS` (cerca de la línea con `const CHECKLIST_ITEMS = [...]`).
Puedes agregar, quitar o renombrar puntos ahí mismo, por ejemplo si quieren
diferenciar preguntas específicas para motos vs. autos.
