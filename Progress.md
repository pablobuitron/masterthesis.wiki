# Avances
Aquí se irán mostrando los avances de este proyecto.
Se comienza con la lectrura y recopilación de bibliografía.
A continuación se señalan las referencias y sus respectivas descripciones.

# Paper principal:
El primer paper es básicamente el manual de Corsika, se puede encontrar en la siguiente dirección: https://www.iap.kit.edu/corsika/70.php

La documentación en este escrito indica los parámetros (de forma general) que deseamos cambiar y estudiar. En particular nos fijamos en la sección **3.5.14 EFIELD Option**:

El párrafo describe la opción EFIELD en CORSIKA, un software para simular las cascadas atmosféricas producidas por partículas de alta energía. Esta opción tiene en cuenta los efectos de los campos eléctricos atmosféricos en el movimiento de las partículas cargadas de la cascada, lo que puede afectar su dirección, velocidad y aceleración. Esta opción no afecta la componente electromagnética de la cascada calculada con las fórmulas analíticas NKG, y solo debe usarse si la componente electromagnética se trata con los métodos EGS4. El usuario debe especificar la forma y la función del campo eléctrico en el archivo elfield.c o efield.f, y se proporciona una plantilla con campo eléctrico cero en el subdirectorio src/. El párrafo también hace referencia a la Ref. [53] para más detalles sobre la opción EFIELD.



## Paper relacionado:
La referencia [53] apunta al paper "Monte Carlo simulations of air showers in
atmospheric electric fields" que se puede encontrar en: https://publikationen.bibliothek.kit.edu/1000028191

Este artículo presenta una actualización del software CORSIKA que permite simular cascadas atmosféricas en presencia de campos eléctricos atmosféricos.

La opción EFIELD de CORSIKA tiene en cuenta la influencia de los campos eléctricos en la trayectoria de las partículas cargadas de la cascada. Dependiendo de la dirección del campo eléctrico en relación con la dirección de la partícula cargada, la partícula puede ser desviada, acelerada o ralentizada. Esta opción es importante para estudiar las interacciones de las partículas cargadas con los campos eléctricos en la atmósfera, que pueden tener efectos significativos en la propagación de la cascada y en la distribución de energía de las partículas.

La nueva actualización de CORSIKA permite no solo tener en cuenta los efectos de los campos eléctricos en los electrones y positrones, sino también en las partículas muónicas y hadrónicas cargadas. El usuario debe especificar la forma y la función del campo eléctrico en el archivo elfield.c o ef ield.f. En la subrutina, se explican las variables utilizadas y su definición.

El artículo también detalla cómo se puede obtener la versión de CORSIKA con la opción EFIELD activada. El usuario debe seleccionar esta opción al extraer el código FORTRAN del archivo fuente.

Los autores del artículo validan la opción EFIELD de CORSIKA con simulaciones de cascadas atmosféricas en presencia de campos eléctricos en diferentes condiciones. Comparan los resultados de las simulaciones con mediciones experimentales y encuentran una buena concordancia. Además, realizan un análisis detallado de los efectos de los campos eléctricos en la cascada, incluyendo la distribución de energía y el perfil temporal de la cascada.

### Sección 4. How to specify the Electric Field
El texto se refiere a la subrutina elfield.c, que define la dependencia funcional de la intensidad del campo eléctrico en las coordenadas del espacio. Esta subrutina debe estar escrita en lenguaje C y se utiliza en conjunto con el programa CORSIKA para simular cascadas de partículas atmosféricas. El programa ofrece un ejemplo de subrutina con un campo eléctrico igual a cero como base para que el usuario pueda modelar su propio campo eléctrico.

Para modificar la subrutina, solo se necesita un editor de texto. Al configurar e instalar el programa CORSIKA, se compilará automáticamente la subrutina elfield.c y se vinculará con el programa si se selecciona la opción EFIELD.

Al llamar a la subrutina elfield.c desde la subrutina ELECTR, se transmiten las variables de entrada x, y, y z, que representan la posición en la que se calcularán las componentes del campo eléctrico. Las variables x e y se refieren a la intersección del eje de la cascada con el nivel más bajo de observación, mientras que el punto cero de la coordenada z se define en el nivel del mar.

La subrutina elfield.c devuelve las componentes del vector de intensidad del campo eléctrico en V/cm. El usuario puede definir cualquier forma funcional de la dependencia de la intensidad del campo eléctrico en las coordenadas del espacio.

Es importante tener en cuenta que el campo eléctrico en la atmósfera generalmente se debe a condiciones climáticas, tormentas eléctricas, etc. Por lo tanto, el campo eléctrico no se extiende a la estratosfera. Si se define un campo eléctrico en la subrutina elfield.c, el usuario es responsable de garantizar que no quede ninguna diferencia de potencial eléctrico entre la parte superior de la atmósfera (entrada de la partícula primaria en la atmósfera) y el nivel del suelo. Además, si el campo eléctrico se extiende hasta el borde de la atmósfera, se pueden producir procesos de avalancha irreales en las primeras etapas del desarrollo de la cascada debido a la ganancia de energía excesiva.

### Sección 3. Modifications of the subroutine ELECTR.

La subrutina ELECTR es una parte del código de CORSIKA que se encarga de calcular la cantidad de partículas secundarias producidas por la lluvia atmosférica en un punto determinado del espacio. Esta subrutina toma en cuenta la presencia de campos eléctricos atmosféricos y su influencia en la propagación de las partículas cargadas.

La subrutina recibe las coordenadas x, y, y z del punto en el que se está calculando la cantidad de partículas secundarias y, con base en esto, se determina el valor de la componente eléctrica del campo en ese punto.

Se menciona que la subrutina también toma en cuenta la curvatura de la Tierra y la altitud a la que se encuentra el punto en cuestión, ya que esto afecta la magnitud del campo eléctrico. Además, se indica que se deben tomar precauciones para evitar que se genere una diferencia de potencial eléctrico entre la atmósfera y la superficie terrestre, lo que podría generar efectos no realistas en la simulación.

Finalmente, se menciona que la subrutina ELECTR debe ser modificada para incluir los efectos de los campos eléctricos atmosféricos y se proporcionan detalles técnicos sobre cómo hacerlo. En general, la sección 3 proporciona información detallada sobre cómo se implementó el cálculo de los campos eléctricos en el modelo de simulación CORSIKA.

## Paper relacionado:

Ya se han realizado simulaciones Monte Carlo de lluvias en presencia de campos eléctricos, el paper "Monte Carlo simulations of air showers in
atmospheric electric fields" que se puede encontrar en: https://arxiv.org/pdf/0910.5268.pdf  describe la implementación de un modelo de simulación Monte Carlo de cascadas atmosféricas en presencia de campos eléctricos atmosféricos.

En primer lugar, el artículo introduce la importancia de los campos eléctricos atmosféricos en la propagación de las cascadas atmosféricas producidas por partículas de alta energía. La presencia de estos campos puede afectar la trayectoria de las partículas cargadas de la cascada, lo que a su vez puede afectar la distribución de energía y la forma de la cascada.

A continuación, el artículo describe la implementación del modelo de simulación, que se basa en el software CORSIKA. El modelo tiene en cuenta los efectos de los campos eléctricos en las partículas cargadas de la cascada, incluyendo electrones, positrones, muones y hadrones cargados. Los autores explican cómo se especifica la forma y la función del campo eléctrico en el archivo elfield.c o ef ield.f, y proporcionan una plantilla de la subrutina con campo eléctrico cero.

Los autores validan el modelo de simulación realizando simulaciones de cascadas atmosféricas en diferentes condiciones de campo eléctrico. Comparan los resultados de las simulaciones con mediciones experimentales y encuentran una buena concordancia. Además, realizan un análisis detallado de los efectos de los campos eléctricos en la cascada, incluyendo la distribución de energía y el perfil temporal de la cascada.

El artículo también discute las implicaciones de los resultados de la simulación para la detección de partículas de alta energía en experimentos de detección de rayos cósmicos. Los autores destacan que la presencia de campos eléctricos atmosféricos puede afectar la distribución de energía de las partículas cargadas en la cascada, lo que a su vez puede afectar la eficiencia de detección de los experimentos.

En conclusión, el artículo presenta un modelo de simulación Monte Carlo de cascadas atmosféricas en presencia de campos eléctricos atmosféricos, que se implementa en el software CORSIKA. Los autores validan el modelo con simulaciones y mediciones experimentales, y discuten las implicaciones de los resultados de la simulación para la detección de partículas de alta energía. El modelo de simulación puede ser útil para mejorar la comprensión de las interacciones de las partículas cargadas con los campos eléctricos en la atmósfera y para mejorar la precisión de los experimentos de detección de rayos cósmicos.




