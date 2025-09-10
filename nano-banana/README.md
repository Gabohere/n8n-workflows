# 🍌 Nano Banana - Combinador de Imágenes con IA

Un workflow de n8n que utiliza Google Gemini 2.5 Flash para combinar elementos de dos imágenes, especialmente útil para crear fotos de productos de moda combinando prendas con modelos.

## ¿Qué hace este workflow?

- Recibe dos imágenes a través de un webhook
- Procesa y organiza las imágenes (vestido/prenda y modelo)
- Utiliza Google Gemini AI para combinar los elementos
- Retorna una imagen profesional con la prenda colocada en el modelo

## Cómo importar el workflow a tu proyecto n8n

1. **Descarga el archivo JSON**
   - Descarga o copia el archivo `nano-banana.json` de esta carpeta

2. **Importa en n8n**
   - Abre tu instancia de n8n
   - Ve a la sección de workflows
   - Haz clic en "Import from File" o "Importar desde archivo"
   - Selecciona el archivo `nano-banana.json`
   - Confirma la importación
   - o pega el json que copiaste desde el repositorio

3. **Configuración requerida**
   
   **⚠️ IMPORTANTE: Debes configurar tu API Key de Google AI Studio**
   
   - Ve al nodo "HTTP Request1"
   - En los headers, cambia `"cambiar_token"` por tu API Key real de Google AI Studio
   - Para obtener tu API Key:
     1. Ve a [Google AI Studio](https://aistudio.google.com/)
     2. Inicia sesión con tu cuenta de Google
     3. Ve a "Get API Key" y genera una nueva clave
     4. Copia la clave y pégala en el workflow
     5. Es importante que el proyecto seleccionado tenga asociado datos de facturación

4. **Personalización del prompt (opcional)**
   - En el nodo "HTTP Request1", puedes modificar el texto del prompt
   - El prompt actual está optimizado para combinar prendas con modelos
   - Ajústalo según tus necesidades específicas

## Cómo usar el workflow

1. **Activa el workflow** en n8n
2. **Obtén la URL del webhook** desde el nodo "Webhook - Receive Multiple Images"
3. **Envía una petición POST** con dos imágenes:
   - Usa `multipart/form-data`
   - Nombres de campos: `dress` (prenda) y `model` (modelo)
   - O alternativamente: `image1` y `image2`

**Ejemplo con curl:**
```bash
curl -X POST \
  -F "dress=@ruta/a/tu/prenda.jpg" \
  -F "model=@ruta/a/tu/modelo.jpg" \
  https://tu-instancia-n8n.com/webhook/generate-video-from-images
```

4. **Recibe la imagen combinada** como respuesta binaria

## Estructura del workflow

- **Webhook**: Recibe las imágenes
- **Process Two Images**: Procesa y organiza las imágenes en base64
- **HTTP Request1**: Llama a Google Gemini AI
- **Convert to File**: Convierte la respuesta a formato binario
- **Respond to Webhook**: Retorna la imagen final

## Requisitos

- Instancia de n8n funcionando
- API Key de Google AI Studio
- Imágenes en formato JPG/PNG

## Casos de uso

- **E-commerce de moda**: Mostrar cómo se ve una prenda en diferentes modelos
- **Catálogos virtuales**: Crear fotos de productos sin sesiones fotográficas
- **Pruebas virtuales**: Visualizar combinaciones de ropa
- **Marketing digital**: Generar contenido visual personalizado

---

[← Volver al índice principal](../README.md)
