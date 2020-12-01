# Developer documentation

## Flujo de medición de tiempos.

1. Cuando se activa un proyecto:
> * Si los stores currentTaskReference y currentTaskStart son != de null
> > 1. Creamos un objeto { start: currentTaskStart, end: Date.now() } y lo añadimos a currentTaskReference
> * En cualquier caso:
> > 1. Establecemos currentTaskStart = Date.now()
> > 1. Establecemos currentTaskReference = a proyectoIniciado.tasks
2. Cuando se detienen todos los proyectos:
> * Si los stores currentTaskReference y currentTaskStart son != de null
> > 1. Creamos un objeto { start: currentTaskStart, end: Date.now() } y lo añadimos a currentTaskReference
> * En cualquier caso:
> > 1. Establecemos currentTaskStart = null
> > 1. Establecemos currentTaskReference = null
3. Para calcular el total de tiempos de un proyecto:
> 1. Declaramos un acumulador = 0
> 1. Recorremos proyecto.tasks
> 1. Para cada objeto en tasks:
> > 1. Calculamos subtotal = item.end - item.start
> > 1. Añadimos al acumulador += subtotal
> Terminado el proceso, acumulador presenta el total de tiempo para el proyecto.

## Store

### Available stores

```
$currentView = <string>                     //Store for router. Component name. Not persistent.

$currentRate = <float>                      //Store for current price rate. Persistent.

$currentTaskStart = <timestamp | null>      //Start time for running task if any. Not persistent.

$currentTaskReference = <taskObject | null>        //Pointer to current project.tasks if any. Not persistent.

$projects = [                               //Array store for projects objects. Persistent.
    {
        name: <string>,                     // Project name.
        rate: <float>,                      // Project rate. Toked from currentRate on project creation/opening.
        tasks: [                            // Array for project finished task objects.
            {
                start: <timestamp>,         // Task start time. Toked from currentTaskStart on task stop.
                end: <timestamp>            // Task end time.
            },
            ...
        ],
        live: <boolean>,                    // Open/close toggle for project.
    },
    ...
]
```

### Stores use example

```JavaScript
<script>
import { currentRate } from './store.js';
$currentRate = 43.51;
</script>
<p>{$currentRate}</p>
```

## Name conventions

Los Archivos de Svelte, comenzaran por mayúscula, si es nombre compuesto, Ambas con mayúscula ejemplos:
(exceptuando main.js o archivos predeterminados de svelte)

			Svelte.svelte------------ SvelteProject.svelte

	main.js
	NewProject.svelte
	App.svelte
	Chonometer.svelte
	Principal.svelte
	Project.svelte
	ProjectList.svelte
	SaveCloseTask.js
	Store.js
	TaskButtom.svelte
	TaskTracker.svelte
	Test.svelte
	

