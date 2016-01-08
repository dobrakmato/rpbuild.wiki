## Obtaining rpbuild

### Download the JAR and run!

1. Download the following JAR: http://ci.matejkormuth.eu/job/rpbuild2/lastStableBuild/eu.matejkormuth$rpbuild/artifact/eu.matejkormuth/rpbuild/2.0/rpbuild-2.0-jar-with-dependencies.jar
2. You are done!

## Run the rpbuild

You will need to have Java 8 installed on your machine. You can run any rpbuild command by executing
```
java -jar rpbuild-2.0-jar-with-dependencies.jar <command> [arguments]
```

## What commands rpbuild supports?

The rpbuild CLI is currently limited to some actions. 

You can run `rpbuild help`, to see all actions. Actions are run either by typing the whole name of action, or just by typing the first letter of action.

> INFO rpbuild [command] [arguments]   
> INFO Commands:   
> INFO  (b)uild [file] - Builds by the specified file.   
> INFO  (c)lear-cache - Clears the local repository.   
> INFO  (i)nstall - Installs / reinstalls the the rpbuild CLI.   
> INFO  (u)pdate - Performs update of rpbuild CLI if available.   
> INFO  (h)elp - Shows help message.   

You can also run any rpbuild command with switches `--verbose`, ...

---------

Proceed to [configuring your build](https://github.com/dobrakmato/rpbuild/wiki/Configuration) or [installing Rpbuild as CLI](https://github.com/dobrakmato/rpbuild/wiki/Rpbuild-2-as-CLI).