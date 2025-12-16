# Scraping de Google Maps para posibles clientes (n8n)

Workflow de n8n que consume un actor de Apify para extraer datos desde Google Maps y los almacena en una hoja de cálculo de Google Sheets para uso comercial y de marketing. 

## Características

- Ejecución manual mediante un disparador que inicia el scraping.
- Llamada HTTP a un actor de Apify que devuelve resultados de Google Maps según ubicación y término de búsqueda configurados.
- Comparación de resultados nuevos contra registros existentes en Google Sheets para evitar duplicados.
- Inserción/append de nuevas filas con nombre de tienda, dirección, teléfono y página web.

## Estructura del repositorio

- `scrapping_google_maps_posibles_clientes.json`: definición del flujo de n8n con todos los nodos y conexiones, sin secretos embebidos.
- `.env.example`: ejemplo de variables de entorno que debes configurar en tu instancia de n8n.

## Configuración de variables de entorno

1. Copia `.env.example` a tu entorno.
2. Completa los valores reales:

   - `APIFY_GOOGLE_PLACES_URL`: URL completa del actor de Apify que realiza el scraping, incluyendo tu token de API.
   - `GSHEETS_PROSPECTS_DOC_ID`: ID del documento de Google Sheets donde se guardarán los resultados.
   - `GSHEETS_PROSPECTS_SHEET_NAME`: nombre o identificador de la hoja (por ejemplo `Hoja 1`).
   - `N8N_GSHEETS_CREDENTIAL_ID`: ID de la credencial de Google Sheets configurada en n8n.

3. Declara estas variables en tu instancia de n8n como variables de entorno (en la configuración del servidor o contenedor).

## Importar el workflow en n8n

1. Abre tu instancia de n8n.
2. Crea un nuevo workflow.
3. Desde el menú de tres puntos (⋮) en la esquina superior derecha, selecciona **Import from file**.
4. Elige `scrapping_google_maps_posibles_clientes.json` desde tu proyecto.
5. Asigna la credencial de Google Sheets correspondiente en los nodos `Get row(s) in sheet` e `Insertar Google Sheets` si es necesario.
