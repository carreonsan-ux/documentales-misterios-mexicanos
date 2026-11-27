# Documentales de Misterios Mexicanos

Sistema de producción para crear documentales largos de YouTube (formato horizontal 16:9) sobre **misterios reales y leyendas urbanas mexicanas**, con investigación verificable, narración atractiva y una carpeta de producción lista para editar.

Este proyecto toma como referencia estructural el flujo de producción por etapas de [vox-style-documentary](https://github.com/ai-playbooks/vox-style-documentary), pero contiene instrucciones originales adaptadas a otro canal, otra duración, un enfoque documental y una producción visual flexible. No es afiliado ni está respaldado por el proyecto de referencia.

## Qué produce

A partir de un caso o una idea, prepara:

- expediente de investigación con fuentes primarias y secundarias, citas localizables y nivel de confianza;
- clasificación editorial: misterio documentado, leyenda urbana o relato ficticio claramente identificado;
- guion de voz en off para un episodio de 12–20 minutos (ajustable), con gancho, preguntas narrativas y cierre;
- mapa de capítulos, cronología y lista de afirmaciones que requieren verificación;
- storyboard 16:9 sincronizado por bloques, con escenas en movimiento, recursos de archivo, mapas, documentos y recreaciones señaladas;
- búsqueda y registro de recursos visuales reutilizables, con licencia comprobada, enlace de fuente/descarga y crédito listo;
- títulos, miniaturas, descripción, capítulos, etiquetas, comentario fijado y derivados para Shorts;
- lista de control de edición, derechos, exactitud y publicación.

El sistema busca mejorar la claridad, la retención y el atractivo del empaque editorial; **no promete vistas ni viralidad**. Los títulos despiertan curiosidad sin presentar como probado lo que sigue sin resolverse.

## Archivos

| Archivo | Uso |
|---|---|
| `SYSTEM_PROMPT.md` | Instrucciones autónomas para el agente de investigación y producción. |
| `templates/EXPEDIENTE_DEL_CASO.md` | Plantilla de fuentes, afirmaciones, versiones y licencias. |
| `templates/PAQUETE_DE_EPISODIO.md` | Entrega de guion, capítulos, storyboard y materiales de publicación. |
| `LICENSE` | Licencia de los materiales originales de este repositorio. |

## Uso rápido

1. Entrega `SYSTEM_PROMPT.md` al agente o pégalo en las instrucciones de tu herramienta.
2. Inicia con un caso concreto (persona, lugar, suceso, fecha aproximada) o pide una lista de propuestas documentables.
3. Revisa el expediente y aprueba el ángulo antes de desarrollar el guion completo.
4. Usa el paquete de episodio para grabación, edición, verificación y publicación.
5. Guarda los archivos de cada episodio fuera de las plantillas; actualiza el registro de ideas para no repetir temas.

Ejemplo de petición: «Investiga el caso de [caso/lugar] y prepara un documental de 15 minutos para YouTube, 16:9. Distingue lo comprobado de las versiones populares y encuentra material visual con licencia reutilizable. No escribas el guion final hasta mostrarme el expediente y los ángulos posibles».

## Enfoque editorial del canal

- **Misterio real:** un suceso o pregunta documentada con elementos aún no explicados. Se informa qué se sabe, qué no y qué explicaciones tienen respaldo.
- **Leyenda urbana:** relato que circula en una comunidad. Se investigan su origen, variantes, lugares y contexto; que una historia sea popular no prueba que haya ocurrido.
- **Ficción o dramatización:** se presenta como tal, sin venderla como caso real. Una recreación visual no equivale a evidencia.

Usa títulos concretos anclados en el caso —por ejemplo, «El expediente de [caso]: qué sabemos y qué sigue sin respuesta»— en vez de títulos genéricos como «El misterio más aterrador». No conviertas rumores, notas sin fuente o coincidencias en conclusiones.

## Producción y herramientas

El sistema es independiente del editor. Puede preparar materiales para una edición con voz en off, entrevistas, mapas, fotografías, documentos, video de archivo y recreaciones. Si se genera video con IA, especifica el movimiento de cámara/acción y conserva continuidad; las imágenes fijas con zoom no deben fingir ser metraje documental. Identifica las recreaciones cuando puedan confundirse con material real.

Los recursos de archivo se descargan únicamente cuando la página oficial del recurso permite la reutilización bajo una licencia identificada o como dominio público. Guarda el crédito y evidencia de licencia junto al recurso. «Encontrado en Google», «gratis» o «Creative Commons» sin versión y condiciones verificadas no son licencias suficientes.

## Calidad y retención

El ritmo se apoya en preguntas concretas, evidencia que responde o complica cada pregunta, transiciones claras y promesas narrativas que sí se resuelven. El hook debe presentar el caso y la incógnita central; los capítulos deben avanzar la investigación, no repetir la introducción. Se proponen variantes de título/miniatura para pruebas futuras, pero se evita sacrificar exactitud por CTR.

## Créditos

Inspiración de estructura de producción: [ai-playbooks/vox-style-documentary](https://github.com/ai-playbooks/vox-style-documentary). El texto, las plantillas y las reglas editoriales de este repositorio se redactaron de forma independiente.
