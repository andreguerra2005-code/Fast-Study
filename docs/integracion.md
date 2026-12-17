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
## 8. Resultados de la prueba exitosa

La solicitud realizada mediante Postman permitió comprobar el funcionamiento de Gemini API para la generación automática de tarjetas de estudio en Fast Study.

| Indicador | Resultado |
|---|---|
| Código HTTP | 200 OK |
| Tiempo de respuesta | 1,38 segundos |
| Tamaño de respuesta | 1,55 KB |
| Modelo | Gemini 3.5 Flash-Lite |
| Tema académico | Fotosíntesis |
| Funcionalidad | Generación automática de flashcards |

La respuesta obtenida contiene contenido educativo en formato JSON, con preguntas y respuestas adaptadas a estudiantes de secundaria.

## 9. Prueba de error y solución

Se realizó una prueba intencional utilizando una clave API incorrecta.

- Código de error: 400 Bad Request.
- Estado: INVALID_ARGUMENT.
- Mensaje: API key not valid. Please pass a valid API key.
- Causa: uso de una clave API inválida.
- Solución: sustituir la clave incorrecta por una clave válida generada en Google AI Studio.

Durante las pruebas también se presentó un error 503 Service Unavailable, relacionado con la alta demanda del modelo seleccionado.

Para solucionar este inconveniente se utilizó Gemini 3.5 Flash-Lite, obteniendo posteriormente una respuesta exitosa de código 200.

## 10. Seguridad y uso responsable

- La clave API real no se publica en GitHub.
- En la documentación se utiliza el marcador TU_CLAVE.
- Las pruebas se realizan exclusivamente con contenido académico de demostración.
- No se utilizan datos personales de estudiantes.
- Se recomienda almacenar la clave mediante variables de entorno o un gestor de secretos.
- Se deben respetar los límites de solicitudes y consumo establecidos por Google.
- El contenido generado por inteligencia artificial debe ser revisado para garantizar su precisión académica.

## 11. Conclusión técnica

Las pruebas realizadas demuestran la viabilidad técnica de utilizar Gemini API como herramienta de generación de contenido educativo para Fast Study.

Esta funcionalidad permitirá facilitar la creación de tarjetas de estudio, personalizar el aprendizaje y optimizar el tiempo de repaso de los estudiantes. Su implementación dentro de la interfaz de la aplicación constituye una etapa posterior del desarrollo.

Comprobar que Gemini API puede generar contenido educativo relevante para Fast Study, facilitando la creación de flashcards y ofreciendo una experiencia de aprendizaje personalizada.

La prueba se realiza con contenido académico de demostración, sin utilizar información personal de los estudiantes.

## 7. Alcance de la integración

La funcionalidad ha sido probada mediante solicitudes HTTP en Postman. Su incorporación a la interfaz de Fast Study corresponde a una etapa posterior de desarrollo.
