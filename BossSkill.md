# Create a BossSkill class

This command scaffolds a class that extends the BossSkill class from Project Orion. It imports the necessary classes and includes a protected constructor based on the standards from Project Orion.

By convention, we add the word 'Skill' as the postfix. If you omit this postfix from the command line, we automatically add it back for you.

## Command
The standard format of this command is: `fo make<bossskill|bskill> <name>`

For example:
`fo make:bskill MagicalSkill`

## Result

```java
public class MagicalSkill extends BossSkill {

    public MagicalSkill() {
        super("Magical");
    }

}
```

## Warning
We don't currently import the BossSkill class. This is going to change in the next version!