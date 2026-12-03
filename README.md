# Órdenes de aplicación fitosanitaria – HF Berries Olmos

Página web para registrar órdenes de aplicación fitosanitaria con:
- calibración
- dosis por ha, por cilindro y por tanque
- boquillas
- hectáreas
- bandas toxicológicas
- EPP
- mapas

Todo se guarda en **Google Sheets** y los mapas en **Google Drive**.

```
index.html          ← la página (se publica con GitHub Pages)
apps-script/Code.gs ← la API que escribe en Google Sheets (se pega en Apps Script)
```

## 1. Crear la base de datos en Google Sheets

1. Crea un Google Sheet nuevo, por ejemplo "Órdenes de aplicación – Olmos".
2. Ve a **Extensiones › Apps Script**.
3. Borra el contenido de `Código.gs` y pega el de `apps-script/Code.gs`. Guarda.
4. En el menú de funciones elige **configurar** y pulsa **Ejecutar**. Acepta los permisos.
   - Se crean las hojas **Ordenes**, **Productos**, **Mapas** y **Listas**.
   - Se crea la carpeta de Drive "Mapas – Órdenes de aplicación".
   - Se genera una **clave de acceso**.
5. Ve a **Implementar › Nueva implementación**, tipo **Aplicación web**:
   - Ejecutar como: **Yo**
   - Quién tiene acceso: **Cualquier usuario**. Es obligatorio para que la página de GitHub pueda conectarse; la clave protege el acceso.
6. Copia la **URL de la aplicación web**, que termina en `/exec`.
7. En el Sheet, recarga la página y usa el menú **Aplicaciones › Ver URL de la API y clave**.

## 2. Publicar la página en GitHub Pages

1. Sube `index.html` a la raíz del repositorio.
2. Ve a **Settings › Pages › Build and deployment** y en **Source** elige *Deploy from a branch*. Selecciona la rama `main` y la carpeta `/ (root)`.
3. La página queda en `https://<usuario>.github.io/<repositorio>/`.

## 3. Conectar la página

La URL de la API ya está incluida en `index.html`. La primera vez que abras la página aparece **Conexión**; solo ingresa:
- (la URL ya viene llenada)
- la clave,
- tu nombre (queda en la columna "Registrado por").

Esos datos se guardan solo en ese navegador. Cada persona del equipo los ingresa una vez en su celular o PC.

> ⚠️ **Nunca escribas la clave dentro de `index.html`**. La URL sola no permite leer ni escribir; la clave sí. Si la clave se filtra, usa **Aplicaciones › Generar clave nueva** en el Sheet.

## Hojas del Sheet

| Hoja | Contenido |
|---|---|
| **Ordenes** | Una fila por orden. Incluye:<br>• fecha, sector y estado<br>• ha programadas y ejecutadas, % de avance<br>• volumen, tanque, velocidad, boquillas (n°, color, tipo) y presión<br>• caudales y desviación<br>• n° de tanques y agua total<br>• productos con dosis/ha, por cilindro y por tanque<br>• banda más alta y fin de carencia<br>• reingreso y clima<br>• EPP, links de mapas, observaciones y quién registró |
| **Productos** | Una fila por producto de cada orden, para tablas dinámicas de consumo por producto, sector o banda |
| **Mapas** | Archivo y link de Drive de cada mapa |
| **Listas** | Sectores, tipos de aplicación, equipos, operadores, supervisores y productos frecuentes. Lo que agregues aparece como sugerencia en el formulario |

La última columna de **Ordenes** (oculta, `DATOS_APP`) es la que lee la página. **Corrige siempre desde la página**, no editando el Sheet a mano.

## Actualizar el código de Apps Script

Ve a **Implementar › Gestionar implementaciones › ✏️ Editar › Versión: Nueva versión**. Así la URL `/exec` no cambia.
