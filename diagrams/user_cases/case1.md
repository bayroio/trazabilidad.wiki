```mermaid
graph LR;
    A-->B;
    A-->C;
    B-->D;
    C-->D;
    D-->E;
```

```mermaid
gantt
	Title Actividades Version 1
	dateFormat  DD-MM-YYYY
	section Spring 1
	Planeacion de Actividades Version 1     		:a1, 17-02-2020, 7d
	Obtencion de Requerimientos     				:a2, 17-02-2020, 7d
	Identificacion del Proceso	     				:a3, after a1, 3d
	Identificacion de los Participantes				:a4, after a1, 3d
	Definicion de la Arquitectura					:a5, after a1, 4d
	section Spring 2
	Actividad1										:b1, 02-03-2020, 7d
	section Spring 3
	Actividad1										:c1, 16-03-2020, 7d
	section Spring 4
	Actividad1										:d1, 30-03-2020, 7d
```