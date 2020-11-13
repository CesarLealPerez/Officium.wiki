# Developer documentation

## Store

### Available stores

```JavaScript
$currentView = <string>                     //Store for router. Component name. Not persistent.

$currentRate = <float>                      //Store for current price rate. Persistent.

$currentTaskStart = <timestamp or null>,     //Start time for running task if any. Not persistent.

$currentTaskReference = <taskObject or null>,       //Pointer to current task if any. Not persistent.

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