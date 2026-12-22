<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Conócete | Lenguaje corporal</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/react@18/umd/react.development.js"></script>
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
</head>
<body style="margin:0;background:#050B18;">
<div id="root"></div>
<script type="text/babel">
const { useState } = React;
const {
  Eye, Anchor, Hand, Footprints, RefreshCcw, Briefcase, Heart, Crown, Search, Smile, Fingerprint, Magnet,
  ChevronRight, ChevronLeft, RotateCcw, Sparkles, Check, X: XIcon, Compass, BookHeart, Lightbulb
} = Object.fromEntries([
  ['Eye', '◉'], ['Anchor', '⚓'], ['Hand', '✋'], ['Footprints', '♧'], ['RefreshCcw', '↻'],
  ['Briefcase', '▣'], ['Heart', '♥'], ['Crown', '♛'], ['Search', '⌕'], ['Smile', '☺'],
  ['Fingerprint', '◌'], ['Magnet', '∪'], ['ChevronRight', '›'], ['ChevronLeft', '‹'],
  ['RotateCcw', '↶'], ['Sparkles', '✦'], ['Check', '✓'], ['X', '×'], ['Compass', '⊙'],
  ['BookHeart', '♡'], ['Lightbulb', '♧']
].map(([name, symbol]) => [name, ({ size = 16, className = '', style = {} }) => (
  <span aria-hidden="true" className={className} style={{ fontSize: size, lineHeight: 1, ...style }}>{symbol}</span>
)]));

/* ============================================================
   DATA
   ============================================================ */

const TRAIT_INFO = {
  apertura: {
    label: 'Apertura', color: '#D4AF37', mirrorTitle: 'El cuerpo que se abre',
    text: (tema) => `En ${tema}, tu cuerpo elige la apertura antes que la protección. Buscas contacto visual, ocupas tu espacio sin pedir permiso de más, y esa disposición suele leerse como seguridad genuina, no impostada.`
  },
  alerta: {
    label: 'Alerta', color: '#C9744A', mirrorTitle: 'El cuerpo en vigilia',
    text: (tema) => `En ${tema}, tu cuerpo entra en modo vigilancia. No es debilidad: es un sistema nervioso que ha aprendido a anticipar. El reto no es apagar esa alerta, sino aprender a nombrarla antes de que hable por ti.`
  },
  contencion: {
    label: 'Contención', color: '#6E9BC7', mirrorTitle: 'El cuerpo que aún se protege',
    text: (tema) => `En ${tema}, tu cuerpo sostiene una calma cuidada, incluso cuando algo distinto se mueve por dentro. No es falsedad: es una armadura que alguna vez te protegió. Vale la pena preguntarte, a solas, si todavía la necesitas.`
  },
  presencia: {
    label: 'Presencia', color: '#A78BC4', mirrorTitle: 'El cuerpo que ya llegó',
    text: (tema) => `En ${tema}, te mantienes centrado. No necesitas acelerar ni encogerte: tu cuerpo ya sabe ocupar su propio ritmo, y eso, como hemos visto en este viaje, se nota antes de decir una palabra.`
  },
  conexion: {
    label: 'Conexión', color: '#C97B93', mirrorTitle: 'El cuerpo que busca al otro',
    text: (tema) => `En ${tema}, tu cuerpo busca sintonía con quien tiene delante. Te inclinas, escuchas con los pies tanto como con los oídos, y esa disponibilidad es, en sí misma, una forma silenciosa de cuidado.`
  }
};

const MODULES = [
  {
    id: 'm1', Icon: Eye,
    title: 'El teatro de las emociones',
    subtitle: 'Emociones y microexpresiones',
    theme: 'la forma en que tu rostro reacciona ante lo inesperado',
    questions: [
      { prompt: 'Alguien te da una noticia que no esperabas. ¿Qué hace tu rostro en el primer segundo?',
        options: [
          { text: 'Se abre: cejas arriba, ojos bien abiertos, sin filtro.', trait: 'apertura' },
          { text: 'Se congela un instante, como evaluando el terreno.', trait: 'alerta' },
          { text: 'Sonríe por reflejo, aunque por dentro sienta otra cosa.', trait: 'contencion' },
          { text: 'Se mantiene neutro; tomo un segundo antes de reaccionar.', trait: 'presencia' },
        ] },
      { prompt: 'Cuando algo te hace gracia de verdad, ¿qué pasa con tus ojos?',
        options: [
          { text: 'Se arrugan, casi no puedo evitarlo.', trait: 'apertura' },
          { text: 'Sigo riendo, pero contengo el volumen por si acaso.', trait: 'contencion' },
          { text: 'Miro alrededor, para ver si los demás también se ríen.', trait: 'conexion' },
          { text: 'Se me corta la risa rápido, vuelvo al control enseguida.', trait: 'alerta' },
        ] },
      { prompt: 'Disimulas una emoción incómoda en público (fastidio, tristeza, aburrimiento). ¿Qué es lo más probable?',
        options: [
          { text: 'Se me nota igual; mi cara no sabe mentir mucho tiempo.', trait: 'apertura' },
          { text: 'Sostengo la máscara bastante bien, casi nadie lo nota.', trait: 'contencion' },
          { text: 'Me tenso, y esa tensión se filtra en otra parte del cuerpo.', trait: 'alerta' },
          { text: 'Busco la mirada de alguien de confianza, casi pidiendo apoyo.', trait: 'conexion' },
        ] },
    ]
  },
  {
    id: 'm2', Icon: Anchor,
    title: 'La postura, la base de todo',
    subtitle: 'Postura y presencia física',
    theme: 'cómo tu cuerpo se planta frente al mundo',
    questions: [
      { prompt: 'Antes de entrar a una reunión o situación importante, ¿cómo llegas?',
        options: [
          { text: 'Con el pecho abierto, hombros atrás, ocupando mi espacio.', trait: 'apertura' },
          { text: 'Encorvado sobre el móvil hasta el último segundo.', trait: 'alerta' },
          { text: 'Repasando mentalmente cómo debo comportarme, ya en modo actuación.', trait: 'contencion' },
          { text: 'Con calma, sin prisa, llegando a mi propio ritmo.', trait: 'presencia' },
        ] },
      { prompt: 'Cuando alguien con más autoridad que tú entra en la sala, ¿qué hace tu columna?',
        options: [
          { text: 'Se mantiene igual; no cambio mi postura por jerarquía.', trait: 'presencia' },
          { text: 'Se endereza de golpe, casi como un acto reflejo.', trait: 'alerta' },
          { text: 'Se encoge un poco, ocupo menos espacio.', trait: 'contencion' },
          { text: 'Me inclino levemente hacia esa persona, buscando conectar.', trait: 'conexion' },
        ] },
      { prompt: 'Si tuvieras que describir tu espalda en un día normal de trabajo, ¿cuál se parece más?',
        options: [
          { text: 'Recta, relajada, sin esfuerzo consciente.', trait: 'presencia' },
          { text: 'Encorvada hacia la pantalla, sin darme cuenta.', trait: 'alerta' },
          { text: 'Erguida casi con rigidez, como una armadura.', trait: 'contencion' },
          { text: 'Cambia según con quién hablo; se adapta al otro.', trait: 'conexion' },
        ] },
    ]
  },
  {
    id: 'm3', Icon: Hand,
    title: 'Manos, brazos, pies y piernas',
    subtitle: 'Gestos de manos y pies',
    theme: 'lo que tus extremidades dicen cuando tú no estás mirando',
    questions: [
      { prompt: 'En una conversación que te incomoda un poco, ¿dónde terminan tus brazos?',
        options: [
          { text: 'Sueltos, gesticulando, sin darme cuenta de que hablo con las manos.', trait: 'apertura' },
          { text: 'Cruzados sobre el pecho, como una barrera.', trait: 'alerta' },
          { text: 'Cruzados, pero porque me siento cómodo así, es costumbre.', trait: 'contencion' },
          { text: 'Buscando el brazo o el hombro del otro, algún punto de contacto.', trait: 'conexion' },
        ] },
      { prompt: 'Cuando alguien te tiende la mano para saludarte, ¿cómo respondes casi sin pensarlo?',
        options: [
          { text: 'Con la palma vertical, un apretón firme e igualitario.', trait: 'presencia' },
          { text: 'Envuelvo su mano con las dos mías; quiero transmitir calidez.', trait: 'conexion' },
          { text: 'Aprieto fuerte, casi de más, para marcar seguridad.', trait: 'alerta' },
          { text: 'Dejo que el otro marque el tono, sigo su ritmo.', trait: 'contencion' },
        ] },
      { prompt: 'En una sala de espera, ¿hacia dónde apuntan tus pies la mayor parte del tiempo?',
        options: [
          { text: 'Hacia la puerta, aunque no tenga prisa por irme.', trait: 'alerta' },
          { text: 'Hacia la persona con la que hablo, si hay alguien.', trait: 'conexion' },
          { text: 'Quietos, apoyados con calma, sin urgencia.', trait: 'presencia' },
          { text: 'Los cruzo por el tobillo y me olvido de ellos.', trait: 'contencion' },
        ] },
    ]
  },
  {
    id: 'm4', Icon: Footprints,
    title: 'El espacio y tu forma de caminar',
    subtitle: 'Proxémica y forma de caminar',
    theme: 'el ritmo con el que ocupas el mundo',
    questions: [
      { prompt: '¿Cómo describirías tu forma de caminar en un día cualquiera?',
        options: [
          { text: 'Rápida; casi siempre voy un paso por delante de mí mismo.', trait: 'alerta' },
          { text: 'Firme y pausada, sin prisa por llegar.', trait: 'presencia' },
          { text: 'Cambia mucho según mi estado de ánimo del día.', trait: 'contencion' },
          { text: 'Atenta a quién va conmigo; ajusto el paso al otro.', trait: 'conexion' },
        ] },
      { prompt: 'Entras a un lugar donde no conoces a nadie. ¿Qué hace tu cuerpo primero?',
        options: [
          { text: 'Ocupa el espacio con naturalidad, camino como si perteneciera ahí.', trait: 'apertura' },
          { text: 'Busca la salida o un punto de referencia, por si acaso.', trait: 'alerta' },
          { text: 'Se hace un poco más pequeño, más discreto.', trait: 'contencion' },
          { text: 'Busca una cara conocida o amistosa a la que acercarse.', trait: 'conexion' },
        ] },
      { prompt: '¿Qué distancia te resulta cómoda al hablar con alguien que acabas de conocer?',
        options: [
          { text: 'Bastante cerca; soy de contacto y cercanía.', trait: 'conexion' },
          { text: 'Prefiero mi espacio, me tenso si alguien se acerca demasiado.', trait: 'alerta' },
          { text: 'La distancia "de manual", ni muy cerca ni muy lejos.', trait: 'presencia' },
          { text: 'Depende del contexto; la ajusto sin pensarlo.', trait: 'apertura' },
        ] },
    ]
  },
  {
    id: 'm5', Icon: RefreshCcw,
    title: 'El espejo roto',
    subtitle: 'Estrés y autenticidad',
    theme: 'lo que tu cuerpo hace cuando protege algo que no quieres mostrar',
    questions: [
      { prompt: 'Algo te duele pero estás en público. ¿Qué es lo más probable?',
        options: [
          { text: 'Sonrío igual; la sonrisa social se activa sola.', trait: 'contencion' },
          { text: 'Se me tensan la mandíbula y los hombros sin que lo decida.', trait: 'alerta' },
          { text: 'Me muevo más de la cuenta, hablo más, me distraigo.', trait: 'apertura' },
          { text: 'Busco a alguien de confianza y se lo digo directamente.', trait: 'conexion' },
        ] },
      { prompt: '¿Con qué frecuencia sientes que tu cara dice "estoy bien" cuando no lo estás?',
        options: [
          { text: 'Casi nunca; mi cara me delata rápido.', trait: 'apertura' },
          { text: 'Bastante seguido; se me da bien sostenerlo.', trait: 'contencion' },
          { text: 'Depende de quién esté mirando.', trait: 'conexion' },
          { text: 'Prefiero no sonreír si no lo siento, aunque incomode.', trait: 'presencia' },
        ] },
      { prompt: 'Cuando necesitas calmarte, ¿qué hace tu cuerpo sin que lo pienses?',
        options: [
          { text: 'Se mueve: tamborileo, piernas, algo necesita salir.', trait: 'alerta' },
          { text: 'Se queda muy quieto, casi rígido, como aguantando.', trait: 'contencion' },
          { text: 'Busca el abrazo o la voz de alguien cercano.', trait: 'conexion' },
          { text: 'Respira hondo y baja el ritmo por sí solo; ya lo tengo entrenado.', trait: 'presencia' },
        ] },
    ]
  },
  {
    id: 'm6', Icon: Briefcase,
    title: 'Entrevistas y negociaciones',
    subtitle: 'Negocios, entrevistas y primeras impresiones',
    theme: 'cómo te comportas cuando el resultado importa',
    questions: [
      { prompt: 'Te hacen una pregunta difícil en una entrevista. ¿Qué hace tu cuerpo antes de responder?',
        options: [
          { text: 'Se adelanta; respondo casi de inmediato, sin pausa.', trait: 'alerta' },
          { text: 'Se toma un segundo; respiro y ordeno la idea.', trait: 'presencia' },
          { text: 'Se cierra un poco; cruzo brazos o piernas.', trait: 'contencion' },
          { text: 'Busca conectar con quien pregunta antes de hablar.', trait: 'conexion' },
        ] },
      { prompt: 'En una negociación notas que el otro no está del todo convencido. ¿Qué haces?',
        options: [
          { text: 'Insisto con más argumentos, subo el ritmo.', trait: 'alerta' },
          { text: 'Hago una pausa y pregunto qué necesita para sentirse seguro.', trait: 'conexion' },
          { text: 'Mantengo mi postura; dejo que el silencio trabaje.', trait: 'presencia' },
          { text: 'Sonrío y sigo adelante, aunque note la duda.', trait: 'contencion' },
        ] },
      { prompt: 'Al despedirte después de una reunión importante, ¿cómo sueles irte?',
        options: [
          { text: 'Con el mismo aplomo con el que entré, sin mirar atrás.', trait: 'presencia' },
          { text: 'Aliviado; se me nota en el cuerpo que ya terminó.', trait: 'alerta' },
          { text: 'Repasando mentalmente todo lo que dije, en modo revisión.', trait: 'contencion' },
          { text: 'Con una última mirada o gesto amable hacia el otro.', trait: 'conexion' },
        ] },
      { prompt: 'Llegas a una reunión con un cliente potencial. En los primeros quince segundos, ¿qué hace tu cuerpo?',
        options: [
          { text: 'Se planta con calma: espalda recta, manos visibles, sin prisa por sentarme.', trait: 'presencia' },
          { text: 'Entra ya revisando el móvil o el reloj, repasando datos de última hora.', trait: 'alerta' },
          { text: 'Sonríe de inmediato y busca romper el hielo con humor.', trait: 'conexion' },
          { text: 'Se mantiene formal y algo distante hasta "ganarme" su confianza.', trait: 'contencion' },
        ] },
      { prompt: 'Antes de proponer un negocio importante, ¿qué te preocupa más de tu presencia?',
        options: [
          { text: 'Que mi entusiasmo se note demasiado y parezca desesperación.', trait: 'contencion' },
          { text: 'Que mi lenguaje corporal transmita la misma seguridad que mis palabras.', trait: 'presencia' },
          { text: 'Que el otro no conecte conmigo como persona, más allá del trato.', trait: 'conexion' },
          { text: 'Que se note si estoy nervioso; me cuesta disimularlo.', trait: 'alerta' },
        ] },
    ]
  },
  {
    id: 'm7', Icon: Heart,
    title: 'El lenguaje del corazón',
    subtitle: 'Pareja, amistad y familia',
    theme: 'cómo se mueve tu cuerpo cerca de quienes quieres',
    questions: [
      { prompt: 'Cuando alguien te gusta, ¿qué es lo primero que cambia en tu cuerpo?',
        options: [
          { text: 'Los pies; se orientan hacia esa persona sin que lo decida.', trait: 'conexion' },
          { text: 'El pulso; me pongo alerta, como si algo estuviera en juego.', trait: 'alerta' },
          { text: 'Me arreglo, me acomodo el pelo o la ropa sin darme cuenta.', trait: 'apertura' },
          { text: 'Me pongo más serio de lo normal; controlo más mis gestos.', trait: 'contencion' },
        ] },
      { prompt: 'Tienes que decir algo difícil a alguien que quieres. ¿Cómo te sientas?',
        options: [
          { text: 'Enfrente, directo, aunque incomode.', trait: 'apertura' },
          { text: 'Al lado, buscando que sea menos confrontación y más conversación.', trait: 'conexion' },
          { text: 'Con los brazos ya cruzados antes de empezar a hablar.', trait: 'alerta' },
          { text: 'Con la postura muy controlada, casi ensayada.', trait: 'contencion' },
        ] },
      { prompt: '¿Qué tipo de abrazo das con más frecuencia?',
        options: [
          { text: 'Completo, cuerpo contra cuerpo, sin prisa por soltar.', trait: 'conexion' },
          { text: 'Con palmaditas en la espalda, como cerrando rápido.', trait: 'contencion' },
          { text: 'Breve y algo rígido; no soy muy de contacto.', trait: 'alerta' },
          { text: 'Depende del día; a veces me permito más que otras.', trait: 'presencia' },
        ] },
    ]
  },
  {
    id: 'm8', Icon: Crown,
    title: 'Imagen, voz y poder',
    subtitle: 'Imagen, voz y presencia digital',
    theme: 'lo que proyectas antes, durante y después de hablar',
    questions: [
      { prompt: 'Bajo presión, ¿qué le pasa a tu voz?',
        options: [
          { text: 'Se acelera y sube de tono sin que pueda evitarlo.', trait: 'alerta' },
          { text: 'Se vuelve más pausada, casi más grave, para compensar.', trait: 'presencia' },
          { text: 'La controlo mucho; cuido cada palabra.', trait: 'contencion' },
          { text: 'Busco un tono cálido, casi conciliador.', trait: 'conexion' },
        ] },
      { prompt: 'En una videollamada importante, ¿qué es lo que más te cuesta?',
        options: [
          { text: 'Mantener la mirada en la cámara y no en mi propia imagen.', trait: 'alerta' },
          { text: 'Nada especial; me siento igual que en persona.', trait: 'presencia' },
          { text: 'Mostrarme natural; siento que actúo un poco.', trait: 'contencion' },
          { text: 'No poder leer bien el lenguaje corporal del otro.', trait: 'conexion' },
        ] },
      { prompt: 'Alguien usa contigo un gesto de poder (invade tu espacio, sostiene la mirada de más, te interrumpe). ¿Qué haces?',
        options: [
          { text: 'Mantengo mi espacio y mi mirada, sin agrandarme ni encogerme.', trait: 'presencia' },
          { text: 'Se me tensa el cuerpo; entro en alerta.', trait: 'alerta' },
          { text: 'Me encojo un poco, cedo terreno casi sin darme cuenta.', trait: 'contencion' },
          { text: 'Intento leer qué hay detrás de ese gesto, más que reaccionar.', trait: 'conexion' },
        ] },
      { prompt: 'Antes de una primera impresión importante (una reunión, una cita, una entrevista), ¿qué cuidas más de tu imagen?',
        options: [
          { text: 'La ropa y el aseo; quiero que se note que me importa esto.', trait: 'apertura' },
          { text: 'Nada en particular; confío en que mi actitud hable por sí sola.', trait: 'presencia' },
          { text: 'Reviso varias veces los detalles, hasta sentirme "protegido" con la imagen.', trait: 'contencion' },
          { text: 'Pienso en qué le va a gustar o incomodar a la otra persona.', trait: 'conexion' },
        ] },
    ]
  },
  {
    id: 'm9', type: 'quiz', Icon: Smile,
    title: 'El diccionario de las emociones',
    subtitle: 'Microexpresiones',
    theme: 'tu entrenamiento para reconocer las siete emociones universales del rostro',
    questions: [
      {
        prompt: 'El músculo orbicular de los ojos se contrae, las mejillas se elevan y aparecen las "patas de gallo". ¿Qué microexpresión es esta?',
        options: [
          { text: 'Alegría genuina (sonrisa de Duchenne).', correct: true },
          { text: 'Sorpresa.', correct: false },
          { text: 'Desprecio.', correct: false },
          { text: 'Asco.', correct: false },
        ],
        explanation: 'Es la sonrisa de Duchenne: si los ojos no se arrugan, la boca puede estar mintiendo educadamente. Aquí sí lo hacen, así que la alegría es genuina.'
      },
      {
        prompt: 'Los párpados superiores caen ligeramente, la mirada pierde enfoque y las comisuras de los labios se inclinan hacia abajo. ¿Qué microexpresión es esta?',
        options: [
          { text: 'Tristeza.', correct: true },
          { text: 'Ira.', correct: false },
          { text: 'Miedo.', correct: false },
          { text: 'Alegría.', correct: false },
        ],
        explanation: 'La tristeza apaga el rostro: invade todo el semblante sin pedir permiso y es de las emociones más difíciles de ocultar.'
      },
      {
        prompt: 'Los ojos se abren al máximo, las cejas se levantan y se juntan, y los labios se estiran horizontalmente. ¿Qué microexpresión es esta?',
        options: [
          { text: 'Miedo.', correct: true },
          { text: 'Sorpresa.', correct: false },
          { text: 'Asco.', correct: false },
          { text: 'Desprecio.', correct: false },
        ],
        explanation: 'Es la respuesta de un organismo que se prepara para huir o luchar, escrita en el rostro en milisegundos.'
      },
      {
        prompt: 'Las cejas bajan y se juntan, los párpados se tensan y los labios se aprietan con fuerza, como conteniendo un volcán. ¿Qué microexpresión es esta?',
        options: [
          { text: 'Ira.', correct: true },
          { text: 'Tristeza.', correct: false },
          { text: 'Sorpresa.', correct: false },
          { text: 'Alegría.', correct: false },
        ],
        explanation: 'La ira consume energía: es tan potente que, al verla, se activa nuestro propio sistema de alerta.'
      },
      {
        prompt: 'La nariz se arruga, el labio superior se eleva y las mejillas suben. ¿Qué microexpresión es esta?',
        options: [
          { text: 'Asco.', correct: true },
          { text: 'Miedo.', correct: false },
          { text: 'Ira.', correct: false },
          { text: 'Desprecio.', correct: false },
        ],
        explanation: 'Es una emoción de rechazo, ya sea ante un alimento en mal estado o una situación moralmente inaceptable.'
      },
      {
        prompt: 'Las cejas se arquean, los ojos se abren y la mandíbula cae ligeramente; dura apenas una fracción de segundo. ¿Qué microexpresión es esta?',
        options: [
          { text: 'Sorpresa.', correct: true },
          { text: 'Miedo.', correct: false },
          { text: 'Ira.', correct: false },
          { text: 'Tristeza.', correct: false },
        ],
        explanation: 'Es la más breve de todas. Si ves una expresión de sorpresa que dura más de un segundo, con toda probabilidad es fingida.'
      },
      {
        prompt: 'Una sola comisura de la boca se eleva y se tensa, de forma asimétrica. ¿Qué microexpresión es esta?',
        options: [
          { text: 'Desprecio.', correct: true },
          { text: 'Alegría.', correct: false },
          { text: 'Sorpresa.', correct: false },
          { text: 'Tristeza.', correct: false },
        ],
        explanation: 'Es la emoción más sutil y venenosa: una media sonrisa que no tiene nada de alegre y que comunica superioridad y juicio.'
      },
    ]
  },
  {
    id: 'm10', type: 'quiz', multi: true, Icon: Fingerprint,
    title: 'Un gesto no es una sentencia',
    subtitle: 'Indicios',
    theme: 'la diferencia entre un indicio aislado y una certeza',
    questions: [
      {
        prompt: 'Ves solo esto, sin ningún otro dato: alguien cruza los brazos sobre el pecho durante toda la reunión. Marca todas las causas que podrían explicarlo por sí solas.',
        options: [
          { text: 'Podría tener frío; es una respuesta física, no emocional.', correct: true },
          { text: 'Podría sentirse a la defensiva o insegura en ese momento.', correct: true },
          { text: 'Es una prueba segura de que está mintiendo.', correct: false },
          { text: 'Significa, sin duda, que quiere terminar la reunión ya.', correct: false },
        ],
        explanation: 'Cruzar los brazos es de los gestos más malinterpretados: puede deberse a frío, comodidad, concentración o defensividad. Aislado, no permite descartar ninguna.'
      },
      {
        prompt: 'Ves solo esto: alguien se toca la nariz varias veces mientras habla. Marca todas las causas plausibles.',
        options: [
          { text: 'Puede ser una alergia o un picor real.', correct: true },
          { text: 'Puede reflejar nerviosismo ante una pregunta incómoda.', correct: true },
          { text: 'Es un gesto exclusivo y garantizado de mentira.', correct: false },
          { text: 'Significa desprecio hacia quien tiene delante.', correct: false },
        ],
        explanation: 'Atribuirle automáticamente el significado de "mentira" es un error de principiante. Un picor real y el nerviosismo son igual de plausibles sin más contexto.'
      },
      {
        prompt: 'Ves solo esto: alguien evita el contacto visual mientras te responde. Marca todas las causas plausibles.',
        options: [
          { text: 'Puede ser timidez o inseguridad social.', correct: true },
          { text: 'Puede ser respeto cultural hacia una figura de autoridad.', correct: true },
          { text: 'Es prueba directa de que se siente culpable.', correct: false },
          { text: 'Significa que no le importas en absoluto.', correct: false },
        ],
        explanation: 'En algunas culturas, evitar la mirada es señal de respeto, no de culpa. La timidez es igual de común. Ninguna certeza aislada.'
      },
      {
        prompt: 'Ves solo esto: alguien mira el reloj varias veces durante la conversación. Marca todas las causas plausibles.',
        options: [
          { text: 'Puede tener prisa real o estar esperando a alguien.', correct: true },
          { text: 'Puede sentirse aburrida o desconectada del momento.', correct: true },
          { text: 'Es la prueba de que está mintiendo sobre algo.', correct: false },
          { text: 'Demuestra un interés profundo en el tema.', correct: false },
        ],
        explanation: 'Un solo indicio es un rumor. Mirar el reloj admite varias lecturas —prisa, aburrimiento, ansiedad, costumbre— hasta que se combina con otras señales.'
      },
      {
        prompt: 'Ves solo esto: alguien inclina la cabeza hacia un lado mientras escucha. Marca todas las causas plausibles.',
        options: [
          { text: 'Puede reflejar interés genuino y escucha activa.', correct: true },
          { text: 'Puede ser solo un ajuste para oír mejor.', correct: true },
          { text: 'Es prueba garantizada de atracción romántica.', correct: false },
          { text: 'Indica que está a punto de irse.', correct: false },
        ],
        explanation: 'Inclinar la cabeza puede ser escucha activa, empatía o, simplemente, un ajuste auditivo momentáneo; ninguna lectura es segura por sí sola.'
      },
      {
        prompt: 'Ves solo esto: alguien sonríe, pero sus ojos no se arrugan. Marca todas las causas plausibles.',
        options: [
          { text: 'Puede ser cortesía social, sin más carga emocional.', correct: true },
          { text: 'Puede estar ocultando una emoción que prefiere no mostrar.', correct: true },
          { text: 'Prueba, sin duda, que es una persona falsa.', correct: false },
          { text: 'Prueba que no le agradas en absoluto.', correct: false },
        ],
        explanation: 'No toda sonrisa social es una mentira malintencionada; a menudo es solo el lubricante que permite que la maquinaria social funcione, u oculta una emoción distinta.'
      },
    ]
  },
  {
    id: 'm11', type: 'quiz', Icon: Search,
    title: 'Cuando todo encaja',
    subtitle: 'Microexpresiones e indicios',
    theme: 'tu entrenamiento para leer clústeres de señales, nunca un gesto suelto',
    questions: [
      {
        prompt: 'Notas esta combinación en alguien: cejas que bajan y se juntan (microexpresión de ira), puños cerrados, cuerpo inclinado hacia adelante. ¿Qué es más probable?',
        options: [
          { text: 'Está a punto de estallar en enfado; conviene desescalar.', correct: true },
          { text: 'Está profundamente aburrido de la conversación.', correct: false },
          { text: 'Siente timidez y busca esconderse.', correct: false },
          { text: 'Está sorprendido por algo que acaba de escuchar.', correct: false },
        ],
        explanation: 'Es una de las combinaciones más fiables del lenguaje no verbal: la microexpresión delata la emoción real, los puños indican tensión contenida y la inclinación hacia adelante prepara el cuerpo para una posible confrontación.'
      },
      {
        prompt: 'Ojos muy abiertos, cejas levantadas y juntas (microexpresión de miedo) + manos frías y sudorosas + pies orientados hacia la puerta. ¿Qué indica este racimo de señales?',
        options: [
          { text: 'El sistema nervioso está en alerta; el cuerpo se prepara para huir.', correct: true },
          { text: 'Está relajado y cómodo en la conversación.', correct: false },
          { text: 'Siente curiosidad genuina por el tema.', correct: false },
          { text: 'Está fingiendo interés por cortesía.', correct: false },
        ],
        explanation: 'El miedo activa el sistema nervioso simpático de inmediato: la microexpresión es la primera señal, las manos sudorosas confirman la activación fisiológica, y los pies hacia la salida delatan el deseo inconsciente de huir.'
      },
      {
        prompt: 'Sonrisa sin que se arruguen los ojos + brazos cruzados + distancia física marcada. ¿Cómo se siente probablemente esta persona?',
        options: [
          { text: 'Incómoda; no quiere estar ahí, pero las normas sociales se lo impiden.', correct: true },
          { text: 'Completamente feliz y a gusto.', correct: false },
          { text: 'Concentrada en resolver un problema mental.', correct: false },
          { text: 'Atraída románticamente por quien tiene delante.', correct: false },
        ],
        explanation: 'La sonrisa sin arrugas en los ojos es una máscara social. Combinada con brazos cruzados y distancia física, la probabilidad de que la persona esté incómoda u oculte una emoción negativa es muy alta.'
      },
      {
        prompt: 'Mirar el reloj + tamborilear los dedos + suspiros profundos, todo junto. ¿Qué está comunicando este cuerpo?',
        options: [
          { text: 'Impaciencia o ansiedad que busca liberarse, aunque no lo diga en voz alta.', correct: true },
          { text: 'Total desinterés por el resultado de la reunión.', correct: false },
          { text: 'Una necesidad física de estirar las piernas.', correct: false },
          { text: 'Un hábito sin ninguna carga emocional.', correct: false },
        ],
        explanation: 'Ningún indicio aislado basta, pero esta tríada junta —mirar el reloj, tamborilear, suspirar— eleva considerablemente la probabilidad de impaciencia o ansiedad contenida que busca que la situación termine.'
      },
      {
        prompt: 'Elevación asimétrica de una sola comisura (microexpresión de desprecio) + brazos cruzados + cabeza ligeramente inclinada hacia atrás. ¿Qué sugiere este conjunto?',
        options: [
          { text: 'Una sensación de superioridad y un rechazo silencioso hacia lo que se dice.', correct: true },
          { text: 'Un interés genuino y una escucha activa.', correct: false },
          { text: 'Vergüenza o inseguridad social.', correct: false },
          { text: 'Cansancio físico acumulado.', correct: false },
        ],
        explanation: 'El desprecio combina superioridad y rechazo. Los brazos cruzados refuerzan el cierre emocional y la cabeza inclinada hacia atrás crea distancia jerárquica: la persona se sitúa, sin palabras, por encima de la situación.'
      },
      {
        prompt: 'Microexpresión de tristeza (párpados caídos, comisuras hacia abajo) + mirada perdida + suspiro profundo. ¿Qué está atravesando esta persona?',
        options: [
          { text: 'Un momento de agotamiento emocional o tristeza genuina.', correct: true },
          { text: 'Está profundamente concentrada resolviendo un problema.', correct: false },
          { text: 'Está a punto de reírse de algo.', correct: false },
          { text: 'Siente atracción hacia alguien en la sala.', correct: false },
        ],
        explanation: 'La tristeza apaga el rostro y el cuerpo. Si además los hombros están caídos y la voz es monótona, la persona está atravesando un momento de agotamiento emocional.'
      },
    ]
  },
  {
    id: 'm12', type: 'quiz', Icon: Magnet,
    title: 'Señales de atracción',
    subtitle: 'Coqueteo y atracción',
    theme: 'las señales corporales del interés y el deseo que el libro describe en "El lenguaje del corazón"',
    questions: [
      {
        prompt: 'Sus pupilas se dilatan ligeramente mientras te mira, aunque la luz del lugar no ha cambiado. ¿Qué sugiere esto?',
        options: [
          { text: 'Una respuesta involuntaria asociada al interés genuino; es difícil de fingir.', correct: true },
          { text: 'Simple cansancio ocular.', correct: false },
          { text: 'Un efecto de la iluminación, nada más.', correct: false },
          { text: 'Molestia por la conversación.', correct: false },
        ],
        explanation: 'La dilatación pupilar es involuntaria: no se puede fingir, y por eso es una de las señales de interés más fiables en una primera cita.'
      },
      {
        prompt: 'Sin darse cuenta, se acomoda el pelo, se ajusta la ropa y se toca el cuello varias veces mientras hablan. ¿Qué gesto es este y qué suele indicar?',
        options: [
          { text: '"Acicalamiento": el cuerpo quiere estar presentable ante quien le interesa.', correct: true },
          { text: 'Un tic nervioso sin relación con la conversación.', correct: false },
          { text: 'Señal de que quiere terminar la charla.', correct: false },
          { text: 'Un hábito de higiene sin más.', correct: false },
        ],
        explanation: 'Cuando alguien nos gusta, el cuerpo quiere estar presentable, quiere brillar, y lo hace sin pedirnos permiso.'
      },
      {
        prompt: 'Aunque su torso está ligeramente girado hacia otro lado, sus pies apuntan hacia ti durante toda la charla. ¿Qué indican los pies en este caso?',
        options: [
          { text: 'Interés real; los pies son de los indicadores más honestos y difíciles de controlar.', correct: true },
          { text: 'Que quiere marcharse pronto.', correct: false },
          { text: 'Incomodidad física, nada emocional.', correct: false },
          { text: 'Que está distraída con otra persona.', correct: false },
        ],
        explanation: 'Los pies son extraordinariamente honestos: si apuntan hacia ti, hay interés y conexión, aunque el resto del cuerpo esté girado hacia otro lado.'
      },
      {
        prompt: 'Al sentarse, orienta ligeramente la pelvis hacia ti, un detalle que casi nadie nota conscientemente. ¿Qué comunica este gesto?',
        options: [
          { text: 'Apertura y disponibilidad hacia la persona con la que habla.', correct: true },
          { text: 'Simple comodidad postural sin más carga.', correct: false },
          { text: 'Cansancio acumulado.', correct: false },
          { text: 'Incomodidad con la silla.', correct: false },
        ],
        explanation: 'Es un gesto sutil pero inconfundible de apertura y disponibilidad; el inconsciente de quien lo recibe lo registra sin que nadie lo verbalice.'
      },
      {
        prompt: 'Justo después de un cumplido tuyo, cruza los brazos y aprieta ligeramente los labios. ¿Qué es esto?',
        options: [
          { text: 'Un microrrechazo: su cuerpo dice "no" aunque sus palabras sean amables.', correct: true },
          { text: 'Una señal clara de atracción intensa.', correct: false },
          { text: 'Timidez que confirma interés romántico.', correct: false },
          { text: 'Simplemente tiene frío.', correct: false },
        ],
        explanation: 'El cuerpo también dice "no" de formas muy claras. Aprender a leer y respetar estos microrrechazos es un acto de inteligencia emocional, tanto propia como ajena.'
      },
      {
        prompt: 'Mientras conversan, notas que el ritmo de parpadeo de ambos empieza a coincidir, sin que nadie lo haga a propósito. ¿Qué sugiere esta sincronía?',
        options: [
          { text: 'Sintonía y conexión emocional entre ambos.', correct: true },
          { text: 'Que los dos están cansados al mismo tiempo.', correct: false },
          { text: 'Una coincidencia sin ningún significado.', correct: false },
          { text: 'Que uno está imitando deliberadamente al otro.', correct: false },
        ],
        explanation: 'El parpadeo que se sincroniza es una forma de sincronización biológica que refleja la sintonía emocional entre dos personas, casi como si sus cuerpos bailaran al mismo ritmo.'
      },
    ]
  },
];

const EMPTY_SCORES = { apertura: 0, alerta: 0, contencion: 0, presencia: 0, conexion: 0 };
const LEVEL_SIGNALS = {
  m1: ['Cejas elevadas', 'Ojos muy abiertos', 'Sonrisa que llega a los ojos', 'Mandíbula tensa', 'Mirada perdida', 'Cambio rápido de expresión'],
  m2: ['Hombros relajados', 'Pecho abierto', 'Espalda encorvada', 'Postura rígida', 'Cabeza gacha', 'Cambio de postura ante autoridad'],
  m3: ['Palmas visibles', 'Brazos cruzados', 'Puños cerrados', 'Manos inquietas', 'Pies orientados hacia alguien', 'Contacto físico'],
  m4: ['Caminar con prisa', 'Pasos firmes', 'Cuerpo que ocupa espacio', 'Buscar la salida', 'Distancia muy corta', 'Distancia que aumenta'],
  m5: ['Mandíbula apretada', 'Tamborileo de dedos', 'Respiración superficial', 'Sonrisa social', 'Cuerpo rígido', 'Movimiento para distraerse'],
  m6: ['Mirada serena', 'Manos visibles', 'Pausa antes de responder', 'Pies firmes en el suelo', 'Cuerpo que se echa atrás', 'Gestos de nerviosismo'],
  m7: ['Contacto visual', 'Pies orientados hacia la persona', 'Sonrisa genuina', 'Distancia cómoda', 'Cuerpo que se acerca', 'Cuerpo que se retira'],
  m8: ['Ropa cuidada', 'Voz pausada', 'Mirada a la cámara', 'Manos visibles', 'Postura estable', 'Gestos de autoridad'],
  m9: ['Alegría', 'Tristeza', 'Miedo', 'Ira', 'Asco', 'Sorpresa o desprecio'],
  m10: ['Frío o comodidad', 'Nerviosismo', 'Timidez', 'Picor físico', 'Aburrimiento', 'Respeto cultural'],
  m11: ['Microexpresión facial', 'Postura coherente', 'Manos tensas', 'Respiración acelerada', 'Pies hacia la salida', 'Cambio de voz'],
  m12: ['Pupilas dilatadas', 'Acicalamiento', 'Pies orientados hacia ti', 'Sincronía corporal', 'Brazos cruzados', 'Distancia física'],
};
const LEVEL_DYNAMICS = {
  m1: [
    { perceive: 'Alguien recibe una noticia inesperada. ¿Qué señales notas primero?', options: ['Cejas que suben', 'Ojos que se abren', 'Boca que se entreabre', 'Rostro que se congela', 'Sonrisa automática', 'Mirada que busca apoyo'], act: 'La próxima vez que recibas una noticia inesperada, ¿cómo responderías?', actions: ['Respirar antes de hablar', 'Pedir un momento', 'Nombrar lo que siento', 'Mantener una expresión neutral', 'Preguntar para comprender', 'Expresar mi reacción con honestidad'] },
    { perceive: 'En una conversación divertida, ¿qué cambios del rostro identificas?', options: ['Arrugas junto a los ojos', 'Mejillas elevadas', 'Risa contenida', 'Mirada que se aparta', 'Labios tensos', 'Expresión que cambia rápido'], act: 'Si una emoción aparece mientras conversas, ¿qué harías?', actions: ['Permitir una sonrisa natural', 'No fingir entusiasmo', 'Observar mi reacción', 'Compartir lo que siento', 'Bajar el ritmo', 'Aceptar una emoción mezclada'] },
    { perceive: 'Alguien intenta ocultar una emoción incómoda. ¿Qué observas?', options: ['Sonrisa que no llega a los ojos', 'Mandíbula apretada', 'Parpadeo acelerado', 'Mirada perdida', 'Cambio breve de expresión', 'Rostro que vuelve a la máscara'], act: 'Si tú intentaras ocultar una emoción, ¿cómo te prepararías?', actions: ['Reconocerla internamente', 'Relajar la mandíbula', 'Pedir privacidad', 'No obligarme a sonreír', 'Hablar cuando esté listo', 'Buscar apoyo'] },
  ],
  m2: [
    { perceive: 'Una persona entra a una reunión importante. ¿Qué postura percibes?', options: ['Pecho abierto', 'Hombros elevados', 'Espalda encorvada', 'Pasos firmes', 'Cuerpo rígido', 'Pies bien apoyados'], act: 'Antes de entrar tú a una situación importante, ¿qué harías?', actions: ['Apoyar ambos pies', 'Soltar los hombros', 'Respirar profundo', 'Caminar sin prisa', 'Ocupar mi espacio', 'Evitar una postura forzada'] },
    { perceive: 'Una figura de autoridad entra en la sala. ¿Qué cambios notas?', options: ['Columna que se endereza', 'Cuerpo que se encoge', 'Cabeza que baja', 'Pecho que se expande', 'Brazos que se cierran', 'Postura que permanece estable'], act: 'Si aparece una autoridad frente a ti, ¿cómo actuarías?', actions: ['Mantener mi postura', 'Escuchar sin encogerme', 'Pedir claridad', 'Relajar las manos', 'Sostener una mirada tranquila', 'Tomar una pausa'] },
    { perceive: 'Durante el trabajo, ¿qué señales de postura sostenida identificas?', options: ['Cuello adelantado', 'Espalda redondeada', 'Hombros tensos', 'Postura relajada', 'Rigidez en la espalda', 'Cambios frecuentes de posición'], act: 'Si notas tensión mientras trabajas, ¿qué harías?', actions: ['Cambiar de posición', 'Estirar suavemente', 'Alejarme de la pantalla', 'Apoyar la espalda', 'Hacer una pausa', 'Consultar si el dolor continúa'] },
  ],
  m7: [
    { perceive: 'En una conversación cercana, ¿qué señales observas?', options: ['Pies orientados hacia la persona', 'Mirada que se sostiene', 'Cuerpo que se acerca', 'Brazos que se cierran', 'Distancia que aumenta', 'Sonrisa genuina'], act: 'Si quisieras acercarte a alguien, ¿cómo actuarías?', actions: ['Preguntar si está cómodo', 'Mantener una distancia respetuosa', 'Escuchar sin invadir', 'Observar reciprocidad', 'Aceptar un no', 'Hablar directamente'] },
    { perceive: 'En una primera cita o encuentro, ¿qué combinación notas?', options: ['Pupilas más abiertas', 'Acicalamiento', 'Risa nerviosa', 'Mirada hacia el teléfono', 'Cuerpo girado hacia la salida', 'Sincronía de movimientos'], act: 'Si te interesa alguien, ¿qué harías?', actions: ['Mostrar interés con palabras', 'No asumir que existe atracción', 'Respetar su espacio', 'Preguntar antes de tocar', 'Observar si hay reciprocidad', 'Aceptar la distancia'] },
    { perceive: 'Durante un desacuerdo, ¿qué señales de límite identificas?', options: ['Cuerpo que retrocede', 'Labios apretados', 'Mirada que evita', 'Brazos cruzados', 'Tono que baja', 'Manos que buscan distancia'], act: 'Si la otra persona muestra incomodidad, ¿cómo responderías?', actions: ['Detener la presión', 'Preguntar qué necesita', 'Bajar el tono', 'Dar espacio', 'No interpretar el silencio', 'Retomar después'] },
  ],
  m10: [
    { perceive: 'En una reunión, alguien cruza los brazos. ¿Qué explicaciones plausibles puedes considerar?', options: ['Puede tener frío', 'Puede estar cómodo', 'Puede estar concentrado', 'Puede sentirse inseguro', 'Puede estar en desacuerdo', 'El gesto no basta para saberlo'], act: 'Si vieras ese gesto, ¿cómo actuarías?', actions: ['No acusar ni etiquetar', 'Observar otros indicios', 'Revisar la temperatura y el contexto', 'Preguntar con naturalidad', 'Escuchar la respuesta', 'No sacar una conclusión todavía'] },
    { perceive: 'Una persona se toca la nariz mientras responde. ¿Qué puedes identificar sin afirmar que miente?', options: ['Puede tener alergia', 'Puede sentir picor', 'Puede estar nerviosa', 'Puede estar pensando', 'Puede sentirse incómoda', 'No demuestra una mentira'], act: 'Si ocurre durante una conversación importante, ¿qué harías?', actions: ['No señalar el gesto como prueba', 'Observar si aparece un patrón', 'Comparar con su conducta habitual', 'Hacer una pregunta abierta', 'Escuchar el contenido', 'Evitar una acusación'] },
    { perceive: 'Alguien evita el contacto visual. ¿Qué posibilidades caben?', options: ['Timidez', 'Inseguridad social', 'Respeto cultural', 'Vergüenza', 'Cansancio', 'Deseo de ocultar una emoción'], act: 'Si necesitas saber qué ocurre, ¿cómo actuarías?', actions: ['No asumir culpa', 'Considerar su cultura', 'Dar tiempo para responder', 'Preguntar si está cómodo', 'Escuchar sin presionar', 'Aceptar que puede no querer mirar'] },
    { perceive: 'Una persona mira el reloj durante una conversación. ¿Qué indicios alternativos observas?', options: ['Tiene prisa real', 'Espera a alguien', 'Está aburrida', 'Está ansiosa', 'Tiene una costumbre', 'Quiere terminar la conversación'], act: 'Si notas ese gesto, ¿qué respuesta sería más adecuada?', actions: ['Preguntar si necesita terminar', 'Resumir lo importante', 'No tomarlo como rechazo', 'Observar otros cambios', 'Ofrecer continuar después', 'Respetar su tiempo'] },
    { perceive: 'Alguien inclina la cabeza mientras te escucha. ¿Qué lecturas puedes mantener abiertas?', options: ['Interés genuino', 'Escucha activa', 'Empatía', 'Quiere oír mejor', 'Está procesando la información', 'No confirma atracción'], act: 'Si interpretas la señal, ¿cómo actuarías?', actions: ['Seguir explicando con claridad', 'Comprobar si entendió', 'No asumir interés romántico', 'Mantener una distancia respetuosa', 'Observar si también asiente', 'Preguntar directamente si hace falta'] },
    { perceive: 'Una persona sonríe, pero sus ojos no se arrugan. ¿Qué puede estar ocurriendo?', options: ['Cortesía social', 'Sonrisa profesional', 'Incomodidad', 'Emoción oculta', 'Hábito personal', 'No demuestra falsedad'], act: 'Si recibes esa sonrisa, ¿cómo actuarías?', actions: ['No llamar a la persona falsa', 'Observar el tono y la postura', 'Mantener un trato respetuoso', 'Preguntar cómo se siente si hay confianza', 'No forzar una conversación', 'Esperar más contexto'] },
  ],
};
const LEVEL_ACTION_OPTIONS = {
  m3: [['Mostrar las manos sin exagerar', 'Saludar respetando el estilo del otro', 'Dejar los pies estables', 'Evitar señalar', 'No tocar sin permiso', 'Abrir la postura'], ['Pedir tiempo para pensar', 'Mantener las manos relajadas', 'Mostrar desacuerdo con palabras', 'Evitar gestos agresivos', 'Preguntar antes de aceptar', 'Cuidar la distancia'], ['Apoyar los pies', 'Relajar las manos', 'Soltar el cruce de tobillos', 'Respirar despacio', 'Reconocer la espera', 'Levantarte solo si lo necesitas']],
  m4: [['Orientarme antes de avanzar', 'Caminar a mi ritmo', 'Dejar espacio a otros', 'Buscar un punto seguro', 'No invadir una distancia', 'Preguntar si necesito ayuda'], ['Preguntar si está bien', 'Ajustar el paso', 'No obligar a correr', 'Proponer una pausa', 'Respetar su espacio', 'Continuar con calma'], ['Retroceder un poco', 'Preguntar si está cómodo', 'No bloquear la salida', 'Mantener distancia social', 'Bajar la intensidad', 'Aceptar que necesita espacio']],
  m5: [['Hacer una pausa breve', 'Nombrar la tensión', 'Bajar el ritmo', 'Pedir apoyo', 'No fingir que todo está bien', 'Elegir cuándo continuar'], ['Notar la señal sin juzgarla', 'Respirar lentamente', 'Apoyar las manos', 'Pedir que repitan', 'Ordenar la idea', 'Buscar una pausa segura'], ['Reconocer que algo cambió', 'No responder rápido', 'Explicar lo que necesito', 'Pedir privacidad', 'Escuchar mi cuerpo', 'Buscar ayuda si continúa']],
  m6: [['Probar mi postura', 'Ensayar una pausa', 'Preparar ejemplos', 'Dejar las manos libres', 'Respirar antes de entrar', 'Escuchar antes de responder'], ['Preguntar qué necesita aclarar', 'No presionar', 'Resumir la propuesta', 'Ofrecer una alternativa', 'Escuchar la objeción', 'Confirmar por escrito'], ['Repetir la pregunta', 'Pedir unos segundos', 'Responder con honestidad', 'Mantener voz pausada', 'No inventar', 'Volver al punto principal']],
  m8: [['Probar cámara y micrófono', 'Ajustar la luz', 'Mirar a la lente', 'Dejar espacio en el encuadre', 'Hablar con pausas', 'Ocultar mi vista previa'], ['Hablar sin acelerar', 'Mantener manos abiertas', 'No invadir espacio', 'Hacer pausas', 'Escuchar antes de ordenar', 'Ajustar mi imagen'], ['Escribir con claridad', 'Preguntar antes de asumir', 'Usar voz calmada', 'Explicar el tono', 'No discutir por mensajes', 'Proponer una conversación']],
  m9: [['No etiquetar rápidamente', 'Dar espacio', 'Preguntar cómo se siente', 'Escuchar antes de aconsejar', 'No manipular', 'Responder con empatía'], ['No afirmar que vi la verdad', 'Esperar información', 'Observar el contexto', 'Preguntar con cuidado', 'Recordar que es una pista', 'Respetar la privacidad'], ['Aceptar la complejidad', 'No reducir a una emoción', 'Escuchar la historia', 'Evitar juicio rápido', 'Preguntar qué necesita', 'Acompañar sin invadir']],
  m10: [['No acusar ni etiquetar', 'Observar otros indicios', 'Revisar el contexto físico', 'Preguntar con naturalidad', 'Escuchar la respuesta', 'No concluir todavía'], ['No señalarlo como prueba', 'Observar si hay un patrón', 'Comparar con su conducta habitual', 'Hacer una pregunta abierta', 'Escuchar el contenido', 'Evitar una acusación'], ['No asumir culpa', 'Considerar la cultura', 'Dar tiempo para responder', 'Preguntar si está cómodo', 'Escuchar sin presionar', 'Aceptar que puede no querer mirar']],
  m11: [['Bajar la presión', 'Hacer una pausa', 'Preguntar qué ocurre', 'Dar una salida', 'No confrontar de inmediato', 'Confirmar antes de concluir'], ['Considerarlo una hipótesis', 'Comprobar el contexto', 'Hablar con calma', 'Dar espacio si hay miedo', 'Desescalar si hay ira', 'No tratarlo como certeza'], ['No decir “tu cuerpo te delata”', 'Preguntar de forma abierta', 'Escuchar ambas partes', 'Dar tiempo', 'No presionar', 'Aceptar la respuesta verbal']],
  m12: [['Mostrar interés con palabras', 'Preguntar antes de acercarte', 'Observar reciprocidad', 'Respetar un retroceso', 'No interpretar como permiso', 'Aceptar un no'], ['Detener el avance', 'Dar espacio', 'Preguntar si está cómodo', 'Cambiar de tema', 'No insistir', 'Respetar la decisión'], ['Conversar con naturalidad', 'No convertirlo en promesa', 'Confirmar con palabras', 'Mantener límites', 'Avanzar con reciprocidad', 'Dejar que se desarrolle']],
};

function getLevelDynamic(module, index) {
  const custom = LEVEL_DYNAMICS[module.id]?.[index];
  if (custom) return custom;
  const signals = LEVEL_SIGNALS[module.id] || [];
  const actions = LEVEL_ACTION_OPTIONS[module.id]?.[index] || ['Observar antes de concluir', 'Respirar y hacer una pausa', 'Comparar con el contexto', 'Preguntar con respeto', 'Dar espacio', 'Respetar los límites'];
  return {
    perceive: `En la situación ${index + 1}, ¿qué señales de ${module.subtitle.toLowerCase()} identificas?`,
    options: signals.slice(index * 2).concat(signals.slice(0, index * 2)).slice(0, 6),
    act: `Si vivieras una situación parecida de ${module.subtitle.toLowerCase()}, ¿cómo actuarías?`,
    actions,
  };
}
const LEVEL_ACTIONS = {
  m1: 'Nombra primero la emoción sin juzgarla. Antes de reaccionar, respira y comprueba si tu rostro coincide con lo que realmente sientes.',
  m2: 'Ajusta tu postura sin forzarla: apoya los pies, relaja los hombros y deja espacio para responder con seguridad, especialmente ante una figura de autoridad.',
  m3: 'Observa tus manos y pies antes de interpretar a otra persona. Mantén las palmas visibles, respeta el espacio ajeno y pregunta antes de iniciar contacto físico.',
  m4: 'Baja el ritmo y observa la distancia. No invadas ni retrocedas automáticamente: adapta tu paso y tu espacio al contexto y a la comodidad de la otra persona.',
  m5: 'Si detectas tensión, introduce una pausa. Reduce el ritmo, respira y pregunta qué ocurre en lugar de asumir que la persona está mintiendo o rechazándote.',
  m6: 'Prepárate con una pausa, manos visibles y una postura estable. En una entrevista o negociación, escucha los cambios del otro y formula una pregunta antes de presionar.',
  m7: 'No conviertas una señal en una conclusión sobre el interés de alguien. Observa el conjunto, pregunta con respeto y acepta cualquier límite o señal de distancia.',
  m8: 'Alinea imagen, voz y postura con el contexto. Antes de una cámara, entrevista o presentación, prueba el encuadre, respira y habla con un ritmo que puedas sostener.',
  m9: 'Usa la microexpresión como una pista emocional, no como una prueba. Dale espacio a la persona, escucha sus palabras y evita etiquetarla por una reacción fugaz.',
  m10: 'Busca explicaciones alternativas antes de juzgar. Compara la señal con la línea base de la persona y el contexto; si necesitas saber algo, pregunta directamente.',
  m11: 'Cuando varias señales coincidan, baja la intensidad de la interacción. Da espacio, escucha y confirma lo que ocurre antes de tomar una decisión o confrontar.',
  m12: 'Trata las señales de atracción como posibilidades, nunca como consentimiento. Avanza solo con reciprocidad clara, comunicación directa y respeto por los límites.',
};
const BOOK_PARTS = {
  m1: 'Parte I · Tu cuerpo nunca deja de hablar',
  m2: 'Parte II · Aprende a escucharte',
  m3: 'Parte II · Aprende a escucharte',
  m4: 'Parte II · Aprende a escucharte',
  m5: 'Parte III · Comprende a los demás',
  m6: 'Parte III · Comprende a los demás',
  m7: 'Parte III · Comprende a los demás',
  m8: 'Parte IV · Transforma tu presencia',
  m9: 'Bonus · Herramientas prácticas',
  m10: 'Bonus · Herramientas prácticas',
  m11: 'Bonus · Herramientas prácticas',
  m12: 'Bonus · Herramientas prácticas',
};

function getDynamicAssessment(perceive = [], act = []) {
  const perceptionText = perceive.length
    ? `Percibiste ${perceive.length}: ${perceive.join(', ')}.`
    : 'No registraste señales percibidas.';
  const actionText = act.length
    ? `Elegiste ${act.length} formas de actuar: ${act.join(', ')}.`
    : 'No registraste una forma de actuar.';
  const coherence = perceive.length && act.length
    ? 'La dinámica está completa: primero observaste señales y después elegiste una respuesta para esa situación.'
    : 'La dinámica está incompleta: necesitas relacionar lo que percibes con una forma concreta de actuar.';
  return { perceptionText, actionText, coherence };
}

function getLevelSummary(module, tally, dynamic = { perceive: [], act: [] }) {
  const dominant = module.type === 'quiz' ? null : getDominant(tally);
  const trait = dominant ? TRAIT_INFO[dominant] : null;
  const assessment = getDynamicAssessment(dynamic.perceive, dynamic.act);
  if (module.type === 'quiz') {
    return `Este nivel entrena tu capacidad para distinguir un gesto aislado de un conjunto de señales. ${assessment.perceptionText} ${assessment.actionText} ${assessment.coherence}`;
  }
  if (!trait) return `Tu selección se centró en observar señales concretas del nivel. ${assessment.perceptionText} ${assessment.actionText} ${assessment.coherence}`;
  return `${trait.label} es la tendencia que más apareció en tus respuestas. ${trait.text(module.theme)} ${assessment.perceptionText} ${assessment.actionText} ${assessment.coherence}`;
}

function getSignalReading(signal) {
  const readings = {
    'Cejas elevadas': 'Puede indicar sorpresa, atención o incredulidad; observa cuánto dura y qué hacen los ojos y la boca.',
    'Ojos muy abiertos': 'Puede aparecer ante sorpresa, miedo o alerta; el contexto decide cuál lectura tiene más sentido.',
    'Sonrisa que llega a los ojos': 'Suele acompañar una alegría genuina o una conexión positiva, aunque siempre debe observarse el conjunto.',
    'Mandíbula tensa': 'Puede revelar esfuerzo, estrés, contención o enojo; no demuestra por sí sola una emoción concreta.',
    'Mirada perdida': 'Puede relacionarse con tristeza, cansancio, reflexión o desconexión del momento.',
    'Cambio rápido de expresión': 'Puede mostrar el paso de una reacción espontánea a una expresión socialmente controlada.',
  };
  return readings[signal] || 'Es un indicio para observar junto con la postura, la voz, el contexto y las demás señales marcadas.';
}

function getDynamicReading(type, option) {
  if (type === 'perceive') {
    const readings = {
      'Cejas que suben': 'Puede señalar sorpresa, atención o incredulidad. Mira cuánto dura y qué ocurre después.',
      'Ojos que se abren': 'Puede aparecer ante sorpresa, miedo o alerta. Necesita el contexto de la situación.',
      'Boca que se entreabre': 'Suele acompañar una reacción inesperada, pero también puede ser una pausa antes de responder.',
      'Rostro que se congela': 'Puede mostrar bloqueo momentáneo, cautela o esfuerzo por controlar la reacción.',
      'Sonrisa automática': 'Puede ser cortesía, nerviosismo o una forma de ocultar otra emoción. No confirma alegría.',
      'Mirada que busca apoyo': 'Puede indicar necesidad de seguridad, conexión o confirmación de alguien cercano.',
      'Arrugas junto a los ojos': 'Suelen acompañar una sonrisa genuina, aunque deben observarse junto con el resto del rostro.',
      'Mejillas elevadas': 'Pueden acompañar alegría o entusiasmo; también pueden aparecer al forzar una sonrisa.',
      'Risa contenida': 'Puede reflejar autocontrol, incomodidad o deseo de no llamar la atención.',
      'Mirada que se aparta': 'Puede ser timidez, reflexión, incomodidad o una costumbre personal.',
      'Labios tensos': 'Pueden señalar contención, concentración o desacuerdo. No prueban enojo por sí solos.',
      'Expresión que cambia rápido': 'Puede mostrar una reacción espontánea seguida de una expresión social controlada.',
      'Sonrisa que no llega a los ojos': 'Puede ser una sonrisa social o una máscara; conviene observar el tono y la postura.',
      'Mandíbula apretada': 'Suele relacionarse con tensión, esfuerzo o contención emocional.',
      'Parpadeo acelerado': 'Puede aparecer con nerviosismo, cansancio o cambios de atención.',
      'Mirada perdida': 'Puede indicar tristeza, cansancio, reflexión o desconexión del momento.',
      'Cambio breve de expresión': 'Puede ser una microexpresión, pero necesita otros indicios para interpretarse.',
      'Rostro que vuelve a la máscara': 'Puede mostrar un intento de recuperar el control social después de una reacción emocional.',
      'Puede tener frío': 'El frío puede explicar los brazos cruzados sin que exista una emoción defensiva.',
      'Puede estar cómodo': 'Algunas personas cruzan los brazos por costumbre o comodidad; observa su línea base.',
      'Puede estar concentrado': 'El gesto puede ayudar a recogerse mientras procesa información.',
      'Puede sentirse inseguro': 'Puede ser una barrera corporal ante una situación que genera tensión, pero no lo confirma.',
      'Puede estar en desacuerdo': 'Puede coincidir con desacuerdo si también aparecen distancia, tensión o cambios de voz.',
      'El gesto no basta para saberlo': 'Esta es la lectura prudente: un gesto aislado necesita contexto y señales adicionales.',
      'Puede tener alergia': 'Tocarse la nariz puede deberse a una reacción física y no a una intención de ocultar algo.',
      'Puede sentir picor': 'Un picor real es una explicación simple que debe considerarse antes de sospechar.',
      'Puede estar nerviosa': 'El nerviosismo puede aumentar los gestos de autoconfort, pero no equivale a mentira.',
      'Puede estar pensando': 'La persona puede tocarse la nariz mientras organiza una respuesta difícil.',
      'Puede sentirse incómoda': 'La incomodidad es posible si el gesto aparece junto con otros cambios, no por sí solo.',
      'No demuestra una mentira': 'El libro insiste en que no existe un gesto único que pruebe engaño.',
      'Timidez': 'Evitar la mirada puede relacionarse con timidez y no con culpa.',
      'Inseguridad social': 'Puede ser una forma de reducir la exposición cuando la interacción resulta intensa.',
      'Respeto cultural': 'En algunas culturas, bajar la mirada ante una autoridad comunica respeto.',
      'Vergüenza': 'Puede aparecer al sentirse expuesto, aunque hace falta preguntar antes de interpretarlo.',
      'Cansancio': 'El cansancio reduce el contacto visual y la energía sin que exista un mensaje oculto.',
      'Deseo de ocultar una emoción': 'Es una posibilidad entre varias, no una conclusión automática.',
      'Tiene prisa real': 'Mirar el reloj puede responder a una obligación concreta o a una cita pendiente.',
      'Espera a alguien': 'Puede estar comprobando la hora por otra persona, no por desinterés hacia ti.',
      'Está aburrida': 'El aburrimiento es una lectura posible si coincide con desconexión y respuestas breves.',
      'Está ansiosa': 'La ansiedad puede aumentar la vigilancia del tiempo y la necesidad de terminar.',
      'Tiene una costumbre': 'Algunas personas miran el reloj automáticamente sin intención comunicativa.',
      'Quiere terminar la conversación': 'Puede serlo si aparece junto con cuerpo orientado hacia la salida y tono de cierre.',
      'Interés genuino': 'Inclinar la cabeza puede acompañar una escucha atenta, aunque no lo demuestra por sí solo.',
      'Escucha activa': 'Puede mostrar atención cuando coincide con asentir y una postura orientada hacia quien habla.',
      'Empatía': 'Puede expresar sintonía emocional, pero debe confirmarse con la conversación.',
      'Quiere oír mejor': 'También puede ser un ajuste físico para escuchar con claridad.',
      'Está procesando la información': 'La inclinación puede acompañar un esfuerzo de comprensión.',
      'No confirma atracción': 'Una inclinación de cabeza nunca debe interpretarse como consentimiento o interés romántico.',
      'Cortesía social': 'Una sonrisa puede cumplir una norma de amabilidad sin expresar alegría profunda.',
      'Sonrisa profesional': 'En atención al público puede ser un gesto aprendido y no una señal de falsedad.',
      'Incomodidad': 'Puede acompañar incomodidad si coincide con rigidez, distancia o tono tenso.',
      'Emoción oculta': 'Es posible, pero solo como hipótesis que necesita conversación y más contexto.',
      'Hábito personal': 'Cada persona tiene una forma habitual de sonreír que debe conocerse antes de juzgar.',
      'No demuestra falsedad': 'Una sonrisa sin arrugas en los ojos no convierte automáticamente a alguien en falso.',
    };
    return readings[option] || getSignalReading(option);
  }
  const actions = {
    'Respirar antes de hablar': 'Te da tiempo para regular la emoción y responder sin hacerlo por impulso.',
    'Pedir un momento': 'Permite reconocer lo que ocurre y evita responder bajo presión.',
    'Nombrar lo que siento': 'Convierte una reacción interna en una comunicación clara y responsable.',
    'Mantener una expresión neutral': 'Puede ayudarte a observar, aunque no conviene usarla para negar lo que sientes.',
    'Preguntar para comprender': 'Reduce las suposiciones y abre espacio para conocer el contexto real.',
    'Expresar mi reacción con honestidad': 'Favorece una respuesta congruente entre lo que sientes, dices y muestras.',
    'No acusar ni etiquetar': 'Evita convertir un gesto ambiguo en una acusación que puede dañar la conversación.',
    'Observar otros indicios': 'Permite formar una hipótesis más responsable a partir de un conjunto de señales.',
    'Revisar la temperatura y el contexto': 'Comprueba primero una causa física o situacional antes de atribuir una emoción.',
    'Preguntar con naturalidad': 'Abre la posibilidad de conocer la causa real sin presionar ni acusar.',
    'Escuchar la respuesta': 'Las palabras y el contexto ayudan a contrastar lo que el cuerpo parece sugerir.',
    'No sacar una conclusión todavía': 'Mantiene la interpretación abierta hasta tener información suficiente.',
    'No señalar el gesto como prueba': 'Protege la conversación de un juicio basado en un mito del lenguaje corporal.',
    'Observar si aparece un patrón': 'Un cambio repetido y contextualizado aporta más información que un gesto único.',
    'Comparar con su conducta habitual': 'La línea base permite distinguir un hábito personal de un cambio relevante.',
    'Hacer una pregunta abierta': 'Invita a explicar lo ocurrido sin imponer una respuesta o una sospecha.',
    'Escuchar el contenido': 'Evita que la atención a un gesto haga olvidar lo que la persona está diciendo.',
    'Evitar una acusación': 'Mantiene la relación segura mientras reúnes información y respetas la presunción de buena fe.',
    'No asumir culpa': 'Evita interpretar una mirada apartada como prueba de responsabilidad.',
    'Considerar su cultura': 'Reduce errores de interpretación producidos por diferencias culturales.',
    'Dar tiempo para responder': 'Baja la presión y puede ayudar a que la persona se exprese con más claridad.',
    'Preguntar si está cómodo': 'Convierte una observación en una conversación respetuosa.',
    'Escuchar sin presionar': 'Permite cuidar el vínculo y respetar el ritmo de la otra persona.',
    'Aceptar que puede no querer mirar': 'Respeta que el contacto visual no es una obligación ni una prueba de honestidad.',
    'Preguntar si necesita terminar': 'Aclara la prisa sin convertirla en un rechazo personal.',
    'Resumir lo importante': 'Cuida el tiempo de la otra persona y mantiene el objetivo de la conversación.',
    'No tomarlo como rechazo': 'Evita personalizar una señal que puede tener muchas explicaciones.',
    'Observar otros cambios': 'Ayuda a saber si el reloj es un hábito o parte de un patrón de desconexión.',
    'Ofrecer continuar después': 'Da una salida respetuosa sin exigir que la persona permanezca.',
    'Respetar su tiempo': 'Reconoce que una conversación clara también necesita límites temporales.',
    'Seguir explicando con claridad': 'Aprovecha una posible señal de atención sin forzar una interpretación.',
    'Comprobar si entendió': 'La pregunta directa confirma comprensión mejor que cualquier gesto.',
    'No asumir interés romántico': 'Evita convertir una señal de escucha en una afirmación sobre atracción.',
    'Mantener una distancia respetuosa': 'Permite que la otra persona conserve control sobre su espacio.',
    'Esperar más contexto': 'La prudencia evita etiquetar una sonrisa por un único detalle facial.',
    'Mantener un trato respetuoso': 'La cortesía no exige que conozcas o adivines la emoción de la otra persona.',
    'No forzar una conversación': 'Respeta una posible incomodidad sin convertirla en un conflicto.',
  };
  if (actions[option]) return actions[option];
  if (/preguntar|escuchar|hablar|decir|compartir|comunicar/i.test(option)) return 'Favorece una comunicación directa y reduce el riesgo de interpretar sin comprobar.';
  if (/espacio|distancia|aceptar|detener|no invadir|límite/i.test(option)) return 'Ayuda a respetar la comodidad y los límites de la otra persona.';
  if (/respirar|pausa|relajar|bajar|calma/i.test(option)) return 'Ayuda a regular la activación antes de elegir una respuesta.';
  if (/observar|mirar|comparar/i.test(option)) return 'Permite reunir más información antes de sacar una conclusión.';
  return 'Es una forma de prepararte para responder con más conciencia en una situación parecida.';
}

function getLevelSections(module, dynamic = { perceive: [], act: [] }) {
  const signals = [...dynamic.perceive, ...dynamic.act];
  return {
    identified: dynamic.perceive.length
      ? `Identificaste ${dynamic.perceive.length} señal${dynamic.perceive.length === 1 ? '' : 'es'}: ${dynamic.perceive.join(', ')}.`
      : 'Todavía no identificaste señales en este nivel.',
    meaning: signals.length
      ? `Lo que marcaste puede orientar una hipótesis, no una certeza. Percibiste: ${dynamic.perceive.join(', ') || 'ninguna señal'}. Actuarías: ${dynamic.act.join(', ') || 'sin respuesta'}. El contexto, la línea base y la conversación deben confirmar o corregir esa lectura.`
      : 'Marca las características que realmente observes para construir una lectura más útil y prudente.',
    action: LEVEL_ACTIONS[module.id],
  };
}

function getDominant(tally) {
  if (!tally) return null;
  let best = null, bestVal = -1;
  for (const k of Object.keys(tally)) { if (tally[k] > bestVal) { bestVal = tally[k]; best = k; } }
  return best;
}

function isQuestionCorrect(mod, qi, ans) {
  const opts = mod.questions[qi].options;
  if (mod.multi) {
    const correctSet = opts.map((o, i) => (o.correct ? i : null)).filter((x) => x !== null).sort();
    const selSet = (Array.isArray(ans) ? [...ans] : []).sort();
    return correctSet.length === selSet.length && correctSet.every((v, idx) => v === selSet[idx]);
  }
  return ans !== null && ans !== undefined && !!opts[ans]?.correct;
}

function emptyAnswers(mod) {
  return Array(mod.questions.length).fill(mod.multi ? [] : null);
}

/* ============================================================
   HELPERS NUEVOS
   ============================================================ */

function computeModuleTally(module, answers) {
  const tally = {};
  if (module.type === 'quiz') return tally;
  module.questions.forEach((q, qi) => {
    const idx = answers[qi];
    const opt = (idx !== null && idx !== undefined) ? q.options[idx] : null;
    if (opt?.trait) tally[opt.trait] = (tally[opt.trait] || 0) + 1;
  });
  return tally;
}

function computeTraitScores(answersByModule) {
  const scores = { ...EMPTY_SCORES };
  MODULES.forEach(m => {
    if (m.type === 'quiz') return;
    const ans = answersByModule[m.id];
    if (!ans) return;
    m.questions.forEach((q, qi) => {
      const idx = ans[qi];
      const opt = (idx !== null && idx !== undefined) ? q.options[idx] : null;
      if (opt?.trait) scores[opt.trait] += 1;
    });
  });
  return scores;
}

function aggregateDynamic(dynamicByModule, moduleId) {
  const bySit = dynamicByModule[moduleId] || {};
  let perceive = [], act = [];
  Object.values(bySit).forEach(d => {
    perceive = perceive.concat(d.perceive || []);
    act = act.concat(d.act || []);
  });
  return { perceive: [...new Set(perceive)], act: [...new Set(act)] };
}

/* ============================================================
   UI ATOMS
   ============================================================ */

function ReadingBar({ pct }) {
  return (
    <div className="fixed top-0 left-0 right-0 h-[3px] z-50" style={{ background: 'rgba(212,175,55,0.08)' }}>
      <div className="h-full transition-all duration-500 ease-out"
        style={{ width: `${pct}%`, background: 'linear-gradient(90deg,#A9832A,#D4AF37,#F0D479)' }} />
    </div>
  );
}

function TopBar({ title, stageLabel, stepText, onRoute, modulePct, globalText }) {
  return (
    <div className="sticky top-0 z-40 backdrop-blur-md"
      style={{ background: 'rgba(5,11,24,0.92)', borderBottom: '1px solid rgba(212,175,55,0.14)' }}>
      <div className="max-w-3xl mx-auto px-4 sm:px-6 py-2.5 flex items-center gap-3">
        <button onClick={onRoute}
          className="inline-flex items-center gap-1 text-[12px] font-medium px-2.5 py-1.5 rounded-full focus:outline-none focus:ring-2 focus:ring-[#D4AF37] shrink-0"
          style={{ color: '#93A2C0', background: 'rgba(147,162,192,0.08)' }}>
          <Compass size={13} /> Ruta
        </button>
        <div className="flex-1 min-w-0">
          <p className="text-[11px] uppercase tracking-[0.16em] font-semibold truncate" style={{ color: '#D4AF37' }}>{title}</p>
          <p className="text-[11px] truncate" style={{ color: '#93A2C0' }}>{stageLabel}{stepText ? ` · ${stepText}` : ''}</p>
        </div>
        <span className="text-[11px] font-medium shrink-0 hidden sm:block" style={{ color: '#5B6478' }}>{globalText}</span>
      </div>
      <div className="h-[2px] w-full" style={{ background: 'rgba(212,175,55,0.08)' }}>
        <div className="h-full transition-all duration-500" style={{ width: `${modulePct}%`, background: '#D4AF37' }} />
      </div>
    </div>
  );
}

function PrimaryButton({ children, onClick, disabled, icon: Icon = ChevronRight, full }) {
  return (
    <button onClick={onClick} disabled={disabled}
      className={`inline-flex items-center justify-center gap-2 font-semibold text-[13px] px-6 py-3 rounded-full transition-all focus:outline-none focus:ring-2 focus:ring-[#D4AF37] ${full ? 'w-full' : ''}`}
      style={{
        background: disabled ? 'rgba(212,175,55,0.12)' : 'linear-gradient(135deg,#C9A227,#E8C860)',
        color: disabled ? '#5B6478' : '#0A1428',
        cursor: disabled ? 'default' : 'pointer',
      }}>
      {children} <Icon size={16} />
    </button>
  );
}

function GhostButton({ children, onClick, icon: Icon = ChevronLeft }) {
  return (
    <button onClick={onClick}
      className="inline-flex items-center gap-1.5 text-[13px] font-medium px-4 py-3 rounded-full transition-colors focus:outline-none focus:ring-2 focus:ring-[#D4AF37]"
      style={{ color: '#93A2C0' }}>
      <Icon size={16} /> {children}
    </button>
  );
}

function SignalChip({ label, selected, explanation, onToggle, tone }) {
  const toneColor = tone === 'act' ? '#7AC48C' : '#6E9BC7';
  return (
    <div>
      <button onClick={onToggle}
        className="w-full flex items-center gap-2 text-left rounded-xl px-3 py-2.5 text-[12px] transition-all focus:outline-none focus:ring-2 focus:ring-[#D4AF37]"
        style={{
          background: selected ? 'rgba(212,175,55,0.14)' : 'rgba(147,162,192,0.05)',
          border: `1px solid ${selected ? '#D4AF37' : 'rgba(147,162,192,0.16)'}`,
          color: selected ? '#F0D479' : '#D7DCE8',
        }}>
        <span className="w-4 h-4 rounded flex items-center justify-center shrink-0"
          style={{ border: `1.5px solid ${selected ? '#D4AF37' : '#5B6478'}`, background: selected ? '#D4AF37' : 'transparent' }}>
          {selected && <Check size={11} style={{ color: '#0A1428' }} />}
        </span>
        <span className="flex-1">{label}</span>
      </button>
      {selected && explanation && (
        <p className="px-3 py-2 text-[11px] leading-relaxed" style={{ color: toneColor }}>{explanation}</p>
      )}
    </div>
  );
}

function OptionButton({ label, selected, state, onClick, disabled, multi }) {
  let bg = 'rgba(147,162,192,0.045)', border = 'rgba(147,162,192,0.14)', color = '#D7DCE8';
  if (state === 'correct') { bg = 'rgba(122,196,140,0.14)'; border = '#7AC48C'; color = '#B7E8C4'; }
  else if (state === 'wrong') { bg = 'rgba(201,116,74,0.14)'; border = '#C9744A'; color = '#E8B7A0'; }
  else if (state === 'dim') { bg = 'rgba(147,162,192,0.03)'; border = 'rgba(147,162,192,0.08)'; color = '#5B6478'; }
  else if (selected) { bg = 'rgba(212,175,55,0.14)'; border = '#D4AF37'; color = '#F0D479'; }
  return (
    <button onClick={onClick} disabled={disabled}
      className="w-full text-left rounded-xl px-4 py-3.5 text-[14px] leading-snug transition-all duration-150 focus:outline-none focus:ring-2 focus:ring-[#D4AF37] flex items-center justify-between gap-3"
      style={{ background: bg, border: `1px solid ${border}`, color, cursor: disabled ? 'default' : 'pointer' }}>
      <span>{label}</span>
      {state === 'correct' && <Check size={16} className="shrink-0" style={{ color: '#7AC48C' }} />}
      {state === 'wrong' && <XIcon size={16} className="shrink-0" style={{ color: '#C9744A' }} />}
      {multi && state === 'idle' && (
        <span className="w-4 h-4 rounded shrink-0 flex items-center justify-center"
          style={{ border: `1.5px solid ${selected ? '#D4AF37' : 'rgba(147,162,192,0.35)'}`, background: selected ? '#D4AF37' : 'transparent' }}>
          {selected && <Check size={11} style={{ color: '#0A1428' }} />}
        </span>
      )}
    </button>
  );
}

/* ============================================================
   APP
   ============================================================ */

function App() {
  const [screen, setScreen] = useState('intro'); // intro | ethics | map | question | practice | mirror | final
  const [moduleIndex, setModuleIndex] = useState(0);
  const [questionIndex, setQuestionIndex] = useState(0);
  const [answersByModule, setAnswersByModule] = useState({});
  const [dynamicByModule, setDynamicByModule] = useState({});
  const [checkedByModule, setCheckedByModule] = useState({});
  const [completedModules, setCompletedModules] = useState([]);
  const [practiceIndex, setPracticeIndex] = useState(0);
  const [direction, setDirection] = useState('forward');

  const currentModule = MODULES[moduleIndex];
  const isQuiz = currentModule.type === 'quiz';
  const isMulti = !!currentModule.multi;
  const currentQuestion = currentModule.questions[questionIndex];
  const moduleAnswers = answersByModule[currentModule.id] || emptyAnswers(currentModule);
  const currentAnswer = moduleAnswers[questionIndex];
  const hasAnswer = isMulti ? Array.isArray(currentAnswer) && currentAnswer.length > 0 : (currentAnswer !== null && currentAnswer !== undefined);
  const checked = !!checkedByModule[currentModule.id];
  const allDone = completedModules.length === MODULES.length;

  const moduleTally = computeModuleTally(currentModule, moduleAnswers);
  const aggregate = aggregateDynamic(dynamicByModule, currentModule.id);
  const currentDynamic = (dynamicByModule[currentModule.id] || {})[practiceIndex] || { perceive: [], act: [] };
  const dynamicDef = getLevelDynamic(currentModule, practiceIndex);

  const totalSteps = isQuiz ? currentModule.questions.length + 1 : currentModule.questions.length + 2;
  let currentStep = 0;
  if (screen === 'question') currentStep = questionIndex + (isQuiz && checked ? 1 : 0);
  else if (screen === 'practice') currentStep = currentModule.questions.length;
  else if (screen === 'mirror') currentStep = totalSteps;
  const modulePct = Math.round((currentStep / totalSteps) * 100);
  const globalText = `${completedModules.length}/${MODULES.length} capítulos`;
  const globalPct = Math.round((completedModules.length / MODULES.length) * 100);

  function startModule(idx) {
    setModuleIndex(idx);
    setQuestionIndex(0);
    setPracticeIndex(0);
    setDirection('forward');
    setCheckedByModule(prev => ({ ...prev, [MODULES[idx].id]: false }));
    setScreen('question');
  }

  function selectOption(i) {
    if (isQuiz && checked) return;
    const m = currentModule;
    setAnswersByModule(prev => {
      const ans = [...(prev[m.id] || emptyAnswers(m))];
      if (isMulti) {
        const arr = Array.isArray(ans[questionIndex]) ? ans[questionIndex] : [];
        ans[questionIndex] = arr.includes(i) ? arr.filter(x => x !== i) : [...arr, i];
      } else {
        ans[questionIndex] = i;
      }
      return { ...prev, [m.id]: ans };
    });
  }

  function markCompleted(id) {
    setCompletedModules(prev => prev.includes(id) ? prev : [...prev, id]);
  }

  function nextFromQuestion() {
    const m = currentModule;
    if (isQuiz && !checked) {
      if (!hasAnswer) return;
      setCheckedByModule(prev => ({ ...prev, [m.id]: true }));
      return;
    }
    if (questionIndex < m.questions.length - 1) {
      setQuestionIndex(q => q + 1);
      setCheckedByModule(prev => ({ ...prev, [m.id]: false }));
      setDirection('forward');
    } else {
      if (isQuiz) {
        markCompleted(m.id);
        setScreen('mirror');
      } else {
        setPracticeIndex(0);
        setScreen('practice');
      }
      setDirection('forward');
    }
  }

  function backFromQuestion() {
    setDirection('backward');
    setCheckedByModule(prev => ({ ...prev, [currentModule.id]: false }));
    if (questionIndex > 0) setQuestionIndex(q => q - 1);
    else setScreen('map');
  }

  function toggleDynamic(type, value) {
    setDynamicByModule(prev => {
      const byModule = { ...(prev[currentModule.id] || {}) };
      const sit = { ...(byModule[practiceIndex] || { perceive: [], act: [] }) };
      const list = sit[type] || [];
      sit[type] = list.includes(value) ? list.filter(x => x !== value) : [...list, value];
      byModule[practiceIndex] = sit;
      return { ...prev, [currentModule.id]: byModule };
    });
  }

  function nextFromPractice() {
    markCompleted(currentModule.id);
    setScreen('mirror');
    setDirection('forward');
  }

  function nextFromMirror() {
    const after = MODULES.findIndex((m, i) => i > moduleIndex && !completedModules.includes(m.id));
    if (after !== -1) { startModule(after); return; }
    const anyPending = MODULES.findIndex(m => !completedModules.includes(m.id));
    if (anyPending !== -1) { startModule(anyPending); return; }
    setScreen('final');
    setDirection('forward');
  }

  function resetAll() {
    setScreen('intro');
    setModuleIndex(0);
    setQuestionIndex(0);
    setAnswersByModule({});
    setDynamicByModule({});
    setCheckedByModule({});
    setCompletedModules([]);
    setPracticeIndex(0);
  }

  const pageKey = `${screen}-${moduleIndex}-${questionIndex}-${practiceIndex}`;
  const pageClass = direction === 'forward' ? 'page-forward' : 'page-back';

  let quizCorrect = 0;
  if (isQuiz) {
    currentModule.questions.forEach((q, qi) => {
      if (isQuestionCorrect(currentModule, qi, moduleAnswers[qi])) quizCorrect += 1;
    });
  }
  const dominant = !isQuiz ? getDominant(moduleTally) : null;
  const dominantInfo = dominant ? TRAIT_INFO[dominant] : null;

  const totalScores = computeTraitScores(answersByModule);
  const finalDominant = getDominant(totalScores);
  const finalTrait = finalDominant ? TRAIT_INFO[finalDominant] : null;

  return (
    <div
      className="min-h-screen w-full flex flex-col relative"
      style={{
        background: 'radial-gradient(ellipse 90% 55% at 50% -8%, #10203C 0%, #081326 55%, #050B18 100%)',
        color: '#EDE3C8',
        fontFamily: "ui-sans-serif, system-ui, -apple-system, sans-serif",
      }}
    >
      <style>{`
        .font-display { font-family: ui-serif, Georgia, 'Times New Roman', serif; }
        @keyframes slideInRight { from { opacity:0; transform: translateX(18px);} to { opacity:1; transform: translateX(0);} }
        @keyframes slideInLeft { from { opacity:0; transform: translateX(-18px);} to { opacity:1; transform: translateX(0);} }
        .page-forward { animation: slideInRight .38s cubic-bezier(.2,.7,.3,1) both; }
        .page-back { animation: slideInLeft .38s cubic-bezier(.2,.7,.3,1) both; }
        @media (prefers-reduced-motion: reduce) {
          .page-forward, .page-back { animation: none !important; }
        }
        ::selection { background: rgba(212,175,55,0.35); }
      `}</style>

      {screen !== 'intro' && <ReadingBar pct={globalPct} />}

      {/* ---------------- INTRO ---------------- */}
      {screen === 'intro' && (
        <div className="flex-1 flex items-center justify-center px-5 sm:px-8 py-10 sm:py-16 relative overflow-hidden">
          <div className="relative grid grid-cols-1 sm:grid-cols-2 gap-10 sm:gap-12 max-w-6xl w-full p-2 sm:p-8 lg:p-14 page-forward"
            style={{ borderLeft: '3px solid #D4AF37' }}>
            <div className="flex flex-col justify-between min-h-[420px]">
              <div>
                <div className="flex items-center gap-3 mb-10" style={{ color: '#D4AF37' }}>
                  <span className="w-9 h-px" style={{ background: '#D4AF37' }} />
                  <span className="text-[10px] tracking-[0.28em] uppercase font-semibold">Experiencia interactiva · 2026</span>
                </div>
                <p className="text-[13px] tracking-[0.28em] uppercase mb-4" style={{ color: '#93A2C0' }}>Conócete · 2026</p>
                <h1 className="font-display text-5xl sm:text-7xl lg:text-8xl leading-[0.92] mb-7" style={{ color: '#F0D479' }}>
                  El lenguaje<br /><em>secreto</em><br />de tu cuerpo
                </h1>
                <div className="h-px w-44 mb-6" style={{ background: 'linear-gradient(90deg,#D4AF37,rgba(212,175,55,0))' }} />
                <p className="text-base sm:text-lg leading-relaxed max-w-lg" style={{ color: '#D7DCE8' }}>
                  Descubre lo que revelan tus gestos, indicios y microexpresiones, incluso aquello que no ves de ti mismo.
                </p>
              </div>
              <div className="mt-10">
                <PrimaryButton onClick={() => setScreen('ethics')}>Entrar a la experiencia</PrimaryButton>
                <p className="text-[11px] mt-5 tracking-wide" style={{ color: '#5B6478' }}>
                  Una guía de observación y autoconocimiento basada en el libro de Yoeldis Castillo Quiala y Junior Coronel Durán.
                </p>
              </div>
            </div>

            <div className="border-l pl-8 sm:pl-10 flex flex-col justify-center" style={{ borderColor: 'rgba(212,175,55,0.22)' }}>
              <p className="text-[11px] tracking-[0.25em] uppercase font-semibold mb-6" style={{ color: '#D4AF37' }}>Lo que vas a hacer</p>
              <div className="space-y-3">
                {[
                  ['1', 'Elige un capítulo', 'Una pregunta a la vez. Sin prisa.'],
                  ['2', 'Responde', 'Al marcar, ves qué dice de ti.'],
                  ['3', 'Practica la mirada', 'Marca señales y acciones: te explico por qué.'],
                  ['4', 'Mira tu espejo', 'Un resumen claro de lo que viste y lo que harías.'],
                ].map(([n, t, d]) => (
                  <div key={n} className="flex gap-4 rounded-2xl p-4" style={{ background: 'rgba(147,162,192,0.055)', border: '1px solid rgba(147,162,192,0.16)' }}>
                    <span className="font-display text-2xl" style={{ color: '#D4AF37' }}>{n}</span>
                    <div>
                      <p className="font-display text-lg" style={{ color: '#EDE3C8' }}>{t}</p>
                      <p className="text-[12px]" style={{ color: '#93A2C0' }}>{d}</p>
                    </div>
                  </div>
                ))}
              </div>
              <p className="text-[12px] leading-relaxed mt-8" style={{ color: '#93A2C0' }}>
                No es un test de personalidad. Es una guía para observar con más cuidado y equivocarte menos.
              </p>
            </div>
          </div>
        </div>
      )}

      {/* ---------------- ETHICS ---------------- */}
      {screen === 'ethics' && (
        <div className="flex-1 flex items-center justify-center px-6 py-16 max-w-lg mx-auto w-full page-forward">
          <div className="w-full text-center">
            <div className="w-14 h-14 rounded-full flex items-center justify-center mx-auto mb-6"
              style={{ background: 'rgba(212,175,55,0.14)', color: '#D4AF37' }}>
              <Compass size={22} />
            </div>
            <h2 className="font-display italic text-3xl mb-6" style={{ color: '#F0D479' }}>Antes de empezar</h2>
            <div className="text-left space-y-3 text-[14px] leading-relaxed mb-10" style={{ color: '#D7DCE8' }}>
              <p><span style={{ color: '#D4AF37', fontWeight: 600 }}>No es un detector de mentiras.</span> Ningún gesto, aislado, prueba nada sobre ti ni sobre nadie.</p>
              <p><span style={{ color: '#D4AF37', fontWeight: 600 }}>No te clasifica.</span> Tus respuestas muestran una tendencia, un punto de partida para observarte.</p>
              <p><span style={{ color: '#D4AF37', fontWeight: 600 }}>No es para juzgar.</span> Usa lo que aprendas para comprender, nunca para manipular.</p>
            </div>
            <div className="flex items-center justify-between gap-3 pt-4">
              <GhostButton onClick={() => setScreen('intro')}>Portada</GhostButton>
              <PrimaryButton onClick={() => setScreen('map')}>Entiendo, ver la ruta</PrimaryButton>
            </div>
          </div>
        </div>
      )}

      {/* ---------------- MAP ---------------- */}
      {screen === 'map' && (
        <div className="flex-1 px-5 sm:px-8 pb-16 pt-8 max-w-3xl mx-auto w-full page-forward">
          <div className="mb-6">
            <p className="text-[11px] tracking-[0.25em] uppercase font-semibold mb-2" style={{ color: '#D4AF37' }}>Tu ruta</p>
            <h2 className="font-display italic text-3xl mb-2" style={{ color: '#F0D479' }}>Elige por dónde empezar</h2>
            <p className="text-sm" style={{ color: '#93A2C0' }}>
              8 capítulos y 4 entrenamientos bonus. Puedes hacerlos en orden o ir al que te llame.
            </p>
            <p className="text-[11px] mt-2" style={{ color: '#5B6478' }}>
              {completedModules.length} de {MODULES.length} completados · ~45 min en total
            </p>
          </div>

          {completedModules.length === 0 ? (
            <PrimaryButton full onClick={() => startModule(0)}>Empezar por el capítulo 1</PrimaryButton>
          ) : !allDone ? (
            <PrimaryButton full onClick={() => {
              const next = MODULES.findIndex(m => !completedModules.includes(m.id));
              startModule(next === -1 ? 0 : next);
            }}>
              Continuar por donde ibas
            </PrimaryButton>
          ) : (
            <PrimaryButton full onClick={() => setScreen('final')} icon={Sparkles}>Ver mi reflejo final</PrimaryButton>
          )}

          <div className="mt-8 space-y-2">
            <p className="text-[11px] tracking-[0.2em] uppercase font-semibold mb-2" style={{ color: '#D4AF37' }}>Capítulos</p>
            {MODULES.filter(m => m.type !== 'quiz').map(m => {
              const idx = MODULES.indexOf(m);
              const done = completedModules.includes(m.id);
              const Icon = m.Icon;
              const tally = computeModuleTally(m, answersByModule[m.id] || emptyAnswers(m));
              const dom = done ? getDominant(tally) : null;
              return (
                <button key={m.id} onClick={() => startModule(idx)}
                  className="w-full text-left rounded-2xl p-4 flex items-center gap-4 transition-all hover:-translate-y-0.5 focus:outline-none focus:ring-2 focus:ring-[#D4AF37]"
                  style={{
                    background: done ? 'rgba(212,175,55,0.06)' : 'rgba(147,162,192,0.045)',
                    border: `1px solid ${done ? 'rgba(212,175,55,0.35)' : 'rgba(147,162,192,0.14)'}`,
                  }}>
                  <div className="w-10 h-10 rounded-full flex items-center justify-center shrink-0"
                    style={{ background: 'rgba(212,175,55,0.14)', color: '#D4AF37' }}>
                    <Icon size={18} />
                  </div>
                  <div className="flex-1 min-w-0">
                    <p className="font-display text-lg leading-snug" style={{ color: '#EDE3C8' }}>{m.title}</p>
                    <p className="text-[12px] truncate" style={{ color: '#93A2C0' }}>
                      {m.subtitle} · {m.questions.length} preguntas · ~{Math.max(3, m.questions.length)} min
                    </p>
                  </div>
                  {done ? (
                    <span className="flex items-center gap-1 text-[10px] uppercase tracking-wider font-semibold px-2 py-1 rounded-full shrink-0"
                      style={{ background: `${TRAIT_INFO[dom]?.color || '#D4AF37'}22`, color: TRAIT_INFO[dom]?.color || '#D4AF37' }}>
                      <Check size={11} /> {TRAIT_INFO[dom]?.label || 'Hecho'}
                    </span>
                  ) : (
                    <ChevronRight size={16} style={{ color: '#5B6478' }} />
                  )}
                </button>
              );
            })}
          </div>

          <div className="flex items-center gap-3 mt-10 mb-4">
            <div className="h-px flex-1" style={{ background: 'rgba(212,175,55,0.25)' }} />
            <span className="text-[11px] tracking-[0.25em] uppercase font-semibold" style={{ color: '#D4AF37' }}>Bonus</span>
            <div className="h-px flex-1" style={{ background: 'rgba(212,175,55,0.25)' }} />
          </div>
          <p className="text-[12px] text-center max-w-md mx-auto mb-4" style={{ color: '#93A2C0' }}>
            Entrenamiento: microexpresiones, indicios y su combinación, con corrección y explicación del libro.
          </p>
          <div className="space-y-2">
            {MODULES.filter(m => m.type === 'quiz').map(m => {
              const idx = MODULES.indexOf(m);
              const done = completedModules.includes(m.id);
              const Icon = m.Icon;
              const ans = answersByModule[m.id] || emptyAnswers(m);
              let correct = 0;
              if (done) m.questions.forEach((q, qi) => { if (isQuestionCorrect(m, qi, ans[qi])) correct += 1; });
              return (
                <button key={m.id} onClick={() => startModule(idx)}
                  className="w-full text-left rounded-2xl p-4 flex items-center gap-4 transition-all hover:-translate-y-0.5 focus:outline-none focus:ring-2 focus:ring-[#D4AF37]"
                  style={{
                    background: done ? 'rgba(212,175,55,0.09)' : 'rgba(212,175,55,0.035)',
                    border: `1px solid ${done ? 'rgba(212,175,55,0.4)' : 'rgba(212,175,55,0.22)'}`,
                  }}>
                  <div className="w-10 h-10 rounded-full flex items-center justify-center shrink-0"
                    style={{ background: 'rgba(212,175,55,0.16)', color: '#D4AF37' }}>
                    <Icon size={18} />
                  </div>
                  <div className="flex-1 min-w-0">
                    <p className="font-display text-lg leading-snug flex items-center gap-2" style={{ color: '#EDE3C8' }}>
                      {m.title}
                      <span className="text-[9px] uppercase tracking-wider font-semibold px-1.5 py-0.5 rounded"
                        style={{ background: 'rgba(212,175,55,0.22)', color: '#D4AF37' }}>Bonus</span>
                    </p>
                    <p className="text-[12px] truncate" style={{ color: '#D4AF37' }}>
                      {m.subtitle} · {m.questions.length} preguntas
                    </p>
                  </div>
                  {done ? (
                    <span className="flex items-center gap-1 text-[10px] uppercase tracking-wider font-semibold px-2 py-1 rounded-full shrink-0"
                      style={{ background: 'rgba(212,175,55,0.18)', color: '#D4AF37' }}>
                      <Check size={11} /> {correct}/{m.questions.length}
                    </span>
                  ) : (
                    <ChevronRight size={16} style={{ color: '#5B6478' }} />
                  )}
                </button>
              );
            })}
          </div>
        </div>
      )}

      {/* ---------------- QUESTION ---------------- */}
      {screen === 'question' && (
        <div className="flex-1 flex flex-col w-full">
          <TopBar
            title={currentModule.title}
            stageLabel={isQuiz ? 'Bonus' : `Capítulo ${moduleIndex + 1}`}
            stepText={`Pregunta ${questionIndex + 1} de ${currentModule.questions.length}`}
            onRoute={() => setScreen('map')}
            modulePct={modulePct}
            globalText={globalText}
          />
          <div className="flex-1 flex flex-col px-5 sm:px-8 pb-10 pt-8 max-w-2xl mx-auto w-full">
            <div key={pageKey} className={`${pageClass} flex-1 flex flex-col`}>
              <h2 className="font-display text-2xl sm:text-3xl leading-snug mb-2" style={{ color: '#EDE3C8' }}>
                {currentQuestion.prompt}
              </h2>
              {isMulti && (
                <p className="text-[12px] mb-6 italic" style={{ color: '#93A2C0' }}>Marca todas las opciones que apliquen.</p>
              )}
              {!isMulti && <div className="mb-6" />}

              <div className="space-y-2.5">
                {currentQuestion.options.map((opt, i) => {
                  const isSelected = isMulti
                    ? Array.isArray(currentAnswer) && currentAnswer.includes(i)
                    : currentAnswer === i;
                  let state = 'idle';
                  if (isQuiz && checked) {
                    if (opt.correct) state = 'correct';
                    else if (isSelected) state = 'wrong';
                    else state = 'dim';
                  }
                  return (
                    <OptionButton key={i} label={opt.text} selected={isSelected} state={state}
                      onClick={() => selectOption(i)} disabled={isQuiz && checked} multi={isMulti} />
                  );
                })}
              </div>

              {!isQuiz && hasAnswer && (() => {
                const opt = currentQuestion.options[currentAnswer];
                const info = opt?.trait ? TRAIT_INFO[opt.trait] : null;
                if (!info) return null;
                return (
                  <div className="mt-4 rounded-xl px-4 py-3" style={{ background: `${info.color}14`, border: `1px solid ${info.color}55` }}>
                    <p className="text-[10px] uppercase tracking-[0.18em] font-semibold mb-1" style={{ color: info.color }}>Lo que dice de ti</p>
                    <p className="text-[13px] leading-relaxed" style={{ color: '#D7DCE8' }}>
                      <strong style={{ color: info.color }}>{info.label}.</strong> {info.mirrorTitle}.
                    </p>
                  </div>
                );
              })()}

              {isQuiz && checked && (
                <div className="mt-4 rounded-xl px-4 py-3.5 text-[13px] leading-relaxed"
                  style={{ background: 'rgba(212,175,55,0.06)', border: '1px solid rgba(212,175,55,0.2)', color: '#D7DCE8' }}>
                  <span className="text-[10px] uppercase tracking-wider font-semibold block mb-1.5" style={{ color: '#D4AF37' }}>Por qué</span>
                  {currentQuestion.explanation}
                </div>
              )}

              <div className="flex items-center justify-between gap-3 pt-8">
                <GhostButton onClick={backFromQuestion}>{questionIndex === 0 ? 'Ruta' : 'Atrás'}</GhostButton>
                <PrimaryButton onClick={nextFromQuestion} disabled={!hasAnswer}>
                  {isQuiz && !checked
                    ? 'Verificar'
                    : questionIndex === currentModule.questions.length - 1
                      ? (isQuiz ? 'Ver resultado' : 'Ir a la práctica')
                      : 'Siguiente'}
                </PrimaryButton>
              </div>
            </div>
          </div>
        </div>
      )}

      {/* ---------------- PRACTICE ---------------- */}
      {screen === 'practice' && !isQuiz && (
        <div className="flex-1 flex flex-col w-full">
          <TopBar
            title={currentModule.title}
            stageLabel="Práctica de observación"
            stepText={`Situación ${practiceIndex + 1} de ${currentModule.questions.length}`}
            onRoute={() => setScreen('map')}
            modulePct={modulePct}
            globalText={globalText}
          />
          <div className="flex-1 flex flex-col px-5 sm:px-8 pb-10 pt-8 max-w-2xl mx-auto w-full">
            <div key={pageKey} className={`${pageClass} flex-1 flex flex-col`}>
              <p className="text-[12px] leading-relaxed mb-4" style={{ color: '#93A2C0' }}>
                Ahora entrena la mirada. Marca lo que ves y lo que harías en esta situación. Si marcas, te explico por qué. Puedes marcar todo, algo o nada: el espejo te espera igual.
              </p>

              <div className="flex flex-wrap gap-2 mb-5">
                {currentModule.questions.map((_, i) => (
                  <button key={i} onClick={() => setPracticeIndex(i)}
                    className="text-[11px] font-semibold px-3 py-1.5 rounded-full transition-all focus:outline-none focus:ring-2 focus:ring-[#D4AF37]"
                    style={{
                      background: i === practiceIndex ? 'rgba(212,175,55,0.18)' : 'rgba(147,162,192,0.06)',
                      border: `1px solid ${i === practiceIndex ? '#D4AF37' : 'rgba(147,162,192,0.16)'}`,
                      color: i === practiceIndex ? '#F0D479' : '#93A2C0',
                    }}>
                    Situación {i + 1}
                  </button>
                ))}
              </div>

              <div className="rounded-2xl p-4 mb-4" style={{ background: 'rgba(110,155,199,0.08)', border: '1px solid rgba(110,155,199,0.3)' }}>
                <p className="text-[10px] uppercase tracking-[0.18em] font-semibold mb-2" style={{ color: '#6E9BC7' }}>A · Lo que percibes</p>
                <p className="text-[13px] leading-relaxed mb-3" style={{ color: '#D7DCE8' }}>{dynamicDef.perceive}</p>
                <div className="grid sm:grid-cols-2 gap-2">
                  {dynamicDef.options.map(option => (
                    <SignalChip key={option} label={option}
                      selected={currentDynamic.perceive.includes(option)}
                      explanation={getDynamicReading('perceive', option)}
                      onToggle={() => toggleDynamic('perceive', option)} tone="perceive" />
                  ))}
                </div>
              </div>

              <div className="rounded-2xl p-4 mb-4" style={{ background: 'rgba(122,196,140,0.08)', border: '1px solid rgba(122,196,140,0.3)' }}>
                <p className="text-[10px] uppercase tracking-[0.18em] font-semibold mb-2" style={{ color: '#7AC48C' }}>B · Cómo actuarías tú</p>
                <p className="text-[13px] leading-relaxed mb-3" style={{ color: '#D7DCE8' }}>{dynamicDef.act}</p>
                <div className="grid sm:grid-cols-2 gap-2">
                  {dynamicDef.actions.map(option => (
                    <SignalChip key={option} label={option}
                      selected={currentDynamic.act.includes(option)}
                      explanation={getDynamicReading('act', option)}
                      onToggle={() => toggleDynamic('act', option)} tone="act" />
                  ))}
                </div>
              </div>

              <p className="text-[11px] text-center" style={{ color: '#5B6478' }}>
                {currentDynamic.perceive.length + currentDynamic.act.length} marcas en esta situación
              </p>

              <div className="flex items-center justify-between gap-3 pt-6">
                <GhostButton onClick={() => setScreen('question')}>Volver a las preguntas</GhostButton>
                <PrimaryButton onClick={nextFromPractice}>Ver mi espejo</PrimaryButton>
              </div>
            </div>
          </div>
        </div>
      )}

      {/* ---------------- MIRROR ---------------- */}
      {screen === 'mirror' && (
        <div className="flex-1 flex flex-col w-full">
          <TopBar
            title={currentModule.title}
            stageLabel="Tu espejo"
            stepText={isQuiz ? 'Resultado' : 'Cierre del capítulo'}
            onRoute={() => setScreen('map')}
            modulePct={100}
            globalText={globalText}
          />
          <div className="flex-1 flex flex-col px-5 sm:px-8 pb-10 pt-8 max-w-2xl mx-auto w-full">
            <div key={pageKey} className={`${pageClass} flex-1 flex flex-col`}>
              <p className="text-[11px] uppercase tracking-[0.25em] font-semibold mb-2" style={{ color: '#D4AF37' }}>Cae el telón</p>

              {isQuiz ? (
                <>
                  <h2 className="font-display italic text-4xl mb-3" style={{ color: '#F0D479' }}>
                    {quizCorrect} de {currentModule.questions.length}
                  </h2>
                  <p className="text-[15px] leading-relaxed mb-6" style={{ color: '#D7DCE8' }}>
                    {quizCorrect === currentModule.questions.length
                      ? 'Ojo clínico. Lees los racimos de señales, no gestos sueltos, que es justo la diferencia entre un observador casual y uno entrenado.'
                      : quizCorrect >= currentModule.questions.length - 2
                        ? 'Buen observador. Sigue practicando: la clave siempre está en combinar tres indicios, nunca en juzgar uno solo.'
                        : 'Ir despacio también es parte del entrenamiento. Vuelve al capítulo de emociones y repasa cómo se combinan microexpresión, gesto y contexto.'}
                  </p>
                  {(() => {
                    const missed = currentModule.questions.map((_, qi) => qi).filter(qi => !isQuestionCorrect(currentModule, qi, moduleAnswers[qi]));
                    if (missed.length === 0) return null;
                    return (
                      <div className="text-left rounded-xl px-5 py-4 mb-6"
                        style={{ background: 'rgba(212,175,55,0.06)', border: '1px solid rgba(212,175,55,0.2)' }}>
                        <span className="flex items-center gap-1.5 text-[10px] uppercase tracking-wider font-semibold mb-3" style={{ color: '#D4AF37' }}>
                          <Lightbulb size={12} /> En qué seguir trabajando
                        </span>
                        <div className="space-y-3">
                          {missed.map(qi => (
                            <p key={qi} className="text-[13px] leading-relaxed" style={{ color: '#B9C2D6' }}>
                              {currentModule.questions[qi].explanation}
                            </p>
                          ))}
                        </div>
                      </div>
                    );
                  })()}
                </>
              ) : (
                <>
                  {dominantInfo && (
                    <>
                      <h2 className="font-display italic text-4xl mb-3" style={{ color: dominantInfo.color }}>
                        {dominantInfo.mirrorTitle}
                      </h2>
                      <p className="text-[15px] leading-relaxed mb-6" style={{ color: '#D7DCE8' }}>
                        {dominantInfo.text(currentModule.theme)}
                      </p>
                    </>
                  )}

                  {(aggregate.perceive.length > 0 || aggregate.act.length > 0) && (() => {
                    const sections = getLevelSections(currentModule, aggregate);
                    return (
                      <div className="grid gap-3 text-left mb-6">
                        <div className="rounded-2xl px-5 py-4" style={{ background: 'rgba(110,155,199,0.08)', borderLeft: '3px solid #6E9BC7' }}>
                          <p className="text-[10px] uppercase tracking-wider font-semibold mb-2" style={{ color: '#6E9BC7' }}>1 · Lo que identificaste</p>
                          <p className="text-[13px] leading-relaxed" style={{ color: '#D7DCE8' }}>{sections.identified}</p>
                        </div>
                        <div className="rounded-2xl px-5 py-4" style={{ background: 'rgba(122,196,140,0.08)', borderLeft: '3px solid #7AC48C' }}>
                          <p className="text-[10px] uppercase tracking-wider font-semibold mb-2" style={{ color: '#7AC48C' }}>2 · Lo que significa</p>
                          <p className="text-[13px] leading-relaxed" style={{ color: '#D7DCE8' }}>{sections.meaning}</p>
                        </div>
                        <div className="rounded-2xl px-5 py-4" style={{ background: 'rgba(212,175,55,0.08)', borderLeft: '3px solid #D4AF37' }}>
                          <p className="text-[10px] uppercase tracking-wider font-semibold mb-2" style={{ color: '#D4AF37' }}>3 · Qué puedes hacer con esto</p>
                          <p className="text-[13px] leading-relaxed" style={{ color: '#D7DCE8' }}>{sections.action}</p>
                        </div>
                      </div>
                    );
                  })()}

                  <div className="rounded-2xl px-5 py-4 mb-6 text-left"
                    style={{ background: 'rgba(147,162,192,0.045)', border: '1px solid rgba(147,162,192,0.14)' }}>
                    <span className="text-[10px] uppercase tracking-wider font-semibold" style={{ color: '#D4AF37' }}>Resumen del capítulo</span>
                    <p className="text-[13px] leading-relaxed mt-2" style={{ color: '#D7DCE8' }}>
                      {getLevelSummary(currentModule, moduleTally, aggregate)}
                    </p>
                    <p className="text-[11px] mt-3" style={{ color: '#93A2C0' }}>
                      {BOOK_PARTS[currentModule.id]} · Las señales orientan una conversación contigo; no son un diagnóstico.
                    </p>
                  </div>
                </>
              )}

              <div className="flex items-center justify-between gap-3 pt-4">
                <GhostButton onClick={() => setScreen('map')}>Ruta</GhostButton>
                <PrimaryButton onClick={nextFromMirror}>
                  {allDone ? 'Ver mi reflejo final' : 'Siguiente capítulo'}
                </PrimaryButton>
              </div>
            </div>
          </div>
        </div>
      )}

      {/* ---------------- FINAL ---------------- */}
      {screen === 'final' && (
        <div className="flex-1 flex flex-col w-full">
          <TopBar
            title="Tu reflejo final"
            stageLabel="Cierre del viaje"
            stepText=""
            onRoute={() => setScreen('map')}
            modulePct={100}
            globalText={globalText}
          />
          <div className="flex-1 flex flex-col px-5 sm:px-8 pb-16 pt-8 max-w-2xl mx-auto w-full">
            <div className="page-forward flex-1 flex flex-col">
              <p className="text-[11px] uppercase tracking-[0.25em] font-semibold mb-2" style={{ color: '#D4AF37' }}>Fin del recorrido</p>
              <h2 className="font-display italic text-4xl mb-4" style={{ color: '#F0D479' }}>
                Tu cuerpo, visto con calma
              </h2>
              <p className="text-[15px] leading-relaxed mb-8" style={{ color: '#D7DCE8' }}>
                Has recorrido 8 capítulos y 4 entrenamientos. Esto es lo que tus respuestas dibujan cuando se miran juntas. No es una etiqueta: es un punto de partida.
              </p>

              {finalTrait && (
                <div className="rounded-2xl p-5 mb-6 text-center"
                  style={{ background: `${finalTrait.color}14`, border: `1px solid ${finalTrait.color}55` }}>
                  <p className="text-[10px] uppercase tracking-[0.2em] font-semibold mb-2" style={{ color: finalTrait.color }}>Tu tendencia dominante</p>
                  <p className="font-display italic text-3xl mb-2" style={{ color: finalTrait.color }}>{finalTrait.label}</p>
                  <p className="text-[13px] leading-relaxed" style={{ color: '#D7DCE8' }}>
                    {finalTrait.text('tu manera de estar en el mundo')}
                  </p>
                </div>
              )}

              <div className="rounded-2xl p-5 mb-6"
                style={{ background: 'rgba(147,162,192,0.045)', border: '1px solid rgba(147,162,192,0.14)' }}>
                <p className="text-[10px] uppercase tracking-wider font-semibold mb-3" style={{ color: '#D4AF37' }}>Cómo se reparten tus respuestas</p>
                <div className="space-y-2">
                  {Object.keys(EMPTY_SCORES).map(k => {
                    const info = TRAIT_INFO[k];
                    const val = totalScores[k] || 0;
                    const max = Math.max(...Object.values(totalScores), 1);
                    const pct = Math.round((val / max) * 100);
                    return (
                      <div key={k} className="flex items-center gap-3">
                        <span className="text-[12px] w-20 shrink-0" style={{ color: info.color }}>{info.label}</span>
                        <div className="flex-1 h-2 rounded-full" style={{ background: 'rgba(147,162,192,0.08)' }}>
                          <div className="h-full rounded-full transition-all duration-700"
                            style={{ width: `${pct}%`, background: info.color }} />
                        </div>
                        <span className="text-[11px] w-6 text-right" style={{ color: '#93A2C0' }}>{val}</span>
                      </div>
                    );
                  })}
                </div>
              </div>

              <div className="rounded-2xl p-5 mb-6"
                style={{ background: 'rgba(212,175,55,0.06)', border: '1px solid rgba(212,175,55,0.22)' }}>
                <p className="text-[10px] uppercase tracking-wider font-semibold mb-3" style={{ color: '#D4AF37' }}>Tres cosas para llevarte</p>
                <ol className="space-y-3 text-[13px] leading-relaxed" style={{ color: '#D7DCE8' }}>
                  <li><strong style={{ color: '#F0D479' }}>1.</strong> Un gesto aislado no es una prueba: es una pregunta que puedes hacer.</li>
                  <li><strong style={{ color: '#F0D479' }}>2.</strong> Antes de interpretar, mira el medio y la escena. Si explican el gesto, no hay nada que interpretar.</li>
                  <li><strong style={{ color: '#F0D479' }}>3.</strong> Cuando dudes, pregunta. Preguntar reduce más la probabilidad de error que cualquier gesto.</li>
                </ol>
              </div>

              <p className="text-[13px] leading-relaxed italic mb-8" style={{ color: '#93A2C0' }}>
                «El cuerpo no miente, pero tampoco habla solo. Hay que aprender a escucharlo con contexto.»
              </p>

              <div className="flex items-center justify-between gap-3 pt-4">
                <GhostButton onClick={() => setScreen('map')}>Volver a la ruta</GhostButton>
                <PrimaryButton onClick={resetAll} icon={RotateCcw}>Empezar de nuevo</PrimaryButton>
              </div>
            </div>
          </div>
        </div>
      )}

    </div>
  );
}

ReactDOM.createRoot(document.getElementById('root')).render(<App />);
</script>
</body>
</html>
