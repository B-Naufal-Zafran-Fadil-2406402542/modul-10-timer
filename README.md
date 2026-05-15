# Experiment 1.3: Multiple Spawn and removing drop

## Output
```
Zafran's Machine: hey hey
Zafran's Machine: howdy!
Zafran's Machine: howdy2!
Zafran's Machine: howdy3!
Zafran's Machine: done!
Zafran's Machine: done2!
Zafran's Machine: done3!
(Program hangs and does not exit)
```

## Explanation
### Multiple Spawn
Spawning multiple tasks results in them being executed concurrently. All three "howdy" statements are printed almost immediately after each other because they are queued and then polled by the executor. Since each task has a 2-second delay, they all finish roughly at the same time, printing their respective "done" messages.

### Removing `drop(spawner)`
The program hangs because the `executor.run()` method contains a loop that continues as long as the `ready_queue` can receive tasks: `while let Ok(task) = self.ready_queue.recv()`. 

The `mpsc` channel's `recv()` method will block and wait for new messages as long as there is at least one active sender. By commenting out `drop(spawner)`, we keep an instance of the `Spawner` (which holds a `SyncSender`) alive in the `main` function. Therefore, the receiver in the executor never receives a "disconnected" signal, so it keeps waiting for more tasks indefinitely, even after all spawned tasks have completed. Dropping the spawner explicitly signals that no more tasks will be sent, allowing the executor to exit once the queue is empty.
