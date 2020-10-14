## Misión semanal

El desafío de esta semana esta relacionado con la visión computacional. Consiste en realizar un detector de patos mediante su color y usar OpenCV para procesar las observaciones del Duckiegym.

## Como enfrente el desafío

Primeramente, cuando vi por primera vez el código me sentí un poco abrumado, pero lo que se necesitaba para realizar lo pedido estaba explicado en comentarios dentro del código (fue de mucha ayuda). Para poder obtener el color en HSV busque algunos valores en RGB del pato con la ayuda de Paint para poder encontrar un rango para el reconocimiento. Se lograr encontrar un rango, pero no fue del todo satisfactorio ya que hay partes del pato que se escapaban del rango. 

Como solución a lo anterior habría que seguir intentando con diferentes rangos y conseguir más valores en RGB del pato.
De todas formas, lo anterior no supuso un problema para poder detectar a un pato ya que igual encerraba las figuras encontradas en un rectángulo.

Cabe mencionar que material de apoyo utilizado para este desafío corresponde a la clase 3 y al google colab proporcionado por el equipo docente.

## Aprendizaje

Lograr reconocer patos en un environment virtual (detectar colores).