# ODO-105

Tutor de IA estructurado para **Principios de Odontología (ODO-105)**, Doctor en Odontología, Universidad Nacional Pedro Henríquez Ureña (UNPHU). Es una aplicación web de un solo fichero: no necesita servidor ni instalación.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25211972.svg)](https://doi.org/10.5281/zenodo.25211972)

**Usar la app:** https://campusia-unphu.github.io/odo105/

**Idiomas:** español (por defecto), inglés y portugués. Se cambian con el selector de la barra superior o añadiendo `?lang=en` / `?lang=pt` a la URL.

## Qué hace

- **Casos guiados de las nueve unidades del Programa.** Hay 13 casos con 39 apartados. Cada caso presenta sus tres apartados de uno en uno, como pide el diseño de Kestin et al. (2025). Hay dos tipos de apartado: elegir una opción y ordenar hechos o pasos.
- **Corrección y feedback por código.** Cada opción incorrecta lleva escrita de antemano la explicación de por qué no encaja. En los apartados de ordenar, la app dice cuántos elementos están en su sitio. Cada intento baraja las opciones.
- **Ayudas.**
  - Dos pistas escritas de antemano por apartado, que funcionan sin clave.
  - «Ver solución», que se activa tras dos intentos o dos pistas y muestra la explicación razonada.
  - Ejemplo resuelto con retirada gradual: la primera vez que ves un caso con dominio bajo, el primer apartado llega resuelto.
- **Tutor conversacional.** Funciona con tu propia clave de IA y sigue el diseño de Kestin et al. (2025):
  - Aprendizaje activo y carga cognitiva controlada.
  - Mentalidad de crecimiento.
  - Una solución de referencia escrita por el profesorado, que el tutor recibe y tiene prohibido revelar.
  - Un filtro por código que borra cualquier frase que delate la respuesta del apartado actual o de los siguientes, y avisa de que lo ha hecho. Detecta el texto de la opción correcta, sus palabras distintivas y, en los apartados de ordenar, la secuencia completa.
- **Ruta adaptativa explicable.** Un modelo tipo Elo estima tu dominio por unidad y por REA. Las reglas aplican repaso espaciado (3 días o más sin practicar una unidad), avance al llegar al 80 % y práctica intercalada cuando lo dominas todo. Siempre se ve el motivo de la recomendación.
- **Banco del docente (sección «Profesorado»).** El docente carga un documento oficial (reglamento, metodología de Clínica Integral, normas de la Escuela-Clínica) y la IA propone preguntas.
  - Cada pregunta debe llevar una cita literal del documento.
  - El código comprueba que la cita existe y que la respuesta no trae cifras ausentes del documento. Solo se pueden aceptar las propuestas verificadas, y siempre decide el docente.
  - El banco se exporta en JSON (el alumnado lo carga en «Tu ruta») y en GIFT para Moodle.
- **Progreso.** Dominio por REA (con el texto literal del Programa), historial, Word para el portafolio y CSV.

## De dónde sale el contenido

- **Unidades I a III (historia de la odontología).** Conocimiento histórico general: Hesy-Ra, el Papiro Ebers, Hipócrates, Santa Apolonia, el Protomedicato, Fauchard, Pfaff, Hunter, Duchâteau, Revere, Baltimore (1840), Wells y Morton. **Pendiente de la revisión del docente**, y así lo indica la app en cada caso.
- **Unidades IV a IX.** Basadas en el Programa y la Guía Docente de ODO-105, que la app cita por apartado. Se añaden conceptos generales de la Guía: terminología dental, radiografía periapical y panorámica, principio ALARA y determinantes de la salud bucal (OMS, 2022).
- **Lo institucional concreto no se inventa.** Los artículos del reglamento, las autoridades y los procedimientos de la Escuela-Clínica los aporta el banco del docente, con cita literal comprobada.

## Cómo se usa la IA

El tutor y las propuestas del banco del docente usan tu propia clave de OpenAI, Google Gemini o Anthropic Claude, que se guarda solo en el navegador. Todo lo demás funciona **sin clave y sin conexión**: casos, corrección, pistas, ruta y progreso.

## Privacidad

- **Qué se queda en el navegador.** El progreso y el banco del docente se guardan en IndexedDB y no salen del ordenador.
- **Qué se envía al tutor.** Solo cuando preguntas sale hacia tu proveedor el caso, tus intentos y tu pregunta, con los datos personales enmascarados.
- **Qué se envía desde «Profesorado».** Sale el documento que el docente decide analizar, también enmascarado.
- **Aviso previo.** Antes del primer envío se ve una muestra de lo que sale. En la del tutor, la solución de referencia aparece oculta.

## Fundamentos

- Kestin, G., Miller, K., Klales, A., Milbourne, T. y Ponti, G. (2025). AI tutoring outperforms in-class active learning: an RCT introducing a novel research-based design in an authentic educational setting. *Scientific Reports*, 15, 17458. https://doi.org/10.1038/s41598-025-97652-6
- Dunlosky, J., Rawson, K. A., Marsh, E. J., Nathan, M. J. y Willingham, D. T. (2013). Improving students’ learning with effective learning techniques. *Psychological Science in the Public Interest*, 14(1), 4-58. https://doi.org/10.1177/1529100612453266. Sirve de respaldo a la práctica de recuperación y a la práctica espaciada.

## Calidad comprobada

Las pruebas están en `tests/`:

- **`nucleo_test.js`** (Node) comprueba cuatro cosas:
  - el banco está completo: tres idiomas en todos los textos, tres distractores con su feedback y dos pistas por apartado, sin opciones repetidas;
  - cada caso se reproduce igual con la misma semilla (60 semillas por caso), y la app acepta la respuesta correcta y rechaza las demás;
  - el modelo de dominio y la ruta son deterministas;
  - el filtro de fugas borra 141 frases que delatan la respuesta y conserva las frases neutras en los tres idiomas. Además, la validación del banco del docente rechaza las citas inventadas.
- **`smoke_test.py`** (Playwright, con IA simulada que intenta chivar la respuesta) recorre:
  - el flujo completo del alumnado y del profesorado, incluido un caso con una cita inventada que el código rechaza;
  - las traducciones de los tres idiomas;
  - el uso sin red y solo con teclado;
  - la política de seguridad del contenido (CSP), las descargas y el desplegable de modelos de los tres proveedores;
  - que no haya desbordes en el móvil;
  - que axe-core no encuentre infracciones WCAG 2.2 A/AA en ninguna pantalla ni idioma;
  - que, con la CPU ralentizada ×4, la primera pantalla aparezca en menos de 3 s.

## Límites

- **No evalúa.** Es una herramienta de práctica: el dominio es una estimación del modelo, no una calificación.
- **No está validada en ODO-105.** No se ha medido su efecto con estudiantes de esta asignatura. Los resultados de Kestin et al. proceden de un curso de física de Harvard.
- **El contenido de las Unidades I a III espera la revisión del docente.**
- **La IA puede equivocarse al explicar o al proponer preguntas.** Una cita verificada prueba que el texto existe en el documento, no que la pregunta esté bien planteada: el docente revisa cada propuesta. El filtro de fugas trabaja sobre el texto de las opciones; una pista verbal muy explícita podría acercarse demasiado a la respuesta.
- **El banco del docente se queda en el contenido original.** Sus preguntas se muestran en español aunque la interfaz esté en inglés o portugués.
- **No contiene** el kit de investigación (pretest/postest, encuesta, exportación anónima) ni conexión con el aula virtual: el banco se comparte como fichero.

## Adoptarla en otra asignatura

El currículo es un fichero de datos, `src/curriculum.js`, con los REA literales, las unidades y las ideas clave. Los casos están en `src/banco.js`. Para adaptarla a otra asignatura hay que cambiar esos ficheros, añadir sus traducciones en `src/i18n.js` y ejecutar `python3 build.py`.

## Autoría

- Napoleón Berges-González (Universidad Nacional Pedro Henríquez Ureña, UNPHU). ORCID [0000-0002-4498-1475](https://orcid.org/0000-0002-4498-1475). Guía Docente y Programa de la asignatura, y contenido docente.
- Fernando Borrás Rocher (Universidad Miguel Hernández de Elche). ORCID [0000-0002-5519-4573](https://orcid.org/0000-0002-5519-4573). Diseño y desarrollo de la aplicación.

Basada en la Guía Docente y en el Programa de ODO-105 (Escuela de Odontología, UNPHU) y en el diseño del tutor de Kestin et al. (2025). Reutiliza el motor de tutor de la app MAT-330 (doi:10.5281/zenodo.25211093).

## Cómo citar

Berges-González, N. y Borrás Rocher, F. (2026). *ODO-105: tutor de IA estructurado de Principios de Odontología* (v1.0.0) [Software]. Zenodo. https://doi.org/10.5281/zenodo.25211972

## Licencia

MIT. Véase [LICENSE](LICENSE).
