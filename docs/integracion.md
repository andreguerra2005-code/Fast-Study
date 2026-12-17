# Integración de Gemini API - Fast Study

## 1. Descripción de la integración

Fast Study es una aplicación educativa dirigida a estudiantes de secundaria y colegio, que busca mejorar la retención de conocimientos mediante tarjetas de estudio interactivas, repetición espaciada y gamificación.

La integración de Gemini API permite generar automáticamente tarjetas de estudio con preguntas y respuestas breves, adaptadas al nivel académico del estudiante.

## 2. Información técnica

- API: Gemini API.
- Proveedor: Google.
- Modelo: Gemini 3.5 Flash-Lite.
- Método HTTP: POST.
- Formato de intercambio: JSON.
- Herramienta de prueba: Postman.

## 3. Endpoint

https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent

## 4. Encabezados (Headers)

| Encabezado | Valor |
|---|---|
| Content-Type | application/json |
| x-goog-api-key | TU_CLAVE |

La clave real se mantiene fuera del repositorio por motivos de seguridad.

## 5. Cuerpo de la solicitud (Body)

```json
{
  "contents": [
    {
      "parts": [
        {
          "text": "Actúa como un asistente educativo para estudiantes de secundaria. Genera 3 tarjetas de estudio sobre la fotosíntesis. Cada tarjeta debe contener una pregunta y una respuesta breve, clara y fácil de memorizar. Utiliza un lenguaje adecuado para estudiantes de colegio."
        }
      ]
    }
  ]
}
```

## 6. Finalidad de la prueba

Comprobar que Gemini API puede generar contenido educativo relevante para Fast Study, facilitando la creación de flashcards y ofreciendo una experiencia de aprendizaje personalizada.

La prueba se realiza con contenido académico de demostración, sin utilizar información personal de los estudiantes.

## 7. Alcance de la integración

La funcionalidad ha sido probada mediante solicitudes HTTP en Postman. Su incorporación a la interfaz de Fast Study corresponde a una etapa posterior de desarrollo.
