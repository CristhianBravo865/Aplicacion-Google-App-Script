# Recomendador de recetas con Google Apps Script

Genera un plan semanal de comidas a partir de las preferencias que una persona envía en un formulario. Está pensado para quienes tienen poco tiempo para planificar qué cocinar y terminan repitiendo comidas poco saludables.

Funciona dentro de Google Workspace, con Google Forms, Google Sheets y Google Apps Script, y consulta recetas en la API de [Spoonacular](https://spoonacular.com/food-api).

## Cómo funciona

1. La persona completa un **formulario de Google Forms** con lo que le gusta desayunar, almorzar y cenar, los ingredientes que prefiere y su tipo de dieta.
2. Al enviarse el formulario, un disparador ejecuta `onFormSubmit` en Apps Script.
3. Para cada comida de los 7 días, el script elige una de las preferencias, la traduce al inglés con `LanguageApp` y busca recetas en Spoonacular filtrando por la dieta indicada.
4. Escribe el resultado en la hoja **Dashboard**: día, tipo de comida, receta, ingredientes, preparación, calorías e imagen.

Si la API no devuelve resultados para una preferencia, la celda lo indica para que la persona pruebe con otras opciones.

## Tecnologías

- Google Apps Script (JavaScript)
- Google Forms y Google Sheets
- `LanguageApp` para traducir las preferencias
- API REST de Spoonacular

## Instalación

1. Crea un formulario con estas preguntas, en este orden: preferencias de desayuno, preferencias de almuerzo, preferencias de cena, ingredientes preferidos y tipo de dieta.
2. Vincula el formulario a una hoja de cálculo y abre **Extensiones > Apps Script** desde la hoja.
3. Copia el contenido de [`Codigo.gs`](Codigo.gs) en el editor.
4. Consigue una clave gratuita de la API de Spoonacular y guárdala en **Configuración del proyecto > Propiedades del script** con el nombre `SPOONACULAR_API_KEY`. La clave no va en el código.
5. En **Activadores**, crea uno para `onFormSubmit` con el evento "Al enviar el formulario".

Cada envío del formulario regenera el plan en la hoja Dashboard.

## Limitaciones

- El plan gratuito de Spoonacular limita las consultas diarias, y cada plan semanal hace varias.
- La traducción automática de las preferencias puede afectar la búsqueda cuando se trata de platos locales.

## Contexto

Proyecto universitario desarrollado en equipo en la Universidad Nacional de San Agustín de Arequipa (UNSA), 2025.

**Autores:** Cristhian Matías Bravo Arredondo y Alexis Humberto Sota Zeballos ([@AlexisSota](https://github.com/AlexisSota))

### Referencia

Fernandez, M. A., Desroches, S., Marquis, M. y Provencher, V. (2020). *Meal planning as a strategy to support healthy eating*. Nutrition Science en évolution, 17(3), 12-16.
