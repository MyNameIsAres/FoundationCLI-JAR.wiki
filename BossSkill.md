# Create a BossSkill class

This command scaffolds a class that extends the BossSkill class from Project Orion. It imports the necessary classes and includes a protected constructor based on the standards from Project Orion.

By convention, we add the word 'Skill' as the prefix. If you omit this prefixfrom the command line, we automatically add it back for you.

## Command
The standard format of this command is: `fo make<bossskill|bskill> <name>`

For example:
`fo make:bskill BossSkillThrow`

## Result

```java
public class BossSkillThrow extends BossSkill {

    public BossSkillThrow () {
        super("throw");
    }

}
```