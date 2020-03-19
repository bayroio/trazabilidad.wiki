# Trazabilidad: Un caso de estudio

## Objetivo
Crear un sistema basado en Blockchain que permita realizar el tracking de productos agropecuarios a traves de sus distintos participantes y procesos que le permitan a los productores, distribuidores y al consumidor final tener certeza sobre la calidad e historia de sus productos.

## ¿Y que es el tracking?

El Tracking o "Monitoreo" es el proceso por el cual se monitorea cada paso en la vida de un recurso, sus movimientos y almacenaje con el fin de saber su localización en un determinado momento, asi como la historia de dicho recurso.

## Antecedentes

México es un país con gran diversidad ambiental, lo que le permite tener potencial para la agroindustria en diferentes Estados del país. El desarrollo del Centro de Innovación Industrial para Agronegocios de la Región Noroeste (CII), responde a la demanda y necesidades de expansión de mercado y aprendizaje del sector en la región. Además, de tener un gran potencial competitivo y económico.

La agroindustria representa una actividad económica millonaria en la región noroeste de México, conformada por los estados de Sonora, Sinaloa, Baja California, Baja California Sur, Durango y Chihuahua, así como la frontera con EE.UU.  

Debido a su dinamismo, la región noroeste es un polo de atracción para trabajadores de todo el país por su alto grado de organización e infraestructura tecnológica. Lo que se refleja en las diferentes redes de valor, en la existencia de asociaciones de agricultores, asociaciones ganaderas locales y regionales, módulos de riego, sociedades cooperativas, cajas de ahorro, así como la utilización de altas tecnologías en los procesos de cultivo.

El Centro de Innovación Industrial para Agronegocios de la Región Noroeste (CII) está vinculado directamente a las vocaciones estatales de Sinaloa, Sonora y Baja California y Baja California Sur manifestadas en el Mapa de Industrias Clave del INADEM: agroindustrial, logístico y TIC. Así mismo, el CII articulará la oferta tecnológica y la demanda industrial de soluciones y servicios de innovación, empresariales y tecnológicos, para la transformación digital de un sector clave para la región. 

El CII mejorará la eficiencia en el proceso de exportación, analizarán y propondrá mejoras a instrumentar en los procesos para agilizar los trámites y requerimientos de información que deben de presentar los exportadores ante las diversas autoridades, así como la vinculación de normas entre dependencias. Dichas mejoras, permitirán disminuir los costos de operación en que incurren los exportadores, reducir los tiempos de exportación, preservar la cadena de frío, así como incrementar la vida de anaquel de los productos, lo cual redundará en mayores beneficios económicos y mayor bienestar para todos los participantes de la cadena de exportación.

El Centro será un espacio de co-creación para la industria, emprendedores, gobierno y academia del sector agroindustrial, donde se pretende diseñar y desarrollar servicios especializados, a través de infraestructura compartida, capacitaciones especializadas y servicios de inteligencia de negocios basados en la implementación de plataformas, monitoreo de productos, comercialización. Así como de materia sanitaria, procedimental y de cumplimiento normativo, basados en tecnologías blockchain, inteligencia artificial, business intelligence, big data, imágenes satelitales y sistemas de información geográfica, de tal forma que con su integración a través de plataformas tecnológicas, permita dotar de herramientas para mejorar la toma de decisiones de los exportadores y de las asociaciones de productores del sector agroindustrial y generar reconversión de la producción primaria del sector.

## El Reto

El proyecto comenzo con tres productos a considerar

- Trigo
- Maiz
- Jitomate

Cada uno de estos recursos tiene distintos procesos, con distintos actores durante su viaje desde la seleccion de la semilla hasta que llega a la bolsa del super del consumidor final o a la fabrica donde son utilizados como materia prima, a este conjunto de procesos le llamaremos apartir de este punto "Vida del Producto" o VDP.

La VDP es diferente entre los distintos productos e inclusive la VDP de dos lotes del mismo producto pueden ser distintos entre si, en el siguiente diagrama se ejemplifica un escenario hipotetico de los distintos procesos que puede tener un recurso:

```mermaid
graph LR;
    A-->B;
	B-->C;
	B-->D;
	B-->E;
	C-->F;
	C-->H;
	F-->G;
	H-->G;
	D-->I;
	I-->J;
	E-->K;
	K-->L;
	G-->M;
	J-->M;
	M-->N;
	L-->O;
	A((Inicio));
	N((Fin1));
	O((Fin2));	
```

Como podemos ver en este escenario, el recurso en cuestion puede seguir distintos caminos desde su inicio hasta el fin de su camino, el Tracking tiene la responsabilidad de responder las siguientes preguntas

- ¿Donde esta el recurso en este momento?
- ¿Cual es la historico del recurso hasta este punto del proceso?

## La Solucion

Aprovechando las virtudes de Blockchain se desarrollara una serie de Smart Contracts para llevar a cabo distintas funcionalidades a lo largo de la VDP, desde la compra de Tokens ERC721, hasta el transpaso y actualizacion de los mismos.

### El Token 721

La sangre misma de la solucion es el desarrollo de un Token no fungible basado en el estandar ERC721, dicho Token sera la representacion digital de un recurso en el mundo real.

```bash
Para este momento no se ha terminado de definir si existira un unico Token que englobe todos los tipos de productos disponibles o habra varios Tokens, uno por cada producto diferente, el resto del documento lo hare bajo la premisa del segundo escenario
```

El Token funcionara para registrar la historia del recurso, desde las personas que interactuaron con el, la localizacion geografica del mismo, la hora en la cual dichas interacciones sucedieron, el peso del producto.

Igualmente contara con funciones que permitan leer los datos e historial del mismo por cualquier persona, para facilitar que esta informacion sea publica, garantizando la transparencia del proceso.

### Los Smart Contracts

Los Smart Contracts son un componente primordial en cualquier solucion real basada en Blockchain, y son los encargados de automatizar muchas de las tareas a realizar, asi como de implementar la logica del negocio.

Para la solucion de trazabilidad, seran los responsables de crear los Tokens ERC721, al igual de manejar las reglas que controlaran el pase de los mismos entre los distintos actores durante la VDP, igualmente controlaran el flujo de otro tipo de Token basado en el ERC20 para el derecho de usos de servicios que proporcionara la plataforma, mas sobre esto se explicara en otro documento.

Para esto existira un Super Contrato llamado CIIAN (Tentativamente) que contendra las propiedades y eventos comunes entre todos los tipos distintos de recursos posibles, de este heredaran otros Contratos que representaran cada uno de los distintos Tokens ERC721, cada uno de estos con las caracteristicas particulares que los hacen diferentes entre cada uno de ellos.

```mermaid
graph TB;
    A-->B;
	A-->C;
	A-->D;
	A((CIIAN));
	B((Trigo));
	C((Maiz));
	D((Jitomate));
	classDef color fill:#0AF;
	classDef color2 fill:#5F0;
    class A color;
    class B color2;
    class C color2;
    class D color2;
```

### El QR

Para nuestra solucion se desea utilizar los estandares ya establecidos por la organizacion [GS1](https://www.gs1mexico.org/es/) como base para hacer que la transaccion entre la forma actual de hacer las cosas hacia un tracking activo dentro del blockchain sea lo mas transparente y sencillo posible para todos los actores participando. Ademas de la generacion del QR el cual se creara usando los estandares de GS1, se usaran otras herramientas puestas de manera abierta, publica e internacional como es el uso de:

- PLU Code: Es un codigo numerico de 4 o 5 digitos usado principalmente para el registro de frutas y verduras pertenecientes a un grupo de producto de determinado tamaño y variedad. Tipicamente aparece en la forma de una pequeña etiqueta.

### El Proceso

El flujo del proceso comienza cuando el productor que desea hacer uso del servicio de Tracking compra en la plataforma un Token ERC721 correspondiente al producto que desea monitorear, una vez hecho esto captura las caracteristicas del mismo y procede a cosechar el producto, cada vez que el producto cambiar de manos de un actor al otro, el Token ERC721 es igualmente pasado por la cuenta de cada actor y se hace una actualizacion en el estado del Blockchain.

Este cambio de estado modifica la historia del Token ERC721 el cual conserva una memoria permanente e incorruptible de los actores por los cuales a pasado, las circunstancias en las que se hizo lo mismo, la hora y otras caracteristicas deseables a ser monitoreadas. Este cambio es hecho en tiempo real y los cambios son visibles para todos los actores con capacidad de participar en el Blockchain, permitiendo asi que todos y cada uno de los actores o interesados monitoreen el estado actual asi como la historia de la VDP del recurso. El resultado final es una fotografia detallada de la historia del producto.

En el siguiente diagrama podemos ver la historia de un recurso que explora una ruta de inicio al fin

```mermaid
graph LR;
    A-->B;
	B-->C;
	B-->D;
	B-->E;
	C-->F;
	C-->H;
	F-->G;
	H-->G;
	D-->I;
	I-->J;
	E-->K;
	K-->L;
	G-->M;
	J-->M;
	M-->N;
	L-->O;
	A((Inicio));
	N((Fin1));
	O((Fin2));
	classDef ruta fill:#f96;
    class A ruta;
    class B ruta;
    class C ruta;
    class H ruta;
    class G ruta;
    class M ruta;
    class N ruta;
```

Si quisieramos ver el historial del Token que recorrio ese camino veriamos el detalle de los actores que intervinieron en cada paso por el recorrido de

	- Inicio > B > C > H > G > M > Fin1

Igualmente podriamos ver los detalles que quisieramos determinar gracias a los Smart Contracts tales como 

- ¿Cuanto tiempo estuvo mi recurso en el paso H?
- El nombre de la persona que recibio en el paso C
- La hora exactaen que llego el recurso en el paso M

## Los Actores

TBA

## Los Productos

Actualmente los productos a considerar son

- Maiz blanco
- Frijol pinto
- Frijol negro
- Frijol peruano
- Trigo cristalino
- Sorgo
- Carne bovino
- Carne porcino
- Tomate Saladette
- Limon persa
- Nuez
- Garbanzo

## Los Supuestos

Para el desarrollo y uso de nuestra solucion se requiere que exista una infraestructura Blockchain funcionando.

Se requiere que cada actor que participa dentro de la cadena de suministro tenga los medios necesarios para comunicarse con el blockchain atraves de los distintos portales y APIs que se expondran como parte de la solucion integral

Es necesario igualmente que a estos actores se les de la capacitacion y asesoria necesaria para utilizar de manera optima la solucion, el punto mas vulnerable del sistema de Tracking asi como de cualquier solucion basada en Software es el componente humano, el perfecto entendimiento de la solucion por parte de aquellos que haran uso del mismo garantizara que la informacion sea confiable y actualizada.

```bash
Todos los nombres en este documento son tentativos y pueden modificarse durante el avance del proyecto, se recomienda que un equipo de Marketing determine estos.
```

## Entregables

Haciendo a un lado el aspecto Blockchain de la solucion, tambien se tiene que considerar los entregables no Blockchain que permitan a los demas componentes de la solucion el consumir la informacion almacenada en el Blockchain, asi como hacer consultas y actualizaciones a los Tokens ERC721, para esto se tiene contemplado la construccion de una serie de APIs y Oraculos que sirvan como el puente para la transportacion de datos entre los sistemas Offchain y los componentes Blockchain.