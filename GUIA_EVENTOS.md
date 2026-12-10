# Guía para publicar eventos en Oportunidades HN

## Categorías permitidas

Usa **una sola categoría por evento** en `categoria`. Solo se permiten los 11 nombres de esta lista, escritos tal cual, con las mismas mayúsculas y tildes. No uses abreviaturas ni nombres anteriores. Si un evento encaja en más de una, elige la que describe su propósito principal.

| Categoría (valor exacto) | Cuándo usarla |
| --- | --- |
| Ferias de Empleo y Reclutamiento | Ferias de empleo, entrevistas y jornadas cuyo fin principal es contratar. |
| Emprendimiento y Negocios | Apoyo a emprendedores, ruedas de negocios y ferias centradas en comercializar emprendimientos. |
| Educación y Formación | Cursos, talleres, becas y capacitaciones, incluso si el tema es artístico. |
| Tecnología e Innovación | Charlas, encuentros y demostraciones centrados en tecnología o innovación. |
| Ferias y Exposiciones | Exposiciones y ferias temáticas o comerciales sin una categoría más específica. |
| Cultura y Arte | Conciertos, arte, patrimonio y programación cultural. |
| Entretenimiento | Espectáculos y actividades cuyo fin principal es el entretenimiento. |
| Salud y Bienestar | Jornadas de salud, prevención y bienestar. |
| Deportes y Recreación | Torneos, actividades físicas y recreativas. |
| Comunidad y Desarrollo Social | Voluntariado, actividades comunitarias e iniciativas de inclusión social. |
| Otro | Úsala solo si ninguna de las anteriores encaja. |

## Antes de publicar

1. Confirma el evento en el anuncio oficial o con el organizador. Verifica título, organizador, fechas, sede o modalidad y forma de participar. Comprueba por separado la fecha límite de inscripción si la hay.
2. Busca primero en [`eventos.json`](eventos.json). Si el mismo organizador anunció el mismo evento para las mismas fechas y sede, actualiza la entrada existente en lugar de duplicarla.
3. Resume el propósito en `descripcion`. Pon inscripción, costo, cupo, público objetivo, requisitos, documentos y programa en `informacion_participacion` cuando estén confirmados. No supongas que la entrada es gratis ni inventes datos ausentes.
4. Usa enlaces HTTPS completos y verificados. No pegues enlaces truncados ni valores como `N/A`. Para el afiche, usa una URL pública directa, preferiblemente estable. Si solo hay un QR, comprueba el destino antes de añadirlo.
5. Comprueba que se vea bien en la [página de Eventos](https://www.oportunidadeshn.com/p/eventos.html): ficha, categoría, fechas y botones de participación.

## Formato del archivo

- Conserva el objeto raíz con `actualizado` y el arreglo `eventos`. Agrega cada entrada como un objeto dentro de `eventos`. Si entregas solo eventos para pegar, no dupliques la cabecera ni el arreglo exterior.
- **`titulo`, `organizador`, `ciudad`, `modalidad`, `lugar`:** usa los nombres oficiales. Escribe las ciudades completas; si son varias, sepáralas por coma. En `lugar`, pon la sede o la plataforma confirmada. Usa la modalidad que indique la fuente, por ejemplo, `Presencial`.
- **`fecha_inicio`, `fecha_fin`, `hora`:** fechas en `AAAA-MM-DD`; si dura un día, repite la fecha. La fecha final no puede ser anterior al inicio. No uses el cierre de inscripción como fecha del evento; anótalo en participación. Indica el horario local de Honduras cuando corresponda. Si no se especifica, no lo inventes.
- **`imagen`, `enlace`, `whatsapp`:** usa campos separados. Para WhatsApp de Honduras, escribe `504` seguido de los ocho dígitos, sin `+`, espacios ni guiones. No publiques contactos privados. Usa `""` cuando no haya un valor confirmado; no uses `null`.
- **`destacado`, `activo`:** son booleanos sin comillas. Por defecto, `destacado: false`. Usa `activo: true` para eventos confirmados que deban mostrarse; desactiva los cancelados. Antes de guardar, valida el JSON: comillas dobles, comas entre objetos y sin coma después del último elemento.

### Ejemplo ficticio de un objeto para el arreglo

```json
{
  "titulo": "Taller de orientación laboral",
  "organizador": "Nombre del organizador",
  "categoria": "Educación y Formación",
  "ciudad": "Tegucigalpa",
  "modalidad": "Presencial",
  "fecha_inicio": "2027-01-20",
  "fecha_fin": "2027-01-20",
  "hora": "9:00 a. m. a 11:00 a. m.",
  "lugar": "Lugar confirmado por el organizador",
  "descripcion": "Taller sobre preparación del CV y entrevistas.",
  "informacion_participacion": "Consultar los requisitos y el cupo con el organizador.",
  "imagen": "",
  "enlace": "",
  "whatsapp": "",
  "destacado": false,
  "activo": true
}
```
