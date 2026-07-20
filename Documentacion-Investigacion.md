# Fase 1 – Investigación
## Traductor de Lenguaje de Señas para el Sector Salud

**Universidad:** FET
**Ciudad:** Neiva, Huila
**Autores: Ronald Cedeño, Nikolas Farfan , Kevin Silva

---

## 1. Definición del problema

En Colombia, la comunicación entre el personal médico y los pacientes con discapacidad auditiva presenta barreras significativas debido a la escasa presencia de intérpretes de Lengua de Señas Colombiana (LSC) en instituciones de salud. Esto genera diagnósticos incompletos, errores en la atención, y vulneración del derecho a la salud en condiciones de igualdad.

## 2. Justificación

En Neiva, Huila, y en general en el sector salud regional, la disponibilidad de intérpretes certificados en Lengua de Señas Colombiana (LSC) es limitada, lo que dificulta una atención médica equitativa para pacientes sordos. Esta herramienta busca ofrecer una solución accesible y de bajo costo que cualquier IPS o centro de salud de la región pueda implementar, sin depender de infraestructura tecnológica avanzada.

El desarrollo de una herramienta digital de traducción básica permite a cualquier centro de salud, sin importar su tamaño o presupuesto, ofrecer una primera capa de comunicación con pacientes sordos, sin depender de la disponibilidad de un intérprete humano en todo momento. Al no requerir inteligencia artificial ni hardware especializado, el sistema es económico, mantenible y replicable.

## 3. Objetivo general

Desarrollar una aplicación web que traduzca palabras y frases a imágenes o GIF representativos del lenguaje de señas, para facilitar la comunicación entre personal médico y pacientes con discapacidad auditiva.

## 4. Objetivos específicos

1. Diseñar una base de datos relacional que almacene palabras, categorías e imágenes/GIF asociados.
2. Implementar un backend en Flask con operaciones CRUD para gestionar el catálogo de señas.
3. Desarrollar una interfaz web intuitiva para que el personal médico busque palabras y visualice su traducción.
4. Implementar un panel administrativo para la gestión de contenido (palabras, imágenes, categorías).
5. Validar el sistema mediante pruebas funcionales con usuarios reales o simulados.

## 5. Alcance

El sistema permite registrar palabras y frases en una base de datos junto con su representación visual (imagen o GIF), buscarlas desde una interfaz web, y administrarlas mediante un panel de control con autenticación básica.

## 6. Limitaciones

- No traduce voz ni texto libre mediante IA; solo busca coincidencias en la base de datos.
- No reconoce señas mediante cámara (no hay visión por computadora).
- No traduce gramática compleja de LSC (estructura sintáctica propia de la lengua de señas), solo palabras/frases predefinidas.
- Requiere que el diccionario de señas sea alimentado manualmente por un administrador.

## 7. Beneficios

- Mejora la comunicación en la atención médica con pacientes sordos.
- Bajo costo de implementación (no requiere licencias de IA ni hardware especial).
- Fácil de mantener y ampliar (solo se necesita agregar registros a la base de datos).
- Escalable a otros sectores (educación, atención al cliente, etc.).

## 8. Usuarios del sistema

| Rol | Descripción |
|---|---|
| Administrador | Gestiona el catálogo de palabras, imágenes y GIF; crea/edita/elimina contenido |
| Personal médico / usuario | Busca palabras o frases y visualiza la traducción en señas |
