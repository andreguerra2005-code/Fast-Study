# Fast Study

## 1. Descripción del proyecto

Fast Study es una aplicación educativa dirigida a estudiantes de secundaria y colegio, diseñada para mejorar la organización del estudio, la retención de conocimientos y la preparación para exámenes mediante herramientas digitales interactivas.

La propuesta combina inteligencia artificial, tarjetas de estudio (flashcards), repetición espaciada y gamificación para ofrecer una experiencia de aprendizaje dinámica, accesible y personalizada.

## 2. Objetivo

Facilitar el aprendizaje autónomo de los estudiantes mediante la generación de contenido educativo personalizado, optimizando el tiempo de estudio y reduciendo la monotonía de los métodos tradicionales.

## 3. Funcionalidades propuestas

- Generación automática de flashcards mediante inteligencia artificial.
- Organización de contenidos por asignaturas.
- Repaso mediante repetición espaciada.
- Gamificación mediante puntos, niveles y rachas.
- Seguimiento del rendimiento académico.
- Acceso mediante un modelo de negocio Freemium.

## 4. API integrada

- API: Gemini API.
- Proveedor: Google.
- Modelo: Gemini 3.5 Flash-Lite.
- Método: POST.
- Formato: JSON.
- Herramienta de prueba: Postman.

### Justificación de la elección

- Valor: permite generar preguntas y respuestas educativas de manera automatizada y personalizada.
- Costo: el nivel gratuito facilita las pruebas iniciales del proyecto sin necesidad de contratar un plan de pago.
- Rendimiento: durante la prueba de generación de flashcards se obtuvo una respuesta en 1,38 segundos.
- Escalabilidad: permite incorporar nuevas funcionalidades educativas en futuras versiones.
- Términos de uso: su implementación debe respetar las condiciones de servicio y las políticas de privacidad establecidas por Google.

## 5. Configuración

1. Ingresar a Google AI Studio.
2. Generar una clave API.
3. Abrir Postman y crear una solicitud POST.
4. Configurar el endpoint de Gemini.
5. Agregar los encabezados Content-Type y x-goog-api-key.
6. Utilizar una clave válida de manera privada.
7. Configurar el cuerpo de la solicitud en formato JSON.

La clave real nunca debe publicarse en el repositorio.

## 6. Instrucciones de uso

Para comprobar el funcionamiento de la API, se envía una solicitud con un tema académico y se solicita la generación de tarjetas de estudio.

Ejemplo:

Tema: Fotosíntesis.

Solicitud: Generar tres flashcards con preguntas y respuestas breves, utilizando un lenguaje adecuado para estudiantes de secundaria.

Resultado esperado: contenido educativo organizado en preguntas y respuestas.

La prueba realizada obtuvo un código HTTP 200 OK.

## 7. Resultados de las pruebas

| Prueba | Resultado |
|---|---|
| Generación de contenido educativo | 200 OK |
| Tiempo de respuesta | 1,38 segundos |
| Tamaño de respuesta | 1,55 KB |
| Clave API incorrecta | 400 Bad Request |
| Alta demanda del modelo anterior | 503 Service Unavailable |

## 8. Límites de la API

- El nivel gratuito está sujeto a cuotas de utilización.
- Existen restricciones de solicitudes y tokens según el modelo y el proyecto.
- La disponibilidad del servicio puede variar debido a la demanda.
- El contenido generado puede presentar errores y requiere revisión académica.
- El uso a mayor escala puede generar costos adicionales.

Los límites específicos deben consultarse en Google AI Studio, ya que pueden variar.

## 9. Seguridad y uso responsable

- No publicar claves API en el repositorio.
- Utilizar variables de entorno o gestores de secretos.
- Emplear únicamente información académica de demostración.
- Proteger los datos personales de los estudiantes.
- Revisar la precisión del contenido generado.
- Respetar los términos y políticas del proveedor.
- Revocar y sustituir cualquier clave expuesta accidentalmente.

## 10. Documentación técnica

La información detallada sobre la solicitud, endpoint, encabezados, cuerpo, resultados y manejo de errores se encuentra en:

[Documentación de integración](docs/integracion.md)

## 11. Estado del proyecto

La generación automática de flashcards mediante Gemini API ha sido validada mediante pruebas en Postman.

La incorporación de esta funcionalidad dentro de la interfaz de Fast Study corresponde a una etapa posterior de desarrollo.

## 12. Equipo de trabajo

- Andrea Guerra.
- Angie Becerra.
- Gabriel Dueñas.

## 13. Referencias

- Google AI Studio: https://aistudio.google.com/
- Documentación de Gemini API: https://ai.google.dev/gemini-api/docs
- Precios: https://ai.google.dev/gemini-api/docs/pricing
- Límites de uso: https://ai.google.dev/gemini-api/docs/rate-limits
- Términos de uso: https://ai.google.dev/gemini-api/terms
- Postman: https://www.postman.com/
- GitHub: https://github.com/
