# Revisión de Nómina — Auditoría KACTUS

Herramienta de auditoría de nómina y seguridad social para entidades públicas del
orden territorial en Colombia. Lee la prenómina producida por el sistema KACTUS y
reconstruye el cálculo normativo para contrastarlo servidor por servidor.

**Aplicación:** https://lelioacero315-ui.github.io/nomina-auditoria/

## Qué verifica

- **Seguridad social** — IBC conforme al Prototipo 101 y al artículo 1 del Decreto
  1158 de 1994, con tope de 25 SMLMV, piso prorrateado según los días cotizados y
  Fondo de Solidaridad Pensional discriminado por subcuentas.
- **Riesgos laborales** — tarifa por clase de riesgo del centro de trabajo
  (Decreto 1072 de 2015, artículo 2.2.4.3.5), tomada de la planilla PILA del período
  o de la caracterización de planta. No se aplica una tarifa única a toda la entidad.
- **Retención en la fuente** — depuración del artículo 388 del Estatuto Tributario
  sobre la base del Prototipo 102, con la tabla del artículo 383, el cupo anual de renta
  exenta de 790 UVT arrastrado mes a mes y la aproximación del artículo 577. Identifica
  si el sistema aplicó Procedimiento 1 o 2 a partir del campo CANTIDAD del concepto 513.
- **Aportes parafiscales** — base del Prototipo 159, sin el tope de 25 SMLMV, que es
  propio de la seguridad social.
- **Novedades** — IBC del mes inmediatamente anterior en vacaciones, incapacidades y
  licencias de maternidad, paternidad o remuneradas (Decreto 1406 de 1999, artículo 1).
- **Bonificación por servicios prestados** — se causa cada vez que el servidor cumple
  un año continuo de labor (Decreto 1042 de 1978, artículo 45). La aplicación la
  contrasta contra la fecha de ingreso, corrida por las interrupciones del servicio.
- **Liquidación de vacaciones** — conceptos 107, 108, 118 y 155 contra la base de
  factores salariales del Decreto 1045 de 1978.
- **Control de descuentos** — embargo de alimentos (artículo 156 del C.S.T.), embargo
  civil (artículo 155) y libranzas (Ley 1527 de 2012, artículo 3).
- **Conciliación PILA** — cruce registro por registro contra la planilla del operador.

## Cómo se arma el IBC

El IBC de seguridad social no se copia de la planilla: se arma con los conceptos de la
prenómina que pertenecen al **Prototipo 101**, y después se contrasta contra la planilla
cargada. Por eso la hoja DATOS PRENÓMINA trae una columna *Otros Prot.101* que agrupa los
conceptos del prototipo sin columna propia: sin ella el libro sumaría cuatro conceptos en
lugar de los quince del prototipo.

El Prototipo 101 no incluye vacaciones (107) ni incapacidades (139, 141, 148). En un mes
con novedad, entonces, esa suma recoge únicamente los días laborados. Los días de la
novedad entran con el IBC del mes inmediatamente anterior, **prorrateado por esos días**
(Decreto 1406 de 1999, artículo 1), que es como lo liquida el operador: de ahí que el
servidor con novedad aparezca en la planilla en dos renglones, cada uno con su propio
IBC. La pestaña PILA deja esa cadena a la vista, servidor por servidor, y la hoja
NOVEDADES del libro la reproduce con fórmulas.

Cuando la novedad cubre el mes entero, o los días de novedad y los laborados no cuadran
con el mes, se aplica el IBC anterior completo y la aplicación lo dice en la columna de
regla, para que el caso se revise a mano.

Un punto que conviene tener claro: la planilla liquida el **aporte total** de cada
subsistema, no el descuento al servidor. La columna de salud es el 12,5 % y la de pensión
el 16 % más el Fondo de Solidaridad Pensional. El cruce espejo compara contra esas cifras;
el descuento al servidor (conceptos 500, 501 y 502) se verifica aparte, en la revisión de
la prenómina.

## La tarifa de ARL no es una sola

Conviene insistir en esto porque es el error que más plata mueve. La tarifa de riesgos
laborales la fija el **centro de trabajo** según la actividad que allí se desarrolla, no
la entidad como un todo. En la planilla de octubre de 2026 de Empleados Públicos, de 223
afiliados, 190 cotizan al 0,522 % (clase I), 28 al 1,044 %, dos al 4,350 % y solo tres al
6,960 %. Aplicar 6,96 % a toda la planta arrojaba $132.182.594 contra los $12.253.600
efectivamente liquidados: casi once veces el valor correcto.

La aplicación resuelve la tarifa en este orden:

1. La planilla PILA del período, que la trae por afiliado. Es la fuente preferida porque
   es la liquidación real del operador.
2. La columna *Clase riesgo ARL* de la caracterización de planta, que admite el romano
   (I a V), el arábigo (1 a 5) o la tarifa escrita (0,522 · 4,35 · 6,96).
3. El parámetro general, solo como último recurso. Cuando algún servidor cae en este
   caso, la verificación previa lo advierte y el panel de parafiscales cuantifica la
   diferencia entre una y otra forma de calcular.

Un detalle de la planilla que importa: el servidor con novedad en el mes aparece en **dos
renglones** —los días anteriores y los posteriores—, y en los días de novedad el operador
liquida ARL al 0,000 %. Esos renglones se consolidan como fracciones del mismo mes y la
tarifa cero se descarta para efectos de la clase de riesgo.

## Lectura del PDF de KACTUS

El reporte lleva impresa en vertical la marca de agua «Reporte Definición». pdf.js la
entrega como caracteres sueltos, uno por renglón, en una misma columna, y eso rompía la
lectura de dos maneras. La leve: la letra quedaba pegada a una palabra —«cFONSECA»,
«ADMnINISTRATIVO»—. La grave: la letra se dibuja a una altura intermedia entre dos
renglones, y como el agrupador anclaba el renglón en la posición del primer elemento que
encontraba, la letra corría el ancla y partía el renglón en dos, además invertido:

```
"c Salario Básico 3.654.949,00"
"47437504 FONSECA FONSECA FLOR MIRIAM"
```

Partido así, el encabezado no se reconocía, todos los conceptos de ese servidor se
acumulaban sobre el anterior, y el anterior tomaba como propia la línea TOTAL
IDENTIFICACION del siguiente. En la prenómina de junio de 2026 le pasaba a seis
servidores.

Ahora los glifos de la marca de agua se descartan **antes** de agrupar —ninguna celda real
del reporte es una letra sola— y el agrupamiento encadena contra el renglón anterior en
vez de anclarse en el primero. El interlineado del reporte es de unas catorce unidades y
los desfases dentro de un renglón no pasan de 1,1, así que no hay riesgo de fundir dos
renglones. Como red de seguridad queda un reensamblador que vuelve a unir el encabezado si
aun así llegara partido.

Y para que un fallo de lectura no vuelva a pasar inadvertido, hay un control independiente:
en el reporte de KACTUS cada servidor cierra con una línea TOTAL IDENTIFICACION, de modo
que si se reconocen menos encabezados que líneas de total, falta alguno. Ese control
**bloquea la entrega** y dice cuántos faltan.

## El cupo de las 790 UVT es anual, no mensual

El numeral 10 del artículo 206 del Estatuto Tributario reconoce como renta exenta el 25 %
de los pagos laborales, **limitado anualmente a 790 UVT**. El tope mensual de 240 UVT que
existía antes quedó derogado por la Ley 2277 de 2022, y el Concepto DIAN 3966 de 2023
confirma que lo que debe observarse es "su límite anual en los pagos realizados a cada
persona natural".

La aplicación lo trata así: cada mes reconoce el 25 % completo del subtotal depurado
mientras quede cupo, en el período del agotamiento aplica el saldo que reste, y desde el
siguiente la base se liquida sin exención. El consumo de los meses anteriores sale del
histórico, de modo que **el saldo solo es confiable si están archivados todos los meses
del año gravable anteriores al que se está revisando**. La pestaña Retención avisa cuántos
faltan y advierte que el saldo está sobrestimado cuando los hay.

Esto se verificó contra doce corridas de nómina de 2026 de la Gobernación —2.715
liquidaciones de 241 servidores—: el 95 % reproduce al peso lo que KACTUS retuvo, incluido
el mes del agotamiento con su saldo parcial. Prorratear 790 ÷ 12 no reproduce ninguno de
esos meses y genera falsos positivos en los períodos con primas y bonificaciones.

La columna **Saldo 790 UVT** de la pestaña Retención muestra lo que le queda a cada
servidor. Queda en rojo cuando está agotado y en ámbar cuando baja del 12 % del cupo, que
es la señal de que ese servidor va a liquidar la prima de navidad sin exención.

Un mes puede tener más de una corrida —la nómina regular y, por ejemplo, la de prima—, y
las dos consumen cupo. Al archivar una segunda corrida del mismo período la aplicación ya
no reemplaza la anterior: la guarda aparte y suma las dos. Si se pisaran, el acumulado
quedaría corto y la renta exenta del mes siguiente saldría mayor de lo que corresponde.

En Parámetros se puede cambiar de criterio y, si se elige el reparto fijo, escoger el
divisor: **12** deja el tope mensual en 65,83 UVT y recorta la exención en los meses de
primas; **1** lo deja en las 790 UVT completas, que ningún pago mensual alcanza, así que
equivale a no aplicar tope. Ninguno de los dos controla el límite anual. Están ahí para
comparar criterios, no porque corresponda aplicarlos.

## Historial de retención

En la pestaña Retención, la aplicación contrasta la retención de cada servidor contra la
de un mes archivado y **atribuye la diferencia a los conceptos que cambiaron**. Esa es la
parte que importa: saber que una retención subió no sirve de nada si no se sabe por qué.

Cada caso sale clasificado:

- **Variación explicada** — la base del Prototipo 102 se movió y los conceptos que
  cambiaron lo justifican. Entró una bonificación por servicios, una prima, una
  indemnización de vacaciones. El desglose dice cuál, cuánto antes, cuánto ahora.
- **Retención sin base** — la retención varió y la base no. Si el servidor cambió de
  procedimiento, la aplicación lo dice; si no, hay que mirar el porcentaje fijo del
  Procedimiento 2, las deducciones del artículo 387 o los aportes obligatorios.
- **Base sin retención** — la base subió y la retención no se movió. Puede ser un
  servidor marcado como no declarante, un cambio de procedimiento, o un concepto que
  quedó fuera del prototipo.
- **Sin conceptos identificados** — la base varió pero ningún concepto del Prototipo 102
  lo explica. Hay que mirar los conceptos que restan y la depuración del artículo 388.

También relaciona quiénes entraron a la nómina y quiénes salieron respecto del mes de
comparación, con lo que retenían.

El historial va al libro de Excel en la hoja **HISTORIAL RETENCIÓN**, y a la relación de
casos para la técnica —pero ahí solo los que no cuadran: una retención que subió porque
entró una prima es lo que debía pasar y no es trabajo para nadie.

Para sentarse a revisar con calma, el botón **Diferencias en Excel** de la pestaña
Retención saca un libro aparte, dedicado solo a eso, con la retención del mes anterior en
una columna propia como base de revisión. Está descrito más abajo, en Entregables.

Requiere que el mes de comparación esté archivado en la pestaña Histórico. Los meses
archivados con versiones anteriores de la aplicación no guardaban el detalle de retención
por servidor; si selecciona uno de esos, la aplicación lo dice y basta con volver a
archivar ese PDF.

## Por qué este mes sí se retuvo

La retención del Procedimiento 1 se liquida sobre el ingreso **del mes**, no sobre la
asignación básica. La tabla del artículo 383 del Estatuto Tributario empieza a cobrar por
encima de **95 UVT de base gravable** y por debajo de ese punto la tarifa es cero. De ahí
que a un servidor que nunca había tenido retención se le retenga el mes en que le entran
una bonificación, una prima o unas vacaciones: esos pagos suman a la base del mes y la
empujan sobre el umbral.

Para cualquier servidor con retención, la aplicación reconstruye la cadena completa: los
conceptos del mes que suman al Prototipo 102 uno por uno, los aportes obligatorios que
restan, la renta exenta del 25 % con el saldo del cupo anual, la base gravable en pesos
**y en UVT**, el umbral de 95 UVT, el tramo que aplica y la retención aproximada al mil del
artículo 577.

Además calcula qué habría pasado sin los pagos adicionales del mes. Un servidor con
asignación de $4.271.774 queda en 56,28 UVT —sin retención—; con una bonificación por
servicios de $2.600.000 y una prima de $900.000 la base llega a 106,40 UVT y entra al tramo
del 19 %.

De ahí sale una **sustentación técnica en Word**. Se genera desde el selector que está al
comienzo del panel, con la lista de todos los servidores con retención del período: **no
hace falta tener un mes archivado**, porque la depuración se arma con el mes que esté
cargado. Si además hay un mes de comparación, la sustentación trae el contraste —cuánto fue
la base ese mes y por qué no hubo retención— y la aplicación lista aparte a quienes pasaron
de no tener retención a tenerla, cada uno con su propio botón.

El documento va dirigido a la Dirección de Talento Humano. No es una constancia al
servidor: quien revisa la nómina deja la observación, el técnico corrige o aclara en
KACTUS, y responderle al servidor —si llega a consultar— le corresponde a la Dirección. Por
eso habla del servidor en tercera persona y se firma como proyectado, no como certificado.

Trae la cadena paso a paso, el fundamento normativo, el efecto en los períodos siguientes
y la observación concreta. Si la nómina del período no liquidó esa retención, lo dice en un
aviso arriba y la observación pasa a ser que debe liquidarse antes de cerrar.

Los mismos casos entran a la relación para la técnica como numeral propio, con la
depuración resumida y su columna de respuesta, de modo que el soporte quede en el mismo
documento que ella devuelve.

## Verificación previa a la entrega

Antes de generar cualquier documento la aplicación corre una veintena de controles. Los que
detectan cifras incorrectas **bloquean la entrega**; los demás advierten y quedan como
limitaciones del alcance.

Entre los que bloquean: bloques del PDF cuyos conceptos no cuadran contra su propia
línea TOTAL IDENTIFICACION —lo que indica que se atribuyeron conceptos de otro
servidor—, novedades sin IBC del mes anterior, suma de devengados distinta al total y
parámetros de vigencia desactualizados.

Cada control que falla trae un botón **Corregir** que lleva a la pestaña donde está el
problema, activa el filtro que aísla los casos y resalta los campos pendientes.

## Corridas de prima y permanencia del procedimiento

Una corrida de prima liquida la retención en el **concepto 511** y no en el 513. La
aplicación lee los dos: sin eso, los 226 servidores de la corrida de prima de julio de
2026 salían marcados como "falta retención" y la cifra liquidada se reportaba en cero.
La tarifa se toma del mismo campo CANTIDAD del 511.

El procedimiento de retención lo elige el agente retenedor y debe mantenerse durante todo
el año gravable; el cambio solo rige desde enero del año siguiente (Concepto DIAN 1564 de
2018, descriptor 2.12). La verificación previa recorre ahora las corridas archivadas del
año más la que está en pantalla y marca a quien aparezca liquidado por los dos
procedimientos. En la planta de 2026 encontró cinco casos, todos con el mismo patrón:
tabla del artículo 383 los primeros meses y porcentaje fijo desde julio, que es cuando
entra el cálculo de junio.

## Lo que el modelo no reproduce

De 1.466 liquidaciones con retención de 2026, el modelo reproduce al peso el 90,8 %. El
9,2 % restante se concentra en períodos con vacaciones o primas: prima de vacaciones en el
28 % de los casos, bonificación de recreación en el 28 %, sueldo en vacaciones en el 22 %.

No obedecen a una regla común. En veintitrés casos la renta exenta que KACTUS aplicó queda
por debajo del 25 %, y en siete por encima del 40 % del artículo 388. Se probó excluir de
la base distintas combinaciones de conceptos y ninguna recupera más de un caso, así que no
se corrigen por fórmula: hay que mirarlos uno por uno. Cuando el diagnóstico queda en
"Revisar", la nota dice ahora qué conceptos no ordinarios trae el período, para saber por
dónde empezar.

## Prima de navidad

Pestaña propia. Se carga la corrida del concepto 113 —no la prenómina ordinaria— y la
aplicación hace dos cosas: recalcula el valor de la prima y verifica la retención.

**El valor.** El artículo 32 del Decreto 1045 de 1978 fija la prima en un mes de salario
del cargo a 30 de noviembre, pagadera en la primera quincena de diciembre, y proporcional
por cada mes completo cuando no se sirvió el año civil. El artículo 33 dice qué entra en
ese "mes de salario", y es **lista cerrada**: asignación básica, incrementos por antigüedad
de los artículos 49 y 97 del Decreto 1042 de 1978, gastos de representación, prima técnica,
auxilios de alimentación y transporte, prima de servicios, prima de vacaciones y
bonificación por servicios prestados. Los factores anuales entran por su doceava, que la
aplicación toma de las corridas del año archivadas en Histórico.

Los factores son seleccionables con casillas. Vienen marcados los del artículo 33; horas
extras, recargos y dominicales aparecen desmarcados y rotulados como fuera de esa lista,
para poder comparar criterios sin confundirlos.

**La retención.** Base = prima menos el 25 % de renta exenta, limitada al saldo del cupo
anual de 790 UVT que ya vienen consumiendo los meses anteriores. En Procedimiento 1 la
tabla del artículo 383 se aplica a la prima **por separado**, como ordena el parágrafo del
artículo 385 del E.T. para la prima de navidad del sector público; en Procedimiento 2 se
aplica el porcentaje fijo certificado. Se aproxima al múltiplo de mil (artículo 577).

Contra la corrida de diciembre de 2026 de Empleados Públicos, la retención se reproduce al
peso en 101 de 115 servidores. Los que no reproducen muestran una renta exenta implícita
cercana al 28 %, lo que apunta a deducciones del artículo 387 certificadas por el servidor
que no se pueden conocer desde el PDF.

El libro de Excel trae cuatro hojas: PARAMETROS, BASE con el recálculo formulado, FACTORES
con lo causado por concepto, y CÓMO SE LEE.

## Prima de navidad de trabajadores oficiales

El artículo 32 del Decreto 1045 de 1978 fija la prima en un mes de salario *«salvo que la
ley o una convención establezca otra cosa»*, de modo que la lista cerrada del artículo 33
no gobierna a este régimen. Los datos lo confirman: la prima de los oficiales va de 1,3453
a 1,4959 veces el salario básico, contra 1,12 de los empleados públicos.

La lista de factores que usa la aplicación **no sale del articulado**, que todavía no se
ha visto. Se obtuvo por búsqueda exhaustiva contra las 32 primas realmente liquidadas en
diciembre de 2026, probando todas las combinaciones de trece conceptos candidatos con
prueba de coincidencia exacta al peso. La ganadora reproduce 26 de las 32:

> prima = salario básico + 1/12 de (concepto 104 + 106 + 111 + 110 + 108 + 114)

El concepto 108 entra por lo acumulado, y por el **derecho causado** cuando el servidor no
disfrutó vacaciones. Los conceptos 104, 106, 111 y 114 entran por su **parámetro** —monto fijo por doce,
tramo de antigüedad por doce, 50 % del básico—, no por lo acumulado, porque la prima
se liquida sobre el año civil y el histórico rara vez tiene sus doce meses: la corrida de
diciembre es justamente la que se audita. El 110 y el 108 entran por el acumulado real.

Los conceptos 117 (100 % del básico en junio) y 112 (35 %) **no son factores**. Si se
activan en las casillas, el cuadre de los 26 se desarma por completo. Esa verificación se
puede hacer desde la propia aplicación en dos clics.

**Factores causados, no pagados.** La prima se arma con lo causado en el período, no con
lo pagado. Cuatro servidores —SANDOVAL CHAQUEA, HERNANDEZ AMADO, CABRERA MENDOZA y OBANDO
GONZALEZ— no registran un peso de los conceptos 107, 108 ni 155 en todo el año porque no
disfrutaron vacaciones y las tienen pendientes de liquidar en diciembre. La prima de
vacaciones sí se causó, de modo que su doceava entra, tomada del derecho que corresponde
al grupo de igual salario básico y tramo de antigüedad.

Con ese criterio SANDOVAL y HERNANDEZ reproducen con diferencia de **cero pesos**, lo que
confirma que así es como liquida KACTUS. CABRERA queda en $86 y OBANDO en $231.943, este
último porque es el único con tramo de antigüedad en 0 % y no hay par del cual tomar el
derecho. La aplicación los marca para que se confirmen contra la hoja de vida de
vacaciones: es una lista de verificación, no un hallazgo.

Los otros cuatro que no reproducen —ALBARRACIN, FONSECA, NOSSA y GARCIA FERNANDEZ—
disfrutaron vacaciones parciales y quedan con diferencias de $20.901 a $108.617.

**Mientras no se vea el texto de la convención, esta lista es un resultado estadístico,
no una norma.**

## Reglas de los conceptos convencionales

Derivadas de las once prenóminas mensuales de 2026 y de la corrida de prima de servicios.
Cada una se cumple sin una sola excepción: **798 verificaciones, cero descuadres**.

| Concepto | Regla | Comportamiento |
|---|---|---|
| 104 | monto fijo de $293.932 al mes | igual para todos sin importar el salario |
| 106 | monto fijo de $254.996 al mes | misma mecánica |
| 111 | **prima de antigüedad**: 7 % / 9 % / 12 % del básico | mensual; cero antes del cuarto año de servicio |
| 114 | 50,00 % exacto del básico | esporádico, por aniversario |
| 117 | 100,00 % exacto del básico | una sola vez al año, en junio |
| 112 | 35,00 % exacto del básico | una sola vez al año, en junio |

El 104 y el 106 se prorratean por días. Dividiendo el 104 pagado entre su monto fijo se
obtiene la fracción de mes que liquidó el sistema, y con ella se verifican los demás sin
depender de ningún campo de días del PDF: las fracciones observadas salen todas en días
enteros (7, 8, 20, 23, 27 y 30).

El concepto 110 no se verifica contra una regla: va de 1,0556 a 1,2043 veces el básico con
quince valores distintos, lo que indica que él mismo se liquida sobre un salario con
factores adentro.

**Los nombres convencionales de estos conceptos no están confirmados.** La aplicación los
identifica por código a propósito.

## Escala salarial — Decreto 0077 de 2026

Pestaña propia. El Decreto 0077 del 7 de abril de 2026 fija el incremento de la vigencia
en **7 %**: el IPC total de 2025 certificado por el DANE en 5,1 % más 1,9 puntos acordados
en el pliego sindical de 2025, con efectos fiscales retroactivos al 1º de enero. Ese
retroactivo de enero a marzo se pagó en la corrida de abril por el concepto 146.

La aplicación trae cargada la tabla del artículo 1º —cinco niveles por diez grados— y
contrasta el salario básico de cada servidor contra ella, identificando nivel y grado.
Verificado: los 222 salarios básicos de noviembre de 2026 coinciden uno a uno con la
tabla, sin un solo valor por fuera.

**Los trabajadores oficiales no están cubiertos.** El decreto se dirige en su propio
título a los empleados públicos de la planta del nivel central, y los oficiales subieron
**8,500 %**, punto y medio por encima, los 33 sin excepción. Ese diferencial tiene que
estar escrito en algún artículo de la convención.

Dos advertencias de lectura. La primera: el campo de salario básico del PDF se queda
rezagado un par de meses después de un cambio, mientras el concepto 101 ya viene correcto;
antes de reportar una fila como "fuera de la escala", compárela contra el 101. Se verificó
que ese rezago no se propaga a la prima de navidad. La segunda: al Gobernador el 7 % no se
le aplicó en abril sino en **octubre**, con un retroactivo de $9.869.507 en el concepto
146, porque su salario lo fija la Ordenanza 009 de 2026 de la Asamblea Departamental, sancionada
el 3 de septiembre. Ese retroactivo cae todo en un mes y mueve la base de retención de
octubre de manera brusca.

## La retención delata la base

En Procedimiento 2 la retención es la base gravable por el porcentaje fijo, y esa
operación se devuelve: lo retenido dividido entre la tarifa da la base sobre la que el
sistema efectivamente liquidó. Y como la base sale de restarle a la prima la renta exenta,
**nunca puede ser mayor que la prima**. Si lo es, el sistema retuvo sobre un valor y pagó
otro.

La regla no necesita umbral calibrado: basta con que la base implícita supere a la prima
pagada por más de un 1 %, margen que absorbe el redondeo de la tarifa del PDF. Sobre los
221 servidores de la corrida de prima de diciembre de 2026 marca uno solo.

**Caso verificado.** Una servidora con asignación básica de $9.269.089 y **360 días
reconocidos en el propio PDF** recibió una prima de $1.376.096, el 14,8 % de un mes de
salario. Le retuvieron $427.000 al 5,71 %, que corresponden a una base de $7.478.109 y por
tanto a una prima del orden de $9.970.811. Sobre lo que de verdad le pagaron, la retención
habría sido de $59.000. Su cupo de renta exenta tenía saldo de sobra —$18,7 millones—, de
modo que la exención no explica nada. La prima que le corresponde por los factores del
artículo 33 es de $9.521.751: faltan **$8.145.655**.

No se debe confundir con el servidor que tiene el cupo de renta exenta agotado: ese liquida
sin exención y su base coincide con la prima, que es el otro hallazgo y lo marca el
diagnóstico de retención. Sin esa distinción la regla produce seis falsos positivos.

## El concepto 121

Quedó identificado al peso: es el **retroactivo de los gastos de representación**, el
gemelo del concepto 146, que es el retroactivo del sueldo básico.

Aparece una sola vez en toda la vigencia 2026 —en la nómina de octubre del único servidor
que devenga gastos de representación— y no aparece nunca en trabajadores oficiales. La
cuenta cierra sola:

| | |
|---|---|
| Concepto 102 en septiembre | $823.624 |
| Concepto 102 en octubre | $881.278 (+7,0000 %, el incremento del Decreto 0077) |
| Diferencia mensual | $57.654 |
| Meses de retroactividad, leídos del 146 | $9.869.507 ÷ $1.193.892 = 8,26667 |
| $57.654 × 8,26667 | **$476.606,39** |
| Concepto 121 pagado | **$476.606** |

Treinta y nueve centavos, que es el redondeo al peso.

Como los gastos de representación son factor de la prima de navidad por el literal c del
artículo 33 del Decreto 1045 de 1978, su retroactivo lo es también. Los dos entran marcados
por defecto. En el único servidor que los devenga, activarlos cierra $754.000 de una
diferencia de $960.882.

## El período de la prima es el año civil

**Corrección a una versión anterior de esta aplicación.** Hasta la v5.21 el período se
tomaba del 1º de diciembre del año anterior al 30 de noviembre del actual. Está mal, y el
error venía de confundir dos cosas que el artículo 32 del Decreto 1045 de 1978 trae en la
misma frase:

- El **salario** con que se liquida es el del cargo desempeñado **a 30 de noviembre**. Esa
  fecha fija la base, no el período.
- La **proporcionalidad** corre sobre el **año civil**: *«cuando el empleado público o
  trabajador oficial no hubiere servido durante todo el año civil, tendrá derecho a la
  prima en proporción al tiempo laborado»*. El año civil va del 1º de enero al 31 de
  diciembre, como lo ha reiterado Función Pública.

Los datos lo confirmaban y no se leyó bien: Montaña Rodríguez aparece con **349 días**
liquidados, que es 360 menos 11 de una novedad anterior. Con el corte en noviembre el tope
habría sido 330. Y Porras Estrada y Pérez Torres traen **337 = 7 días de enero más 330 de
febrero a diciembre**, lo que además fija la convención inclusiva del conteo.

**La consecuencia práctica es grande: la prima se paga por anticipado.** Se liquida con el
salario a 30 de noviembre y se paga en la primera quincena de diciembre, pero cubre hasta
el 31. Al pagarla todavía faltan días por servir. Cuando el servidor termina el año, el
anticipo coincide con lo causado y nadie se entera; cuando después toma licencia no
remunerada o se retira, el anticipo queda por encima y hay que ajustar en la nómina de
diciembre. Esa es la base del ajuste a tres servidores de diciembre de 2026.

## Qué hay que cargar para revisar la prima

1. En la pestaña **Histórico**, las nóminas mensuales de **enero a diciembre** del año
   civil. Lo normal al auditar la corrida de diciembre es tener once: la de diciembre es
   justamente la que se está revisando.
2. Las corridas aparte del año, si las hay: prima de servicios, prima de vacaciones,
   bonificaciones. Ahí es donde se causan la mayoría de los factores.
3. De vuelta en la pestaña **Prima de navidad**, la corrida del concepto 113.

El cupo de renta exenta de 790 UVT corre sobre la misma ventana —el año gravable— pero por
otra norma: el artículo 206 numeral 10 del Estatuto Tributario. Las dos funciones quedaron
separadas en el código justamente por eso.

El aviso de la pestaña dice cuántas de las doce hay cargadas y cuántas corridas del año
gravable hay para el cupo. Con menos meses de los debidos el saldo del cupo sale
sobrestimado, y la aplicación puede dar por conforme una retención que no lo está.

## El salario del Gobernador

Lo fija la **Ordenanza 009 de 2026** de la Asamblea Departamental, aprobada el 26 de agosto
y sancionada el 3 de septiembre de 2026, en $19.130.765 mensuales: asignación básica de
$18.249.487 y gastos de representación de $881.278, conforme a los artículos 1º y 2º del
Decreto Nacional 323 del 25 de marzo de 2026. Rige con efectos fiscales desde el 1º de
enero de 2026 y deroga la Ordenanza 010 de 2005.

Los dos valores coinciden al peso con la nómina. Y como la ordenanza se sancionó en
septiembre, el incremento se aplicó en la corrida de octubre con retroactivo de 8,26667
meses —ocho días de enero más febrero a septiembre—: $9.869.507 en el concepto 146 por el
sueldo y $476.606 en el 121 por los gastos de representación.

Por eso él es el único de los 226 empleados públicos que no subió 7 % en abril: su salario
no lo fija el Decreto 0077 sino la ordenanza, que tuvo que surtir sus dos debates.

## El concepto 111 es la prima de antigüedad

La convención la concede **a partir del cuarto año de servicio**. Quien no lo ha cumplido
no la devenga, y su tramo en cero es correcto: no es un defecto de parametrización. En la
planta de 2026 hay un servidor en esa situación.

La escala observada en las 314 liquidaciones que traen el concepto, en meses completos y
parciales, es de **7 %, 9 % y 12 %** del salario básico. Veintiocho servidores en el 12 %,
dos en el 9 %, uno en el 7 % y uno en cero.

**Corrección.** En una revisión anterior de este proyecto se reportó un tramo del 3,20 %.
No existe. Salió de leer un mes parcial contra el salario completo, y quedó retirado de la
aplicación, del libro de la prima y de la huella de conceptos.

Esto además cerró el último caso grande de la prima de navidad. El servidor sin prima de
antigüedad no tiene par de su mismo tramo del cual tomar el derecho al concepto 108, y por
eso quedaba abierto en $231.943. La salida: la prima de vacaciones lleva la prima de
antigüedad adentro, de modo que dividiéndola por (1 + tramo) queda un coeficiente
comparable entre tramos distintos. Con el coeficiente de sus dos compañeros de igual
salario **queda en $1.390**.

## Prima de navidad de empleados públicos

Aquí la norma sí resuelve cuáles son los factores: el artículo 33 del Decreto 1045 de 1978
trae una lista cerrada, literales a) a g). Lo que falta es a qué prototipo de KACTUS
pertenece cada uno.

**No se puede reproducir la prima sumando lo pagado, y la razón es la misma de oficiales.**
Cincuenta y dos servidores comparten la razón exacta **1,1192386** entre su prima y su
salario proporcional, y sus factores acumulados en las once nóminas van desde **cero** hasta
**$11.826.856**. Patiño Arbeláez y Ortiz Camargo no tienen un peso pagado y reciben la misma
razón que compañeros con once millones. Si la prima se armara con lo pagado, esas razones
tendrían que diferir; son idénticas a siete decimales. La doceava implícita de 0,1192386
corresponde a una base de factores de **1,43087 veces el salario básico**.

**La prueba que sí funciona es la razón.** La prima dividida por el salario proporcional a
los días del PDF cae, en los 220 servidores conformes, entre **1,020833 y 1,204644**. Es una
banda estrecha y se sostiene en toda la planta.

La aplicación la aplica en dos niveles, y no hay que mezclarlos. El **piso de 1,000000 es
normativo**: el artículo 32 pone el salario como primer sumando de la prima, de modo que una
razón menor es imposible y es hallazgo sin discusión. La **banda es apenas empírica**: quedar
por debajo de ella sin bajar de 1,00 no es error, son los servidores que todavía no han
causado todos los factores. La primera versión de la regla marcaba ocho en rojo por ese
descuido; ahora los primeros van como hallazgo y los segundos como nota informativa.

Sobre los 221 marca **uno solo**: Díaz Trujillo Sandra Patricia, con razón 0,148461. La
retención lo confirma por un camino independiente, y el detalle está en la sección siguiente.
El faltante está entre $8,1 y $9,0 millones según la referencia que se tome, y la cifra que
arroja su propia retención, $9.970.811, cae justo en la mitad.

**Seis servidores tienen razón 1,000000 exacta y están bien liquidados**: González Cely,
Horta Chaparro, Martínez Montaño, Figueroa Quiroga, Pérez Ardila y Medina Ángel, con 138 a
160 días reconocidos y cuatro o cinco meses en nómina. No han causado prima de servicios ni
de vacaciones, que exigen completar el año, de modo que su base de factores es cero y su
prima es el salario proporcional puro.

**Lo que falta para cerrar públicos cifra por cifra:** la corrida ordinaria de prima de
servicios —el concepto 110 solo aparece en liquidaciones definitivas— y la nómina de
diciembre de 2025. Sin ellas, la prueba de la razón es lo que hay, y alcanza para auditar.

## Devengo o deducción: lo dice el código, no la columna

El parser traía **dos listas enumeradas** de códigos de deducción, una en el validador de
cuadre y otra en el lector del PDF, las dos con los mismos 43 códigos. El inventario real
de las veintitrés corridas de 2026 tiene **54**, y los once que faltaban —511, 527, 529,
538, 539, 541, 615, 616, 821, 825 y 833— hacían que sus valores se sumaran como devengos.

Eso producía un **falso «cruce de datos»**. La firma del error era inconfundible una vez
vista: el exceso en devengados coincidía **al peso** con el faltante en deducciones, porque
era el mismo valor contado del lado equivocado. El caso que lo destapó fueron tres
trabajadores oficiales que todos los meses traen los conceptos 825 y 833: Peña Soler con
$50.000 del 833, y Rojas Salamanca y Fonseca Díaz con $1.540.987 y $1.140.293 del 825.

**La regla que reemplaza a las listas no es una lista más larga**, que volvería a quedarse
corta con el próximo código nuevo, sino la estructura del plan de conceptos de KACTUS: todo
código menor que 500 es devengo y todo código de 500 en adelante es deducción. Verificado en
**3.357 liquidaciones con 89 códigos distintos y ni un solo caso ambiguo**.

El inventario enumerado se conservó, pero con otro oficio: ya no clasifica, solo avisa
cuando aparece un código que no se había visto antes.

**El diagnóstico ahora distingue dos averías que antes se confundían.** Cuando el exceso en
devengados es exactamente el faltante en deducciones, el neto está bien y lo que falla es la
clasificación de un concepto: la tabla lo marca como *clasificación*. Cuando el neto tampoco
cuadra, sí hay un bloque mal partido porque un encabezado no se reconoció: se marca como
*encabezado*. Son dos problemas distintos y mandan a buscar a sitios distintos; el mensaje
anterior acusaba siempre el segundo.

Tras la corrección, las 3.357 liquidaciones de 2026 quedan con **un solo descuadre**, que es
una deducción de $107.500 que el extractor de Python no capturó en la nómina de mayo.

## Sin porcentaje certificado rige el Procedimiento 1

La aplicación mostraba un guion en la columna de método cuando el PDF no traía porcentaje
fijo en el campo CANTIDAD del concepto 513, y eso se leía como *«este servidor no tiene
procedimiento»*, que es falso. El **artículo 385 del Estatuto Tributario** llama al
Procedimiento 1 **«primera opción frente a la retención»**: rige mientras el agente
retenedor no haya optado por el Procedimiento 2 y certificado un porcentaje fijo, y se
liquida mes a mes con la tabla del artículo 383.

Ahora la columna muestra el **tramo marginal** en que cae la base, marcado como derivado:
`P1 · 19% (por defecto)`. Y la nota del diagnóstico explica de dónde sale y recuerda que la
tabla es marginal: se aplica sobre el excedente de cada rango, no sobre la base completa.

Tramos con la UVT de 2026 en $52.374: hasta 95 UVT ($4.975.530) no hay retención; de ahí a
150 UVT el 19 %; a 360 el 28 %; a 640 el 33 %; a 945 el 35 %; a 2.300 el 37 %; por encima el
39 %.

**La tarifa marginal no es la tarifa efectiva.** Hernández Amado cae en el tramo del 28 %,
pero el 28 % se aplica únicamente al excedente sobre 150 UVT y se le suman 10 UVT fijas que
arrastra del renglón anterior: (170,24 − 150) × 28 % + 10 = 15,67 UVT, que sobre su base de
$8.916.053 son **$821.000**, o sea el 9,2 %. Quien aplique el 28 % plano le retiene tres
veces de más. Por eso la columna va rotulada como tarifa *del tramo*.

### No basta con que el servidor no tenga retención en los meses ordinarios

Esta es la corrección de la v5.25, y cambia el tono del diagnóstico.

En la v5.24 la nota cerraba sugiriendo *verificar si existe certificado de Procedimiento 2
con porcentaje cero*, como si el hallazgo estuviera en duda. Está al revés. El Procedimiento 1
es la regla; el 2 es la excepción, y existe solo si el agente retenedor optó por él y
certificó un porcentaje fijo. Sin ese certificado a la vista, lo que rige es el 1, y la carga
de exhibirlo es de quien sostenga lo contrario.

De ahí se sigue lo que importa: **la tabla se liquida mes a mes**. Que un servidor nunca
tenga retención en los meses ordinarios no lo exime del mes en que las vacaciones, la prima
o una bonificación le empujan la base sobre las 95 UVT. Ese mes la retención se causa, y hay
que calcularla. Que KACTUS no esté haciendo esa revisión mensual del umbral es,
precisamente, el hallazgo.

**Caso verificado — diciembre de 2026, trabajadores oficiales.** Dos servidores cruzaron el
umbral por la liquidación de vacaciones y KACTUS no les practicó retención:

| Servidor | Base gravable | UVT | Tramo | Corresponde | KACTUS | Diferencia |
|---|---:|---:|---:|---:|---:|---:|
| Hernández Amado Robinson | $8.916.053 | 170,24 | 28 % | $821.000 | $0 | **$821.000** |
| Obando González Juan Antonio | $5.436.302 | 103,80 | 19 % | $88.000 | $0 | **$88.000** |

Ninguno de los dos registra concepto 513 en las doce corridas de 2026, y su base nunca había
pasado de 84,3 y 73,2 UVT: diciembre es el primer mes en que cruzan. Lo más probable es que
no tengan procedimiento parametrizado y que el sistema, ante el campo vacío, simplemente no
retenga. En la misma planta, Nossa Suárez sí tiene el Procedimiento 1 marcado —un 19 entero
en el campo CANTIDAD— y en marzo, cuando su base subió a 134 UVT, KACTUS sí le retuvo. El
sistema sabe hacerlo cuando el servidor está marcado.

## Los prototipos y el cuadre son dos cosas distintas

Conviene no confundirlas, porque se parecen y no lo son.

El **cuadre** pregunta si la lectura del PDF quedó completa: suma todo lo capturado y lo
compara contra la línea TOTAL IDENTIFICACION del bloque. Ahí entra **todo** concepto,
incluidas libranzas y descuentos de terceros como el 825 y el 833, porque si no se suman el
total no cuadra. Para eso sirve la regla de que todo código de 500 en adelante es deducción.

Los **prototipos** preguntan otra cosa: qué conceptos forman cada base de cálculo. El
Prototipo 102 arma la base de retención, el 101 el IBC de seguridad social y el 159 la base
de parafiscales, y cada uno es una lista cerrada parametrizada en KACTUS. Un concepto como
el 833 **no está en ninguno de los tres**, de modo que no entra en ninguna base: aparece
únicamente en el total de deducciones del cuadre.

## El botón de actualización

La aplicación es un solo archivo HTML, de modo que nada le avisa cuando sale una versión
nueva: hay que acordarse de descargarla. Y al revés, nada avisa cuando el archivo de trabajo
quedó más adelantado que el del repositorio. Las dos cosas ya cuestan tiempo real —una
revisión se hizo con un archivo de doce versiones atrás y el hallazgo que reportó ya estaba
corregido—, así que la aplicación ahora lo comprueba sola.

Al abrirse consulta un archivo **`version.json`** de unos cien bytes en el repositorio y
compara su número con el propio. Es una petición de lectura: no se envía nada, y la nómina
sigue sin salir del navegador. La consulta se puede apagar desde la pestaña Parámetros, y
desde ahí también se dispara a mano.

El aviso habla en los dos sentidos, que es lo que lo hace útil:

- **Lo publicado es más nuevo.** En la barra superior sale el botón `↑ Actualizar a la v5.xx`.
  Recarga la página esquivando la caché del navegador, que es la causa de que un `Ctrl + F5`
  a veces no baste. Si hay una prenómina cargada, pide confirmación y guarda antes de
  recargar. Cuando la aplicación se abrió desde el disco, recargar no serviría de nada, así
  que el botón se convierte en un enlace a la página publicada.
- **Lo abierto es más nuevo.** Sale un distintivo ámbar que dice `sin publicar (repo v5.xx)`.
  Ese es el recordatorio de subir `index.html`, `README.md` y `version.json`.
- **Coinciden.** Un distintivo verde que dice `al día`.

Si la consulta no responde —sin red, o el `version.json` todavía sin subir— no pasa nada: no
se dibuja ningún distintivo y la aplicación sigue igual. El estado se puede ver en la pestaña
Parámetros.

**Al publicar hay que subir los tres archivos.** Si sube `index.html` y olvida
`version.json`, la aplicación nueva se servirá a quien entre, pero seguirá diciendo que hay
algo sin publicar. El `version.json` se genera con cada entrega y trae la versión, la fecha y
el último cambio.

## Entregables

**Libro de auditoría en Excel** — once hojas fijas y hasta cinco más según lo que se haya
cargado, todas con fórmulas vivas: al cambiar el SMLMV o la UVT en PARÁMETROS, el libro
entero se recalcula. Incluye una guía metodológica paso a paso, el mapa completo de
conceptos clasificados por naturaleza, la trazabilidad mensual, la tabla de clases de
riesgo de ARL y columnas de contraste que muestran cada base calculada por prototipo y por
el criterio anterior, con su diferencia.

Las hojas que dependen de lo cargado son **CRUCE ESPEJO PILA** y **CONCILIACIÓN PILA**
—requieren la planilla del operador—, **ASIGNACIÓN vs PLANTA** —requiere la
caracterización—, **HISTORIAL RETENCIÓN** —requiere un mes archivado— y **NOVEDADES**, que
solo aparece si las hubo en el período.

La hoja **CRUCE ESPEJO PILA** trae una fila por servidor con el IBC y los aportes que
exige la norma frente a los que liquidó el operador, tomados del archivo cargado, y la
diferencia calculada en el propio libro. El dictamen de conformidad de cada fila se forma
con el IBC, la salud y la pensión; la columna de ARL se deja a la vista aparte, porque en
los días de novedad el operador liquida al 0,000 % y esa diferencia es un hecho por
sustentar, no un error de cálculo.

La hoja **HISTORIAL RETENCIÓN** relaciona a cada servidor cuya retención varió frente al
mes archivado, con los conceptos que cambiaron escritos en una columna —para poder
filtrarlos— y la situación en que quedó cada caso.

**Informe de auditoría en Word** — hallazgos, recomendaciones y calificación bajo
metodología MECI. Va dirigido a la Dirección.

**Relación de casos para la técnica, en Word** — el mismo período visto desde el otro lado:
los casos por aclarar agrupados por tema, cada uno con la norma que lo sustenta y qué
revisar en KACTUS. No califica ni dictamina; es un documento de trabajo. Cada tabla lleva
una columna en blanco para que quien liquida anote si corrigió, si el caso no procede o qué
explica la diferencia, y el documento se devuelve diligenciado. Relaciona también lo que
quedó conforme, para no repetir revisión sobre lo que ya está bien.

**Sustentación técnica de retención, en Word** — el soporte de un caso puntual, con la
depuración paso a paso hasta el cruce del umbral de las 95 UVT. Se genera por servidor
desde la pestaña Retención.

**Libro de diferencias de retención en Excel** — seis hojas, aparte del libro de auditoría,
para una sola cosa: revisar la retención del mes con la del mes anterior al lado. Se baja
con el botón *Diferencias en Excel* de la pestaña Retención.

- **DIFERENCIAS** — los casos en que el cálculo normativo no reproduce lo retenido por
  KACTUS, de mayor a menor diferencia. Es la hoja de trabajo.
- **TODOS LOS SERVIDORES** — la nómina completa en orden alfabético, con y sin diferencia,
  para confirmar que a quien no aparece en la hoja anterior sí se le revisó.
- **CONCEPTOS QUE CAMBIARON** — un renglón por cada concepto del Prototipo 102 que entró,
  salió o cambió de valor frente al mes archivado. Es lo que responde la pregunta que
  siempre llega: por qué a este servidor le retuvieron más que el mes pasado.
- **RESUMEN**, **PARAMETROS** y **CÓMO SE LEE**.

Las dos hojas de detalle llevan treinta y un columnas que recorren la depuración completa:
base del Prototipo 102, aportes obligatorios, renta exenta teórica, tope, renta exenta
aplicada, base gravable, base en UVT, tramo del artículo 383 con su tarifa marginal, lo
esperado, lo retenido y la diferencia. Enseguida vienen las del mes anterior —**retención,
base gravable, variación de una y de otra, y método**— que son las que convierten el libro
en una revisión y no en una foto.

Todo lo calculable va como fórmula contra la hoja PARAMETROS. La tabla del artículo 383
está escrita dentro de la celda, tramo por tramo, con la aproximación al múltiplo de mil
del artículo 577: se puede abrir, seguir y cambiarle la UVT sin creerle nada a la
aplicación. En los servidores por Procedimiento 2 esa columna queda informativa, porque
el porcentaje fijo certificado del artículo 386 manda sobre la tabla.

El libro sale con el filtro puesto en la fila 4 pero sin los paneles inmovilizados: la
librería que escribe el archivo no soporta esa propiedad. Con treinta y un columnas
conviene inmovilizarlos a mano una vez, con el cursor en C5.

**Acta Resumen FO-GD-11** — réplica del formato institucional, con el encabezado del
escudo repetido en todas las páginas.

**Calificación en Excel** — cinco hojas con fórmulas, incluido un plan de mejoras que
calcula estado y avance según las fechas diligenciadas.

## Privacidad

La aplicación funciona por completo en el navegador. **Los datos de nómina nunca se
envían a ningún servidor**: el PDF se procesa localmente y los resultados quedan en el
almacenamiento del propio navegador.

Por eso conviene descargar el respaldo con el botón correspondiente antes de cerrar.

## Uso

1. Abrir el enlace, o descargar `index.html` y abrirlo en el navegador.
2. Elegir el régimen: Empleados Públicos o Trabajadores Oficiales. Cada uno guarda su
   información por separado.
3. En la pestaña Histórico, archivar los meses anteriores. Con eso el IBC del mes
   anterior se aplica solo a los servidores con novedad.
4. Cargar el PDF de prenómina del período.
5. Cargar la planilla PILA. Además del cruce espejo, de ahí sale la tarifa de ARL de
   cada servidor.
6. Cargar el Excel de caracterización de planta de la DTH, para verificar los
   aniversarios de la bonificación por servicios, los retiros del mes y la asignación
   básica; y el acumulado de doce meses si hay servidores por Procedimiento 2.
7. Revisar los hallazgos en Elaborar informe y marcar la casilla de revisión.
8. Atender la verificación previa y generar los documentos.

Funciona sin conexión: todas las librerías están incorporadas en el archivo.

## Caracterización de planta

Se carga el **Excel que produce la Dirección de Talento Humano**, tal como lo entrega. No
hay que convertirlo ni recortarlo: la aplicación localiza las columnas por el texto del
encabezado —CÉDULA, NOMBRE Y APELLIDO, FECHA DE INGRESO, DENOMINACIÓN DEL CARGO, GRADO,
DEPENDENCIA, ESTADO ADMINISTRATIVO, SUELDO, GASTOS DE REPRESENTACIÓN—, de modo que el
archivo sigue sirviendo si se reordenan o se agregan columnas. También lee la hoja de
personal desvinculado con su fecha de retiro.

**Los gastos de representación van en su propia celda.** Son un factor de salario distinto
de la asignación básica (Decreto 1042 de 1978, artículo 42) y KACTUS los liquida en el
concepto 102, aparte del 101. Los dos entran al IBC y a la base prestacional, pero el 102
queda fuera de la base de retención, que es precisamente lo que excluye el Prototipo 102.
Por eso se contrastan por separado. Si en el libro de origen los dos valores vienen
juntos en una celda de texto —«18.249.487 + gastos de representación 881.278»—, la
aplicación los separa: el primer valor como asignación, el segundo como gastos, y lo
reporta al cargar para que se corrija en la fuente.

El libro de la DTH trae sesenta columnas, varias con datos personales sensibles: correo y
teléfono personales, dirección de residencia, RH, EPS, AFP, estrato, grupo étnico,
condición de salud, discapacidad, género y afiliación sindical. **Nada de eso se lee ni se
guarda.** Solo entran las columnas que la auditoría necesita.

Al cargarlo, la aplicación reporta qué leyó y qué le falta: cuántos servidores por
régimen, cuántos registros son vacantes sin cédula, cuántas fechas venían como texto en
lugar de fecha de Excel, y si el libro no trae clase de riesgo de ARL.

De ahí salen cinco controles nuevos en la verificación previa: el régimen de cada servidor
—que **bloquea** si un trabajador oficial aparece en la nómina de públicos o al contrario,
porque la liquidación prestacional no es la misma—, la asignación básica contra el sueldo
registrado, los gastos de representación contra el concepto 102, los servidores de la
prenómina que figuran como desvinculados en el mes, y los que no aparecen ni en la planta
ni entre los retiros.

Como alternativa se admite un CSV con
`Cédula,Nombre,Fecha ingreso,Cargo,Grado,Dependencia,Vinculación,Clase riesgo ARL,Asignación básica,Gastos de representación`,
donde solo las tres primeras columnas son obligatorias y la fecha admite `dd/mm/aaaa` o
`aaaa-mm-dd`.

Las interrupciones del servicio —licencias no remuneradas, suspensiones, comisiones sin
remuneración— se capturan a mano en la misma pestaña, una por línea:

```
4184305 LICENCIA NO REMUNERADA 01/03/2024 15/04/2024
```

Corren el aniversario tantos días como hayan durado, que es lo que define si la
bonificación por servicios se causó o no en el mes auditado.

## Versión

La barra superior muestra la versión a la derecha del indicador de guardado, y la pestaña
Parámetros la trae completa con la fecha y el último cambio. **Si esa versión no coincide
con la del repositorio, el archivo que tiene abierto está desactualizado**: descargue de
nuevo `index.html` y vuelva a abrirlo.

La versión también queda estampada en el pie de los documentos que se generan y en la hoja
INSTRUCCIONES del libro, de modo que de un informe ya entregado se puede saber con qué
versión se produjo. Y queda en el archivo de respaldo.

Versión actual: **v5.27**, del 18 de diciembre de 2026. Último cambio: botón de
actualización en la barra superior, que compara la versión abierta con la publicada en el
repositorio y avisa en los dos sentidos. La v5.26 estampó la versión en el aviso de cruce de
datos, para que una captura de pantalla diga sola con qué archivo se produjo.

En la v5.25 la nota del diagnóstico cuando no se practicó retención dejó de pedir que se
*verifique* si hay certificado de Procedimiento 2, y pasa a decir lo que corresponde —que la
tabla se liquida mes a mes, que el mes en que la base cruza las 95 UVT la retención se causa,
y que sin certificado a la vista es un ajuste a practicar—.

En la v5.24, del 17 de diciembre, sin porcentaje fijo certificado dejó de mostrarse un
guion: la columna de método trae el tramo marginal del artículo 383 marcado como
`P1 · 28% (por defecto)`.

## Parámetros de la vigencia

Se editan en la pestaña Parámetros y quedan guardados. Para 2026: SMLMV $1.750.905,
auxilio de transporte $249.095 y UVT $52.374 (Resolución DIAN 000238 de 2025). Las
tarifas por clase de riesgo de ARL están en la misma pestaña, a título informativo:
quien manda es la planilla o la planta.

## Lo que falta

- Las hojas VERIF. PRESTACIONES, PRESTACIONES (LIQUIDACIÓN) y COMPARATIVO del libro de
  referencia todavía no se generan.
- **El texto de la convención colectiva.** Los parámetros de los seis conceptos
  convencionales están verificados uno por uno contra las once prenóminas, pero la lista
  de factores de la prima de navidad es un resultado estadístico —24 de 32— y los nombres
  de los conceptos siguen sin confirmar. Hacen falta los artículos sobre prima de navidad,
  prima de clima, prima semestral, bonificación por servicios prestados y auxilio de
  alimentación, y el que declare qué pagos no constituyen factor salarial, más el que
  sustente el 8,5 % de incremento frente al 7 % del decreto.
- Cuatro servidores oficiales con vacaciones parciales quedan con diferencias de $20.901 a
  $108.617 en la prima de navidad. Los otros dos quedan en $86 y $1.390.
- La maestra de conceptos de KACTUS: 18 de los 28 códigos de devengo de empleados públicos
  siguen sin confirmar, y los de oficiales tampoco tienen nombre.

## Advertencia

La herramienta apoya el criterio profesional; no lo reemplaza. Antes de fundamentar un
hallazgo o una decisión administrativa, contraste el resultado contra los soportes
documentales.

## Uso del repositorio

Repositorio de uso personal. Los datos contractuales del auditor vienen precargados en
la pestaña Elaborar informe; la cédula y el correo se diligencian una vez y quedan
guardados en el navegador.
