<html>
<body>
<!--StartFragment-->

patron de diseño flyweight | Patron de diseño estrategy
-- | --
Patron de peso mosca o simplemente patron de peso ligero, trata de ayudar a la eficiencia y el mínimo de recursos necesarios especialmente cuando tienes un grupo de objetos que cumplen características similares, esto ayuda a salvar memoria, es más que todo usado en juegos ,comparte intancias en lugar de crear unas nuevas para objetos similares.Consume más tiempo realizando las búsquedas | Crea una familia de Algoritmos colocar cada uno de ellos en clases separadas e intercambiarlas según su beneficios,Su objetivo principal es permitir que un cliente pueda elegir la estrategia que se utilizará en tiempo de ejecución.Un determinado objeto va a tener un
comportamiento que puede ser simple y siempre el |  
mismo, pero a veces este comportamiento se vuelve |  
más complejo y de acuerdo con las necesidades, |  
cambiante. |  
El patrón Strategy hace que los algoritmos varíen |  
independientemente del cliente que los esté usando. |  
Propone una solución simple basada en un objeto |  
que cambia y cuyo comportamiento es el que se |  
adapta a la circunstancia. |  
Un ejemplo común de uso del patrón Flyweight es en aplicaciones gráficas, donde se tienen muchas entidades gráficas (como puntos, líneas o caracteres) que comparten características similares. Los atributos compartidos, como el tipo de fuente en un carácter o el color de un objeto gráfico, se almacenan en objetos Flyweight, mientras que los atributos específicos de cada instancia, como la posición en la pantalla, se almacenan en el estado extrínseco. |  


<!-- notionvc: fac18b88-6029-41de-a70b-728b057ad49f --><!--EndFragment-->
</body>
</html>

# Patron flyweight

![image](https://github.com/melissagomezgomez/PatronesDise-o/assets/66686067/f3f9d055-abf7-4845-90f1-e5463168b366)
1[image](https://github.com/melissagomezgomez/PatronesDise-o/assets/66686067/cd19938a-67a8-44cc-ac37-edbf75d1bf99)

# Código
Supongamos que tenemos un recetario que contiene recetas que están
en diferentes colecciones como carne; sopas; ensaladas; o en diferentes
categorías como comida italiana; mexicana; argentina; rápidas.

La receta para una hamburguesa podría estar en varias
secciones: americana, carnes, rapidas, etc. Si necesitáramos
tener un objeto receta hamburguesa en cada una de las
colecciones sería muy poco performante y se usaría mucha
memoria.

Entonces, el cliente pide un objeto a la FlyweightFactory, esta se
fija si existe en el caché y en caso contrario crea uno nuevo.
Flyweight comparte el estado de los objetos.
![image](https://github.com/melissagomezgomez/PatronesDise-o/assets/66686067/7633525e-63df-4ba1-8be0-0bac18690c6f)

# Pasos para solucionarlo
- [ ]  Crea la clase **`Comida`** que representará una receta de hamburguesa o cualquier otro tipo de comida. Esta clase tendrá dos atributos: **`tipoCarne`** y **`condimentos`**. **`tipoCarne`** será el estado intrínseco y **`condimentos`** será el estado extrínseco que se pasa al objeto cuando se necesita.

- [ ]  Crear la clase **`ComidaFactory`** Crea la clase **`ComidaFactory`** para gestionar la creación y el almacenamiento en caché de objetos **`Comida`**.
- [ ]  Implementar la clase cliente , en la clase cliente , utiliza comidafactory para obtener y mostrar recetas de hamburguesas

# Patron strategy
![image](https://github.com/melissagomezgomez/PatronesDise-o/assets/66686067/434b1908-2bff-4052-944a-6679d43bd960)

# Código
Supongamos que estamos diseñando una
tienda online y queremos que acepte distintos
medios de pago (tarjeta de crédito, Paypal,
Bitcoin, etc). Un ejemplo de arquitectura con
Strategy sería el siguiente.

![image](https://github.com/melissagomezgomez/PatronesDise-o/assets/66686067/1d6a247d-2218-4fb4-8eae-23186521c433)




