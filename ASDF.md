
<h3>Log en bash</h3><div class="box py-3 contents" id="yui_3_17_2_1_1698832849537_50"><div class="no-overflow" id="yui_3_17_2_1_1698832849537_49"><span class="filter_mathjaxloader_equation" id="yui_3_17_2_1_1698832849537_48"><p>Dependiendo de la tarea que estés realizando con tu script puede ser 
recomendable, incluso obligatorio, dejar registro. De esta forma tendrás
 un registro o log, de todo lo que ha ido sucediendo. No solo de los 
errores que se puedan producir en tu script, que también, si no de los 
distintos pasos que se dan.</p>



<p>La cuestión es que tu no puedes estar viendo continuamente lo que hacen tus scripts. Es mas, tu haces tus scripts para </p><p>desentenderte
 y automatizar tareas, con lo que no tiene sentido que estés viendo que 
sucede con cada una de ellas. Por supuesto que no te puedes desenteder 
de las tareas, y para eso es para lo que utilizas, precisamente el </p><p>log en Bash; para dejar constancia de todo lo que tu script ha realizado.</p>



<p style=":e class=;"><a href="https://www.atareao.es/wp-content/uploads/2019/08/logging.jpg" style=":ss=;"></a></p><p style=":rc=;">



<span style=":id=;"></span>



</p><h2 style=":=;">Log en Bash</h2>



<h3 style=":=;">¿Que es eso del log?</h3>



<p>Unlog o registro, no es mas que un archivo, 
normalmente, o una base de datos, donde se escribe de forma secuencial 
todos los eventos, o las acciones que se realizan, por un determinado 
proceso. En este caso, en se trataría de registrar en un archivo todos 
esos acontecimientos que genera tu script, de forma que aunque tu no 
estés viendo en tiempo real lo que está sucediendo, si que puedes ver, a
 posteriori lo que pasó.</p>



<p>¿Que te puede interesar guardar en el registro? Cada vez que se 
accede al registro o se intenta acceder, anomalías respecto al 
funcionamiento normal del sistema, alertas, información sobre la 
actividad o errores tanto de hardware como de software.</p>



<p>Para conocer un poco mas sobre el </p><p>log, puedes ver todo lo que sucede en tu sistema. Para ello, tienes que utilizar la herramienta </p><p>tail, conforme te recomiendo en el capítulo sobre <a href="https://www.atareao.es/tutorial/terminal/procesar-texto-con-head-tail-cat-split/" style=":f=;">procesar texto</a> del tutorial sobre <a href="https://www.atareao.es/tutorial/terminal/procesar-texto-con-head-tail-cat-split/" style=":f=;">el terminal</a>.</p>



<p>Así, abre un terminal y ejecuta la siguiente instrucción,</p>



<p>tail -200f /var/log/syslog



</p><p>Esto te mostrará las últimas 200 líneas del archivo </p><p>/var/log/syslog,
 y además te seguirámostrando el resto de entradas que se produzcan en 
el registro, conforme se vayan produciendo.</p>



<p>Ahora abre otro terminal y ejecuta </p><p>logger <a class="autolink" title="prueba" href="https://aulavirtual36.educa.madrid.org/ies.leonardodavinci.madrid/mod/webexactivity/view.php?id=58562">prueba</a>. Verás que inmediatamente aparece una nueva entrada en el archivo </p><p>/var/log/syslog con el texto </p><p><a class="autolink" title="prueba" href="https://aulavirtual36.educa.madrid.org/ies.leonardodavinci.madrid/mod/webexactivity/view.php?id=58562">prueba</a>.</p>



<h3 style=":=;">syslog</h3>



<p>¿Que es </p><p>syslog? Por </p><p>syslog se entiente tanto el protocolo como la aplicación que envía el mensanje de registro.</p>



<p>Un mensaje de syslog está compuesto de tres campos, la </p><p>prioridad, la </p><p>cabecera, y el </p><p>texto.</p>



<p>La prioridad, informa del recurso que ha generado el mensaje y la 
severidad o importancia del mensaje. Los códigos de recurso son los 
siguientes,</p>





Número | Keyword | Descripción
-- | -- | --
0 | kern | Mensajes del kernel
1 | user | Mensajes del nivel de usuario
2 | mail | Sistema de correo
3 | daemon | Demonios de sistema
4 | auth | Seguridad/Autorización
5 | syslog | Mensajes generados internamente por syslogd
6 | lpr | Subsistema de impresión
7 | news | Subsistema de noticias sobre la red
8 | uucp | Subsistema UUCP
9 | clock | Demonio de reloj
10 | authpriv | Seguridad/Autorización
11 | ftp | Demonio de FTP
12 | – | Subsistema de NTP
13 | – | Inspección del registro
14 | – | Alerta sobre el registro
15 | cron | Demonio de reloj
16 | local0 | Uso local 0
17 | local1 | Uso local 1
18 | local2 | Uso local 2
19 | local3 | Uso local 3
20 | local4 | Uso local 4
21 | local5 | Uso local 5
22 | local6 | Uso local 6
23 | local7 | Uso local 7





<p>En cuanto a la cabecera, ahí se indica tanto el tiempo como el equipo que emite el mensaje.</p>



<p>Por último en el mensaje se refleja el propio texto del mismo. En 
este texto se incluye, o se debe incluir, información sobre el proceso 
responsable del mensaje.</p>



<p>Se trata de que cada uno de estos mensajes respondas a las preguntas de </p><p>que, </p><p>quien, </p><p>cuando, </p><p>como y </p><p>porque. O al menos, que responda la mayor parte de estas preguntas.</p>



<h3 style=":=;">¿Como trabajar con el log en Bash? La utilidad logger</h3>



<p>Para trabajar con el log en Bash tienes una herramienta llamada </p><p>logger. Esta </p><p>herramienta o utilidad, te permite insertar mensajes en el </p><p>log del sistema, genera mensajes de </p><p>syslog. La forma mas sencilla de generar un mensaje en </p><p>syslog, es conforme has hecho anteriormente,</p>



<p>logger "&lt;mensaje&gt;"



</p><p>Como te he indicado anteriormente es posible definir tanto el recurso
 que ha generado el mensaje como la severidad del mismo. Para poder 
establecer recurso y severidad con la utilidad </p><p>logger, tienes que hacerlo de la siguiente forma,</p>



<p>logger -p &lt;recurso&gt;.&lt;severidad&gt; "&lt;mensaje&gt;"



</p><p>Por ejemplo,</p>



<p>logger -p local0.info "Mensaje de información"



</p><p>Si lo haces así, y todavía tienes en funcionamiento </p><p>tail -200f /var/log/syslog, verás que, por supuesto, aparece ese mensaje en el archivo.</p>



<h4 style=":=;">Etiquetas</h4>



<p>También es posible etiquetar el mensaje. ¿para que quieres etiquetar 
el mensaje?. En esa etiqueta puedes establecer el script que ha lanzado 
ese mensaje. De esta forma, te resultará mucho mas sencillo encontrar un
 mensaje en </p><p>syslog buscando simplemente por el nombre del script.</p>



<p>Por ejemplo, puedes completar el mensaje de log anterior utilizando la etiqueta conforme ves a continuación,</p>



<p>logger -p local0.info -t mi_script "Mensaje de información"



</p><p>Así como la información relativa al recurso o a la severidad no la ves directamente en </p><p>/var/log/syslog, la etiqueta si que la ves, quedando un mensaje como el que te muestro a continuación,</p>



<p>Jul 30 11:22:40 xps13 mi_script: Mensaje de información



</p><h4 style=":=;">PID</h4>



<p>Otra opción interesante que también puedes incluir en el </p><p>log
 es el PID del proceso. Aquí tienes varias opciones, no solo es posible 
que muestre el ID del proceso, sino que también puedes mostrar el ID del
 proceso padre. Así, en el primer caso, puedes modificar el ejemplo 
anterior para incluir el identificador del proceso, como sigue,</p>



<p>logger -p local0.info -it mi_script "Mensaje de información"



</p><p>Esto se mostrará en el </p><p>logging como ves a continuación,</p>



<p>Jul 30 12:01:38 xps13 mi_script[3632]: Mensaje de información



</p><p>Donde como ves el ID del proceso aparece entre corchetes. Otra opción que te dará el mismo resultado es,</p>



<p>logger -p local0.info --id -t mi_script "Mensaje de información"



</p><p>También es posible indicar un número, que en este caso no sería el 
índice del proceso. Por ejemplo, sería algo como lo que puedes ver a 
continuación,</p>



<p>logger -p local0.info --id=123 -t mi_script "Mensaje de información"



</p><p>En el caso de que lo que quieras es que se muestre el ID del proceso padre, es decir, el PPID, tienes que utilizar la opción </p><p>--id=<span class="nolink"><span class="MathJax_Preview" style="color: inherit;"></span><span class="MathJax" id="MathJax-Element-1-Frame" tabindex="0" style="position: relative;" data-mathml="&lt;math xmlns=&quot;http://www.w3.org/1998/Math/MathML&quot;&gt;&lt;mo&gt;.&lt;/mo&gt;&lt;mi&gt;E&lt;/mi&gt;&lt;mi&gt;s&lt;/mi&gt;&lt;mi&gt;t&lt;/mi&gt;&lt;mi&gt;o&lt;/mi&gt;&lt;mo&gt;,&lt;/mo&gt;&lt;mi&gt;t&lt;/mi&gt;&lt;mi&gt;r&lt;/mi&gt;&lt;mi&gt;a&lt;/mi&gt;&lt;mi&gt;d&lt;/mi&gt;&lt;mi&gt;u&lt;/mi&gt;&lt;mi&gt;c&lt;/mi&gt;&lt;mi&gt;i&lt;/mi&gt;&lt;mi&gt;d&lt;/mi&gt;&lt;mi&gt;o&lt;/mi&gt;&lt;mi&gt;a&lt;/mi&gt;&lt;mi&gt;l&lt;/mi&gt;&lt;mi&gt;e&lt;/mi&gt;&lt;mi&gt;j&lt;/mi&gt;&lt;mi&gt;e&lt;/mi&gt;&lt;mi&gt;m&lt;/mi&gt;&lt;mi&gt;p&lt;/mi&gt;&lt;mi&gt;l&lt;/mi&gt;&lt;mi&gt;o&lt;/mi&gt;&lt;mi&gt;q&lt;/mi&gt;&lt;mi&gt;u&lt;/mi&gt;&lt;mi&gt;e&lt;/mi&gt;&lt;mi&gt;e&lt;/mi&gt;&lt;mi&gt;s&lt;/mi&gt;&lt;mi&gt;t&lt;/mi&gt;&lt;mi&gt;a&lt;/mi&gt;&lt;mi&gt;m&lt;/mi&gt;&lt;mi&gt;o&lt;/mi&gt;&lt;mi&gt;s&lt;/mi&gt;&lt;mi&gt;e&lt;/mi&gt;&lt;mi&gt;m&lt;/mi&gt;&lt;mi&gt;p&lt;/mi&gt;&lt;mi&gt;l&lt;/mi&gt;&lt;mi&gt;e&lt;/mi&gt;&lt;mi&gt;a&lt;/mi&gt;&lt;mi&gt;n&lt;/mi&gt;&lt;mi&gt;d&lt;/mi&gt;&lt;mi&gt;o&lt;/mi&gt;&lt;mi&gt;s&lt;/mi&gt;&lt;mi&gt;e&lt;/mi&gt;&lt;mi&gt;r&lt;/mi&gt;&lt;mrow class=&quot;MJX-TeXAtom-ORD&quot;&gt;&lt;mo&gt;&amp;#xED;&lt;/mo&gt;&lt;/mrow&gt;&lt;mi&gt;a&lt;/mi&gt;&lt;mi&gt;a&lt;/mi&gt;&lt;mi&gt;l&lt;/mi&gt;&lt;mi&gt;g&lt;/mi&gt;&lt;mi&gt;o&lt;/mi&gt;&lt;mi&gt;c&lt;/mi&gt;&lt;mi&gt;o&lt;/mi&gt;&lt;mi&gt;m&lt;/mi&gt;&lt;mi&gt;o&lt;/mi&gt;&lt;mi&gt;l&lt;/mi&gt;&lt;mi&gt;o&lt;/mi&gt;&lt;mi&gt;q&lt;/mi&gt;&lt;mi&gt;u&lt;/mi&gt;&lt;mi&gt;e&lt;/mi&gt;&lt;mi&gt;p&lt;/mi&gt;&lt;mi&gt;u&lt;/mi&gt;&lt;mi&gt;e&lt;/mi&gt;&lt;mi&gt;d&lt;/mi&gt;&lt;mi&gt;e&lt;/mi&gt;&lt;mi&gt;s&lt;/mi&gt;&lt;mi&gt;v&lt;/mi&gt;&lt;mi&gt;e&lt;/mi&gt;&lt;mi&gt;r&lt;/mi&gt;&lt;mi&gt;a&lt;/mi&gt;&lt;mi&gt;c&lt;/mi&gt;&lt;mi&gt;o&lt;/mi&gt;&lt;mi&gt;n&lt;/mi&gt;&lt;mi&gt;t&lt;/mi&gt;&lt;mi&gt;i&lt;/mi&gt;&lt;mi&gt;n&lt;/mi&gt;&lt;mi&gt;u&lt;/mi&gt;&lt;mi&gt;a&lt;/mi&gt;&lt;mi&gt;c&lt;/mi&gt;&lt;mi&gt;i&lt;/mi&gt;&lt;mrow class=&quot;MJX-TeXAtom-ORD&quot;&gt;&lt;mo&gt;&amp;#xF3;&lt;/mo&gt;&lt;/mrow&gt;&lt;mi&gt;n&lt;/mi&gt;&lt;mo&gt;,&lt;/mo&gt;&lt;mi&gt;l&lt;/mi&gt;&lt;mi&gt;o&lt;/mi&gt;&lt;mi&gt;g&lt;/mi&gt;&lt;mi&gt;g&lt;/mi&gt;&lt;mi&gt;e&lt;/mi&gt;&lt;mi&gt;r&lt;/mi&gt;&lt;mo&gt;&amp;#x2212;&lt;/mo&gt;&lt;mi&gt;p&lt;/mi&gt;&lt;mi&gt;l&lt;/mi&gt;&lt;mi&gt;o&lt;/mi&gt;&lt;mi&gt;c&lt;/mi&gt;&lt;mi&gt;a&lt;/mi&gt;&lt;mi&gt;l&lt;/mi&gt;&lt;mn&gt;0.&lt;/mn&gt;&lt;mi&gt;i&lt;/mi&gt;&lt;mi&gt;n&lt;/mi&gt;&lt;mi&gt;f&lt;/mi&gt;&lt;mi&gt;o&lt;/mi&gt;&lt;mo&gt;&amp;#x2212;&lt;/mo&gt;&lt;mo&gt;&amp;#x2212;&lt;/mo&gt;&lt;mi&gt;i&lt;/mi&gt;&lt;mi&gt;d&lt;/mi&gt;&lt;mo&gt;=&lt;/mo&gt;&lt;/math&gt;" role="presentation"><nobr aria-hidden="true"><span class="math" id="MathJax-Span-1" style="width: 67.263em; display: inline-block;"><span style="display: inline-block; position: relative; width: 54.211em; height: 0px; font-size: 124%;"><span style="position: absolute; clip: rect(1.44em, 1054.16em, 2.781em, -1000em); top: -2.408em; left: 0em;"><span class="mrow" id="MathJax-Span-2"><span class="mo" id="MathJax-Span-3" style="font-family: MathJax_Main;">.</span><span class="mi" id="MathJax-Span-4" style="font-family: MathJax_Math; font-style: italic; padding-left: 0.167em;">E<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.026em;"></span></span><span class="mi" id="MathJax-Span-5" style="font-family: MathJax_Math; font-style: italic;">s</span><span class="mi" id="MathJax-Span-6" style="font-family: MathJax_Math; font-style: italic;">t</span><span class="mi" id="MathJax-Span-7" style="font-family: MathJax_Math; font-style: italic;">o</span><span class="mo" id="MathJax-Span-8" style="font-family: MathJax_Main;">,</span><span class="mi" id="MathJax-Span-9" style="font-family: MathJax_Math; font-style: italic; padding-left: 0.167em;">t</span><span class="mi" id="MathJax-Span-10" style="font-family: MathJax_Math; font-style: italic;">r</span><span class="mi" id="MathJax-Span-11" style="font-family: MathJax_Math; font-style: italic;">a</span><span class="mi" id="MathJax-Span-12" style="font-family: MathJax_Math; font-style: italic;">d<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span class="mi" id="MathJax-Span-13" style="font-family: MathJax_Math; font-style: italic;">u</span><span class="mi" id="MathJax-Span-14" style="font-family: MathJax_Math; font-style: italic;">c</span><span class="mi" id="MathJax-Span-15" style="font-family: MathJax_Math; font-style: italic;">i</span><span class="mi" id="MathJax-Span-16" style="font-family: MathJax_Math; font-style: italic;">d<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span class="mi" id="MathJax-Span-17" style="font-family: MathJax_Math; font-style: italic;">o</span><span class="mi" id="MathJax-Span-18" style="font-family: MathJax_Math; font-style: italic;">a</span><span class="mi" id="MathJax-Span-19" style="font-family: MathJax_Math; font-style: italic;">l</span><span class="mi" id="MathJax-Span-20" style="font-family: MathJax_Math; font-style: italic;">e</span><span class="mi" id="MathJax-Span-21" style="font-family: MathJax_Math; font-style: italic;">j</span><span class="mi" id="MathJax-Span-22" style="font-family: MathJax_Math; font-style: italic;">e</span><span class="mi" id="MathJax-Span-23" style="font-family: MathJax_Math; font-style: italic;">m</span><span class="mi" id="MathJax-Span-24" style="font-family: MathJax_Math; font-style: italic;">p</span><span class="mi" id="MathJax-Span-25" style="font-family: MathJax_Math; font-style: italic;">l</span><span class="mi" id="MathJax-Span-26" style="font-family: MathJax_Math; font-style: italic;">o</span><span class="mi" id="MathJax-Span-27" style="font-family: MathJax_Math; font-style: italic;">q<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.014em;"></span></span><span class="mi" id="MathJax-Span-28" style="font-family: MathJax_Math; font-style: italic;">u</span><span class="mi" id="MathJax-Span-29" style="font-family: MathJax_Math; font-style: italic;">e</span><span class="mi" id="MathJax-Span-30" style="font-family: MathJax_Math; font-style: italic;">e</span><span class="mi" id="MathJax-Span-31" style="font-family: MathJax_Math; font-style: italic;">s</span><span class="mi" id="MathJax-Span-32" style="font-family: MathJax_Math; font-style: italic;">t</span><span class="mi" id="MathJax-Span-33" style="font-family: MathJax_Math; font-style: italic;">a</span><span class="mi" id="MathJax-Span-34" style="font-family: MathJax_Math; font-style: italic;">m</span><span class="mi" id="MathJax-Span-35" style="font-family: MathJax_Math; font-style: italic;">o</span><span class="mi" id="MathJax-Span-36" style="font-family: MathJax_Math; font-style: italic;">s</span><span class="mi" id="MathJax-Span-37" style="font-family: MathJax_Math; font-style: italic;">e</span><span class="mi" id="MathJax-Span-38" style="font-family: MathJax_Math; font-style: italic;">m</span><span class="mi" id="MathJax-Span-39" style="font-family: MathJax_Math; font-style: italic;">p</span><span class="mi" id="MathJax-Span-40" style="font-family: MathJax_Math; font-style: italic;">l</span><span class="mi" id="MathJax-Span-41" style="font-family: MathJax_Math; font-style: italic;">e</span><span class="mi" id="MathJax-Span-42" style="font-family: MathJax_Math; font-style: italic;">a</span><span class="mi" id="MathJax-Span-43" style="font-family: MathJax_Math; font-style: italic;">n</span><span class="mi" id="MathJax-Span-44" style="font-family: MathJax_Math; font-style: italic;">d<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span class="mi" id="MathJax-Span-45" style="font-family: MathJax_Math; font-style: italic;">o</span><span class="mi" id="MathJax-Span-46" style="font-family: MathJax_Math; font-style: italic;">s</span><span class="mi" id="MathJax-Span-47" style="font-family: MathJax_Math; font-style: italic;">e</span><span class="mi" id="MathJax-Span-48" style="font-family: MathJax_Math; font-style: italic;">r</span><span class="texatom" id="MathJax-Span-49"><span class="mrow" id="MathJax-Span-50"><span class="mo" id="MathJax-Span-51"><span style="font-family: STIXGeneral, &quot;Arial Unicode MS&quot;, serif; font-size: 81%; font-style: normal; font-weight: normal;">í</span></span></span></span><span class="mi" id="MathJax-Span-52" style="font-family: MathJax_Math; font-style: italic;">a</span><span class="mi" id="MathJax-Span-53" style="font-family: MathJax_Math; font-style: italic;">a</span><span class="mi" id="MathJax-Span-54" style="font-family: MathJax_Math; font-style: italic;">l</span><span class="mi" id="MathJax-Span-55" style="font-family: MathJax_Math; font-style: italic;">g<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span class="mi" id="MathJax-Span-56" style="font-family: MathJax_Math; font-style: italic;">o</span><span class="mi" id="MathJax-Span-57" style="font-family: MathJax_Math; font-style: italic;">c</span><span class="mi" id="MathJax-Span-58" style="font-family: MathJax_Math; font-style: italic;">o</span><span class="mi" id="MathJax-Span-59" style="font-family: MathJax_Math; font-style: italic;">m</span><span class="mi" id="MathJax-Span-60" style="font-family: MathJax_Math; font-style: italic;">o</span><span class="mi" id="MathJax-Span-61" style="font-family: MathJax_Math; font-style: italic;">l</span><span class="mi" id="MathJax-Span-62" style="font-family: MathJax_Math; font-style: italic;">o</span><span class="mi" id="MathJax-Span-63" style="font-family: MathJax_Math; font-style: italic;">q<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.014em;"></span></span><span class="mi" id="MathJax-Span-64" style="font-family: MathJax_Math; font-style: italic;">u</span><span class="mi" id="MathJax-Span-65" style="font-family: MathJax_Math; font-style: italic;">e</span><span class="mi" id="MathJax-Span-66" style="font-family: MathJax_Math; font-style: italic;">p</span><span class="mi" id="MathJax-Span-67" style="font-family: MathJax_Math; font-style: italic;">u</span><span class="mi" id="MathJax-Span-68" style="font-family: MathJax_Math; font-style: italic;">e</span><span class="mi" id="MathJax-Span-69" style="font-family: MathJax_Math; font-style: italic;">d<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span class="mi" id="MathJax-Span-70" style="font-family: MathJax_Math; font-style: italic;">e</span><span class="mi" id="MathJax-Span-71" style="font-family: MathJax_Math; font-style: italic;">s</span><span class="mi" id="MathJax-Span-72" style="font-family: MathJax_Math; font-style: italic;">v</span><span class="mi" id="MathJax-Span-73" style="font-family: MathJax_Math; font-style: italic;">e</span><span class="mi" id="MathJax-Span-74" style="font-family: MathJax_Math; font-style: italic;">r</span><span class="mi" id="MathJax-Span-75" style="font-family: MathJax_Math; font-style: italic;">a</span><span class="mi" id="MathJax-Span-76" style="font-family: MathJax_Math; font-style: italic;">c</span><span class="mi" id="MathJax-Span-77" style="font-family: MathJax_Math; font-style: italic;">o</span><span class="mi" id="MathJax-Span-78" style="font-family: MathJax_Math; font-style: italic;">n</span><span class="mi" id="MathJax-Span-79" style="font-family: MathJax_Math; font-style: italic;">t</span><span class="mi" id="MathJax-Span-80" style="font-family: MathJax_Math; font-style: italic;">i</span><span class="mi" id="MathJax-Span-81" style="font-family: MathJax_Math; font-style: italic;">n</span><span class="mi" id="MathJax-Span-82" style="font-family: MathJax_Math; font-style: italic;">u</span><span class="mi" id="MathJax-Span-83" style="font-family: MathJax_Math; font-style: italic;">a</span><span class="mi" id="MathJax-Span-84" style="font-family: MathJax_Math; font-style: italic;">c</span><span class="mi" id="MathJax-Span-85" style="font-family: MathJax_Math; font-style: italic;">i</span><span class="texatom" id="MathJax-Span-86"><span class="mrow" id="MathJax-Span-87"><span class="mo" id="MathJax-Span-88"><span style="font-family: STIXGeneral, &quot;Arial Unicode MS&quot;, serif; font-size: 81%; font-style: normal; font-weight: normal;">ó</span></span></span></span><span class="mi" id="MathJax-Span-89" style="font-family: MathJax_Math; font-style: italic;">n</span><span class="mo" id="MathJax-Span-90" style="font-family: MathJax_Main;">,</span><span class="mi" id="MathJax-Span-91" style="font-family: MathJax_Math; font-style: italic; padding-left: 0.167em;">l</span><span class="mi" id="MathJax-Span-92" style="font-family: MathJax_Math; font-style: italic;">o</span><span class="mi" id="MathJax-Span-93" style="font-family: MathJax_Math; font-style: italic;">g<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span class="mi" id="MathJax-Span-94" style="font-family: MathJax_Math; font-style: italic;">g<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span class="mi" id="MathJax-Span-95" style="font-family: MathJax_Math; font-style: italic;">e</span><span class="mi" id="MathJax-Span-96" style="font-family: MathJax_Math; font-style: italic;">r</span><span class="mo" id="MathJax-Span-97" style="font-family: MathJax_Main; padding-left: 0.222em;">−</span><span class="mi" id="MathJax-Span-98" style="font-family: MathJax_Math; font-style: italic; padding-left: 0.222em;">p</span><span class="mi" id="MathJax-Span-99" style="font-family: MathJax_Math; font-style: italic;">l</span><span class="mi" id="MathJax-Span-100" style="font-family: MathJax_Math; font-style: italic;">o</span><span class="mi" id="MathJax-Span-101" style="font-family: MathJax_Math; font-style: italic;">c</span><span class="mi" id="MathJax-Span-102" style="font-family: MathJax_Math; font-style: italic;">a</span><span class="mi" id="MathJax-Span-103" style="font-family: MathJax_Math; font-style: italic;">l</span><span class="mn" id="MathJax-Span-104" style="font-family: MathJax_Main;">0.</span><span class="mi" id="MathJax-Span-105" style="font-family: MathJax_Math; font-style: italic;">i</span><span class="mi" id="MathJax-Span-106" style="font-family: MathJax_Math; font-style: italic;">n</span><span class="mi" id="MathJax-Span-107" style="font-family: MathJax_Math; font-style: italic;">f<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.06em;"></span></span><span class="mi" id="MathJax-Span-108" style="font-family: MathJax_Math; font-style: italic;">o</span><span class="mo" id="MathJax-Span-109" style="font-family: MathJax_Main; padding-left: 0.222em;">−</span><span class="mo" id="MathJax-Span-110" style="font-family: MathJax_Main; padding-left: 0.222em;">−</span><span class="mi" id="MathJax-Span-111" style="font-family: MathJax_Math; font-style: italic;">i</span><span class="mi" id="MathJax-Span-112" style="font-family: MathJax_Math; font-style: italic;">d<span style="display: inline-block; overflow: hidden; height: 1px; width: 0.003em;"></span></span><span class="mo" id="MathJax-Span-113" style="font-family: MathJax_Main; padding-left: 0.278em;">=</span></span><span style="display: inline-block; width: 0px; height: 2.408em;"></span></span></span><span style="display: inline-block; overflow: hidden; vertical-align: -0.324em; border-left: 0px solid; width: 0px; height: 1.385em;"></span></span></nobr></span></span></p></span></div></div><span class="filter_mathjaxloader_equation" id="yui_3_17_2_1_1698832849537_48"><p><span class="nolink"></span> -t mi_script "Mensaje de información"



</p><h4 style=":=;">Incluir el contenido de un archivo</h4>



<p>Otra opción que a lo mejor te puede resultar interesante es la de 
incluir el contenido de un archivo. En este caso no podrías añadir un 
mensaje, sino que solo podrías incluir ese contenido, pero como te digo,
 es una opción a tener en cuenta.</p>



<p>De nuevo adecuando el ejemplo que has estado siguiendo hasta el momento quedaría como puedes ver a continuación,</p>



<p>logger -p local0.info -it mi_script -f archivo.txt



</p><h3 style=":=;">Ver y consultar logs</h3>



<p>Con esto ya tienes una visión detallada de como puedes generar logs 
en Bash. Sin embargo, tan importante es generar los logs, como 
posteriormente consultarlos. Desde luego si solo te dedicas a crear y 
rellenar logs poco sentido tiene.</p>



<p>Así, para consultar logs, durante este episodio del tutorial te he comentado una opción que es utilizando la herramienta </p><p>tail, pero desde luego, no es la única. También tienes la opción de utilizar </p><p>less. Estas dos son para el terminal.</p>



<p>En el caso de que quieras revisar logs con alguna aplicación gráfica te indicaré dos opciones, </p><p>GNOME Logs y </p><p>Log File Viewer. Cada una de estas dos aplicaciones tiene sus ventajas e inconvenientes.</p>



<p>De cualquier forma, para esta tarea en particular, de revisar logs, sin dudas prefiero recurrir a </p><p>less, del cual tienes un extenso artículo titulado <a href="https://www.atareao.es/como/menos-es-mas-con-less/" style=":f=;">menos es mas con less</a> y que te recomiendo encarecidamente que leas.</p>



<p>En el caso de quieras seguir la evolución del log, tal y como has 
visto en este capítulo del tutorial, la solución sería recurrir a </p><p>tail -f.</p>



<p id="yui_3_17_2_1_1698832849537_51">Tanto tail como less son mis dos opciones recomendadas, sin lugar a dudas.</p></span>Log en bash

Dependiendo de la tarea que estés realizando con tu script puede ser recomendable, incluso obligatorio, dejar registro. De esta forma tendrás un registro o log, de todo lo que ha ido sucediendo. No solo de los errores que se puedan producir en tu script, que también, si no de los distintos pasos que se dan.

La cuestión es que tu no puedes estar viendo continuamente lo que hacen tus scripts. Es mas, tu haces tus scripts para

desentenderte y automatizar tareas, con lo que no tiene sentido que estés viendo que sucede con cada una de ellas. Por supuesto que no te puedes desenteder de las tareas, y para eso es para lo que utilizas, precisamente el

log en Bash; para dejar constancia de todo lo que tu script ha realizado.

Log en Bash
¿Que es eso del log?

Unlog o registro, no es mas que un archivo, normalmente, o una base de datos, donde se escribe de forma secuencial todos los eventos, o las acciones que se realizan, por un determinado proceso. En este caso, en se trataría de registrar en un archivo todos esos acontecimientos que genera tu script, de forma que aunque tu no estés viendo en tiempo real lo que está sucediendo, si que puedes ver, a posteriori lo que pasó.

¿Que te puede interesar guardar en el registro? Cada vez que se accede al registro o se intenta acceder, anomalías respecto al funcionamiento normal del sistema, alertas, información sobre la actividad o errores tanto de hardware como de software.

Para conocer un poco mas sobre el

log, puedes ver todo lo que sucede en tu sistema. Para ello, tienes que utilizar la herramienta

tail, conforme te recomiendo en el capítulo sobre [procesar texto](https://www.atareao.es/tutorial/terminal/procesar-texto-con-head-tail-cat-split/) del tutorial sobre [el terminal](https://www.atareao.es/tutorial/terminal/procesar-texto-con-head-tail-cat-split/).

Así, abre un terminal y ejecuta la siguiente instrucción,

tail -200f /var/log/syslog

Esto te mostrará las últimas 200 líneas del archivo

/var/log/syslog, y además te seguirámostrando el resto de entradas que se produzcan en el registro, conforme se vayan produciendo.

Ahora abre otro terminal y ejecuta

logger [prueba](https://aulavirtual36.educa.madrid.org/ies.leonardodavinci.madrid/mod/webexactivity/view.php?id=58562). Verás que inmediatamente aparece una nueva entrada en el archivo

/var/log/syslog con el texto

[prueba](https://aulavirtual36.educa.madrid.org/ies.leonardodavinci.madrid/mod/webexactivity/view.php?id=58562).
syslog

¿Que es

syslog? Por

syslog se entiente tanto el protocolo como la aplicación que envía el mensanje de registro.

Un mensaje de syslog está compuesto de tres campos, la

prioridad, la

cabecera, y el

texto.

La prioridad, informa del recurso que ha generado el mensaje y la severidad o importancia del mensaje. Los códigos de recurso son los siguientes,
Número	Keyword	Descripción
0	kern	Mensajes del kernel
1	user	Mensajes del nivel de usuario
2	mail	Sistema de correo
3	daemon	Demonios de sistema
4	auth	Seguridad/Autorización
5	syslog	Mensajes generados internamente por syslogd
6	lpr	Subsistema de impresión
7	news	Subsistema de noticias sobre la red
8	uucp	Subsistema UUCP
9	clock	Demonio de reloj
10	authpriv	Seguridad/Autorización
11	ftp	Demonio de FTP
12	–	Subsistema de NTP
13	–	Inspección del registro
14	–	Alerta sobre el registro
15	cron	Demonio de reloj
16	local0	Uso local 0
17	local1	Uso local 1
18	local2	Uso local 2
19	local3	Uso local 3
20	local4	Uso local 4
21	local5	Uso local 5
22	local6	Uso local 6
23	local7	Uso local 7

Por otro lado los códigos de severidad son los siguientes,
Código	Severidad	Keyword	Descripción
0	Emergency	emerg	Emergencia: el sistema está inutilizable
1	Alert	alert	Alerta: se debe actuar inmediatamente
2	Critical	crit	Crítico: condiciones críticas
3	Error	err	Error: condiciones de error
4	Warning	warning	Peligro: condiciones de peligro
5	Notice	notice	Aviso: normal, pero condiciones notables
6	Info	info	Información: mensajes informativos
7	Debug	debug	Depuración: mensajes de bajo nivel

En cuanto a la cabecera, ahí se indica tanto el tiempo como el equipo que emite el mensaje.

Por último en el mensaje se refleja el propio texto del mismo. En este texto se incluye, o se debe incluir, información sobre el proceso responsable del mensaje.

Se trata de que cada uno de estos mensajes respondas a las preguntas de

que,

quien,

cuando,

como y

porque. O al menos, que responda la mayor parte de estas preguntas.
¿Como trabajar con el log en Bash? La utilidad logger

Para trabajar con el log en Bash tienes una herramienta llamada

logger. Esta

herramienta o utilidad, te permite insertar mensajes en el

log del sistema, genera mensajes de

syslog. La forma mas sencilla de generar un mensaje en

syslog, es conforme has hecho anteriormente,

logger "<mensaje>"

Como te he indicado anteriormente es posible definir tanto el recurso que ha generado el mensaje como la severidad del mismo. Para poder establecer recurso y severidad con la utilidad

logger, tienes que hacerlo de la siguiente forma,

logger -p <recurso>.<severidad> "<mensaje>"

Por ejemplo,

logger -p local0.info "Mensaje de información"

Si lo haces así, y todavía tienes en funcionamiento

tail -200f /var/log/syslog, verás que, por supuesto, aparece ese mensaje en el archivo.
Etiquetas

También es posible etiquetar el mensaje. ¿para que quieres etiquetar el mensaje?. En esa etiqueta puedes establecer el script que ha lanzado ese mensaje. De esta forma, te resultará mucho mas sencillo encontrar un mensaje en

syslog buscando simplemente por el nombre del script.

Por ejemplo, puedes completar el mensaje de log anterior utilizando la etiqueta conforme ves a continuación,

logger -p local0.info -t mi_script "Mensaje de información"

Así como la información relativa al recurso o a la severidad no la ves directamente en

/var/log/syslog, la etiqueta si que la ves, quedando un mensaje como el que te muestro a continuación,

Jul 30 11:22:40 xps13 mi_script: Mensaje de información
PID

Otra opción interesante que también puedes incluir en el

log es el PID del proceso. Aquí tienes varias opciones, no solo es posible que muestre el ID del proceso, sino que también puedes mostrar el ID del proceso padre. Así, en el primer caso, puedes modificar el ejemplo anterior para incluir el identificador del proceso, como sigue,

logger -p local0.info -it mi_script "Mensaje de información"

Esto se mostrará en el

logging como ves a continuación,

Jul 30 12:01:38 xps13 mi_script[3632]: Mensaje de información

Donde como ves el ID del proceso aparece entre corchetes. Otra opción que te dará el mismo resultado es,

logger -p local0.info --id -t mi_script "Mensaje de información"

También es posible indicar un número, que en este caso no sería el índice del proceso. Por ejemplo, sería algo como lo que puedes ver a continuación,

logger -p local0.info --id=123 -t mi_script "Mensaje de información"

En el caso de que lo que quieras es que se muestre el ID del proceso padre, es decir, el PPID, tienes que utilizar la opción

--id=.Esto,traducidoalejemploqueestamosempleandoseríaalgocomoloquepuedesveracontinuación,logger−plocal0.info−−id=

-t mi_script "Mensaje de información"
Incluir el contenido de un archivo

Otra opción que a lo mejor te puede resultar interesante es la de incluir el contenido de un archivo. En este caso no podrías añadir un mensaje, sino que solo podrías incluir ese contenido, pero como te digo, es una opción a tener en cuenta.

De nuevo adecuando el ejemplo que has estado siguiendo hasta el momento quedaría como puedes ver a continuación,

logger -p local0.info -it mi_script -f archivo.txt
Ver y consultar logs

Con esto ya tienes una visión detallada de como puedes generar logs en Bash. Sin embargo, tan importante es generar los logs, como posteriormente consultarlos. Desde luego si solo te dedicas a crear y rellenar logs poco sentido tiene.

Así, para consultar logs, durante este episodio del tutorial te he comentado una opción que es utilizando la herramienta

tail, pero desde luego, no es la única. También tienes la opción de utilizar

less. Estas dos son para el terminal.

En el caso de que quieras revisar logs con alguna aplicación gráfica te indicaré dos opciones,

GNOME Logs y

Log File Viewer. Cada una de estas dos aplicaciones tiene sus ventajas e inconvenientes.

De cualquier forma, para esta tarea en particular, de revisar logs, sin dudas prefiero recurrir a

less, del cual tienes un extenso artículo titulado [menos es mas con less](https://www.atareao.es/como/menos-es-mas-con-less/) y que te recomiendo encarecidamente que leas.

En el caso de quieras seguir la evolución del log, tal y como has visto en este capítulo del tutorial, la solución sería recurrir a

tail -f.

Tanto tail como less son mis dos opciones recomendadas, sin lugar a dudas.
