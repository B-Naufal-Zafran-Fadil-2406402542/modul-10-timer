# Experiment 1.2: Understanding how it works.

## Output
```
Zafran's Machine: hey hey
Zafran's Machine: howdy!
Zafran's Machine: done!
```

## Explanation
The output "hey hey" appears before "howdy!" because `spawner.spawn` asynchronously schedules the task by sending it to the `ready_queue`. At the point of `spawner.spawn`, the task is merely queued and not yet executed. The main thread continues to the next line, which is `println!("Zafran's Machine: hey hey")`. 

Only after the spawner is dropped and `executor.run()` is called does the executor start pulling tasks from the queue and polling them. This is when the spawned task actually begins execution, printing "howdy!", waiting for 2 seconds, and finally printing "done!".
