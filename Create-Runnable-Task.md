### Create a Runnable Task class
This command imports the necessary BukkitRunnable class and creates the standard `run()` method. By convention, we add the 'Task' postfix. If you choose to omit this, it's automatically included for you.

## Command
The standard format of this command is: `fo make:runnable <name>`

For example:
`fo make:runnable runnable MyTask`

## Result
```java

public class MyTask extends BukkitRUnnable {

    @Override
    public void run() {
        
    }

}

```