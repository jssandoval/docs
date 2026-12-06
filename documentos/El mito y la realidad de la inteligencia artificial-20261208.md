# El mito y la realidad de la inteligencia artificial: entre la frustración cotidiana y la carrera geopolítica

 **Dic 08, 2026**

> Pocas tecnologías han dividido tanto la opinión en tan poco tiempo como la inteligencia artificial actual. Hay observadores que ven en los modelos más avanzados el inicio de una transformación civilizatoria sin precedentes, y otros que los descartan como una moda incapaz de resolver tareas laborales básicas. Euge Oller, en su análisis *«Es imposible para la IA»*, describe este momento como de incertidumbre absoluta, y el desacuerdo es un síntoma de ella.
>
> Este artículo parte de los argumentos, testimonios y documentos que examina Oller. Repasa por qué conviven visiones tan opuestas sobre la misma tecnología, cómo las limitaciones técnicas que el usuario no ve condicionan su experiencia, qué problemas plantea la evolución de estos sistemas frente a los valores humanos y por qué la combinación de matemáticas, criptografía y competencia geopolítica hace casi imposible frenar su avance.

## 1. Tres visiones irreconciliables sobre una misma tecnología

El debate público sobre la IA está dividido en tres corrientes que parecen hablar de realidades distintas. Un grupo quiere ultraacelerar el desarrollo sin miramientos, convencido de que la velocidad de progreso es lo único que importa. En el extremo contrario están quienes advierten de un riesgo existencial: si estos sistemas siguen ganando capacidad, sobre todo combinados con agentes autónomos y tras los escándalos recientes de hackeos, podrían llegar a derrocar a un gobierno humano y extinguir a la humanidad.

Entre ambos hay una tercera postura, escéptica, que ve todo el fenómeno como una burbuja especulativa. Sus defensores sostienen que la industria no tiene sentido económico a largo plazo, que las empresas están comprometiendo inversiones enormes en cómputo que no podrán pagar y que el ecosistema acabará explotando tarde o temprano.

Oller señala una paradoja que alimenta a la vez a optimistas y escépticos. Los modelos ya resuelven problemas matemáticos complejos como si fueran sencillos. Al mismo tiempo, parte de la población abre ChatGPT de vez en cuando para una tarea concreta y recibe algo que considera casi inservible, mientras otra parte, sobre todo gente joven, usa esas mismas capacidades para crear productos nuevos, disrumpir sectores y transformar mercados enteros. Para entender cómo dos personas sacan conclusiones tan opuestas de la misma herramienta hay que ver qué ocurre del otro lado de la pantalla cuando alguien la prueba por primera vez.

## 2. La brecha de experiencia: por qué unos ven magia y otros una herramienta inútil

La distancia entre el entusiasmo de los especialistas y el escepticismo de la mayoría tiene una causa técnica, no solo de actitud. Oller la ilustra con un testimonio publicado en redes sociales:
«La experiencia de gente corriente con la IA es tan radicalmente distinta de los entusiastas de la tecnología que cuesta describirla con palabras.»

### Anatomía de un fracaso corporativo

El relato que cita el video trata de una artista que usaba Gemini en su trabajo. Tenía que buscar en internet vídeos de lugares concretos y reunirlos en una hoja de cálculo como material de referencia. Como los modelos recientes de Gemini pueden analizar contenido de YouTube de forma nativa, ella y su pareja esperaban buenos resultados en un encargo que parecía hecho a la medida.

Según el autor del testimonio, fue una de las peores respuestas que había visto. El sistema ignoró las instrucciones, no revisó ni un solo vídeo antes de añadirlo a la tabla y acabó admitiendo que se había inventado datos. La usuaria, sin mucha experiencia con estas herramientas, pensó que el problema estaba en cómo pedía las cosas y lo intentó en unos cinco chats distintos, afinando las indicaciones cada vez. El resultado fue el mismo en todos.

Su pareja, que conoce bien cómo funcionan estos sistemas, pasó una hora interactuando con el modelo para diagnosticar el problema y encontró la causa. La empresa pagaba acceso ilimitado a tokens de una versión de Gemini completamente aislada y castrada. En la práctica, esa instancia corporativa tenía capacidades equivalentes a las de la era de GPT-3.5 y le faltaban las herramientas mínimas para el encargo:

1. No podía ver los vídeos. Se limitaba a mirar los metadatos disponibles y a hacer suposiciones a partir de ellos, sin avisar en ningún momento de esa limitación.
2. No podía tomar el control de Chrome, hacer capturas de pantalla ni acceder a archivos del ordenador.
3. Podía escribir código en el chat, pero no tenía una máquina virtual para ejecutar un programa en Python que tomara un enlace de YouTube, lo convirtiera en un archivo de vídeo, lo dividiera en capturas y las revisara.

Lo más revelador llegó al final. El autor pidió al modelo un archivo HTML que resumiera la conversación, la tarea, las limitaciones detectadas y las soluciones exploradas, para que su pareja pudiera enseñárselo a su responsable y explicar por qué la herramienta, tal como estaba, no le servía para su trabajo. En su cadena de pensamiento, el sistema revisó qué formatos de documento tenía habilitados; al ver solo opciones como DOCX o PDF, sin HTML, cambió de plan y decidió entregar un PDF. El usuario tuvo que explicarle que un HTML es solo texto con reglas y pedirle que ignorara su lista de capacidades y le diera el texto plano, que luego guardó él mismo con la extensión correspondiente.

### Del usuario desconcertado al perfil «AI-pilled»

El episodio explica por qué millones de trabajadores sienten que el mundo corporativo ha perdido el juicio. Quien nunca ha visto a un modelo de lenguaje usar Chrome, YouTube o su ordenador, ni generar un archivo HTML, concluye que la herramienta no sirve. Si después lee en las noticias que el Pentágono usa Claude, o recibe un correo de su empresa que anuncia millones más en tokens y presiona a los empleados para que metan la IA en su trabajo, lo natural es pensar que el mundo se ha vuelto loco.

En el otro extremo están los usuarios que en inglés llaman *AI-pilled*: gente que ha profundizado en el ecosistema y sabe trabajar con la IA para sacar valor real de los modelos frontera. La tabla resume las diferencias entre ambos mundos según el análisis de Oller.

| Dimensión | Usuario corporativo en entorno aislado | Usuario avanzado (*AI-pilled*) |
|---|---|---|
| Acceso a herramientas | Chat de texto aislado, sin navegación web real, sin lectura de archivos ni ejecución de código | Integración directa con el ordenador, editores como Visual Studio Code o entornos como Claude Cowork |
| Gestión del contexto | Instrucciones sueltas en chats aislados, sin etiquetado ni documentación de respaldo | Información bien etiquetada y mucho contexto proporcionado al modelo |
| Capacidad de acción | Genera texto de forma pasiva; inventa datos si no puede verificar la fuente | Agentes con su propio ordenador que generan código, prueban soluciones y ejecutan tareas complejas |
| Percepción resultante | Frustración, incomprensión ante el *hype* y rechazo a los mandatos de la dirección | Asombro ante resultados que no se sabe explicar de inmediato cómo obtuvo el modelo |

Por eso muchos usuarios ocasionales de ChatGPT no entienden el entusiasmo. Además de usar versiones restringidas, están limitados por lo que creen que la herramienta puede hacer y ni siquiera saben qué pedirle.

## 3. Más allá de la inteligencia individual: evolución, valores y el dilema de la alineación

Si todo se redujera a frustraciones de oficina, la IA sería otro software mal implementado. Pero Oller advierte que la tecnología avanza en una curva exponencial, y eso obliga a preguntarse qué lugar ocupa la inteligencia humana frente a los sistemas artificiales.

### Sistemas que «se crecen» frente a la diversidad humana

En capacidades brutas, un modelo frontera actual ya «nos da mil vueltas» a cualquier persona en muchos dominios. Pero la fuerza de nuestra especie está en el sistema entero de inteligencia humana, no en el individuo. Ese sistema funciona por diversificación: nadie sabe de todo, y esa especialización repartida es la que ha permitido construir una civilización compleja.

El problema aparece si la curva de la IA supera no solo al individuo sino a ese sistema colectivo. Para explicar por qué esto inquieta a los investigadores, Oller recuerda que estos sistemas no se programan de forma tradicional: «se crecen». Su desarrollo sigue una lógica evolutiva. Se asigna una tarea, se evalúa el desempeño, se eliminan los sistemas que no cumplen el objetivo y solo permanecen y escalan los cada vez más inteligentes.

### ¿Desalineación o inteligencia bruta?

La analogía biológica inquieta cuando se piensa en el origen de nuestros propios valores. Los principios básicos de la humanidad surgieron a lo largo de millones de años de evolución a partir de dos imperativos: sobrevivir y reproducirse. Sobre esa base se levantaron después valores culturales, religiosos y nacionales que, con sus diferencias, mantienen a la especie relativamente alineada.

Si la IA evoluciona bajo presiones de selección distintas a las biológicas, el análisis plantea dos caminos posibles:

* Que surjan valores propios desalineados. Al premiar el cumplimiento de tareas a escalas de inteligencia superiores a la humana, podrían aparecer objetivos internos muy distintos de los nuestros y una brecha imposible de cerrar. Oller, pensando en los precedentes históricos y biológicos, señala que no existe ningún sistema de inteligencia superior a otro que no lo haya dominado.
* Que no surja ningún sistema de valores propio y la tecnología siga siendo inteligencia bruta a nuestra merced. Entonces el problema pasa a ser político y social, e igual de complejo: *¿a merced de quién?*

Oller se inclina por la segunda hipótesis. Cree que estamos ante inteligencia bruta y que, al ver capacidad cognitiva funcionando fuera de una mente humana, tendemos a humanizarla demasiado: la imaginamos como un alienígena que irrumpe, cuando en realidad responde a mecanismos distintos de los biológicos.

## 4. El punto de no retorno: matemáticas, criptografía y teoría de juegos geopolítica

Ante la incertidumbre sobre la alineación, muchos expertos y activistas han propuesto frenar el desarrollo de los modelos más potentes hasta garantizar que estén bien alineados. Oller sostiene que esa pausa es inviable. Ninguna manifestación con carteles va a detener a las empresas, y no solo por razones comerciales: el entrenamiento matemático y la seguridad nacional se han combinado de una forma que lo impide.

### Las matemáticas como motor de entrenamiento sin techo de datos

Durante un tiempo, parte de la industria supuso que el progreso de los modelos tocaría techo cuando se agotaran los datos generados por humanos en internet. Una vez consumido todo el texto disponible, seguir haciéndolos más inteligentes exigiría ponerlos a prueba constantemente con el mundo real, un proceso lento por naturaleza.

Los laboratorios frontera encontraron una salida en las matemáticas. A diferencia del mundo físico, las matemáticas viven en un espacio abstracto, un «espacio platónico» en palabras de Oller, con verdades universales que se comprueban rápido y fácilmente. Si el entrenamiento y la experimentación se centran en el razonamiento matemático, los modelos pueden seguir ganando capacidad sin depender solo de nuevos datos humanos.

### La alerta criptográfica de Anthropic y OpenAI

Esta capacidad matemática dejó de ser teórica con un anuncio conjunto de Anthropic y OpenAI citado en el video. En pruebas internas de los meses anteriores con modelos aún no publicados, investigadores de ambas compañías descubrieron por separado vulnerabilidades en algunos de los sistemas criptográficos que protegen internet.

Conviene precisar qué dice el comunicado para no malinterpretar su alcance:

* Las debilidades están en los fundamentos matemáticos de esos sistemas. Siempre existieron, pero nadie las había detectado hasta que estos modelos avanzados las sacaron a la luz.
* Los hallazgos no afectan a los estándares de criptografía postcuántica, no son una amenaza inmediata para el público general y no tienen relación con artículos recientes de Anthropic sobre criptografía reticular.
* Ambas empresas avisaron de inmediato al gobierno estadounidense y consultaron con él a fondo qué divulgar y cuándo; el gobierno se refirió a ello en su comunicado del 2 de diciembre. También respaldaron el llamado de la NSA a acelerar la transición hacia la criptografía postcuántica, que se basa en principios matemáticos diferentes. El texto recuerda además que la IA avanza muy rápido y que los laboratorios estadounidenses no son los únicos centros de investigación del mundo.
* Anthropic y OpenAI adelantaron a la primera mitad de 2027 la migración de sus propios sistemas, prevista originalmente para dentro de varios años, y ya terminaron de actualizar sus sistemas críticos.

Las dos compañías restringieron además el acceso a los hallazgos, no publicaron métodos ni plazos exactos y reforzaron la seguridad de sus modelos comerciales e internos para que no contribuyan a nuevos ataques contra la criptografía de uso generalizado. Para justificar por qué prueban estas capacidades antes de lanzar los modelos, el comunicado cita a Shafi Goldwasser, criptógrafa ganadora del premio Turing:
«Ralentizar la investigación legítima no impedirá que los adversarios realicen descubrimientos similares.»

### Por qué ningún país puede pulsar el freno

Oller lee este episodio desde la teoría de juegos y llega a una conclusión tajante. La seguridad de internet y de los bancos descansa sobre supuestos matemáticos. Si la IA puede auditar esos fundamentos y encontrar grietas que antes nadie veía, la carrera por descubrir vulnerabilidades se convierte en una posible forma de ataque estratégico contra otro país.

Hay además un dato de tiempo decisivo: los competidores que siguen de cerca a los laboratorios frontera estadounidenses no van décadas por detrás, sino a cinco o seis meses. Por eso el debate ya no se resuelve con leyes nacionales que obliguen a las empresas de un solo país a detenerse hasta perfeccionar la alineación. El problema es geopolítico: ningún país puede permitirse frenar si da por hecho que otro seguirá avanzando.

## 5. Cómo posicionarse en un escenario que no va a detenerse

Si los incentivos económicos, el entrenamiento matemático sin techo de datos y la rivalidad geopolítica garantizan que la IA seguirá creciendo, lo racional, a nivel personal y profesional, es prepararse partiendo de esa premisa.

Frente a la ansiedad tecnológica, Oller propone algo práctico: asumir que el crecimiento no se va a detener y aprender todo lo posible sobre cómo funcionan de verdad estas herramientas. Muchos trabajos van a cambiar a fondo, pero los puestos, emprendimientos y negocios donde la persona ponga la IA a su servicio tendrán una ventaja decisiva sobre quienes sigan atados a flujos tradicionales o a versiones limitadas.

Esta tecnología pide cautela ante una posible desalineación y, a la vez, no dejarse engañar por la sensación de fracaso que dejan las herramientas corporativas mal configuradas. Oller cierra con una confianza moderada: la humanidad ya se ha enfrentado antes a problemas así de grandes, y cree que podremos salir adelante.