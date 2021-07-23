# How to use this project?

Create a file in your main project directory called `foundation.yml`. This is a configuration file that maps to different folders in our project. 
The key `project_path` expects the package name of your project. All of the other key values are subfolders of that project. 

It's important that you first add a respective key and value before using a command. For example, if you try to use `fo make:cmd TestCommand`, without having the `command_location` key set with a value, you will get an error. 

The FoundationCLI package contains a default `foundation.yml` file. In a future version of this project, this file will be used to create default or 'fallback' paths.

![Imgur Image](https://imgur.com/Y3Yzt9v.jpg)

_This is an example of where the `foundation.yml` file should be placed._

## Example foundation.yml
```yaml

project_path: org/geminicraft/betterclaims
command_location: /command
quest_location: /quest/models
```

## A complete list of possible keys can be found here.
### Key-Value examples
| Key name                        | Commands using this path   | 
| -------------                   | -------------              |
| project_path                    |                            | 
| command_location                | `make:command`             |
| conversation_location           | `make:prompt` & `make:conv`|
| listener_location               | `make:listener`            |
| enchant_location                | `make:enchantment`         |
| database_location               | `make:database`            | 
| rank_location                   | `make:rank`                |
| quest_location                  | `make:quest`               |
| player_class_location           | `make:class`               |
| boss_location                   | `make:boss`                |
| boss_skill_location             | `make:bskill`              |
| npc_location                    | `make:npc`                 |
| player_cache_location           | `make:cache`               |

## Commands
FoundationCLI has a big list of commands. You can start off by typing the alias you set in your `bashrc` file. 

### Help options
Each command has a respective 'help argument'. Type out the command and add the argument `-h` at the end.

## Warning
An incorrect key or value pair may throw an error. How the error is handled is to be improved in a future update.