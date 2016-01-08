You can install Rpbuild 2 as CLI (command line interface). That's something like global installation to all your resource packs. 

You no longer have to manually check for updates and it also simplifies the way, you use rpbuild. 

## How to install rpbuild as CLI?

After downloading any rpbuild's jar file. Run it with the `install` argument. 

```
java -jar rpbuild.jar install
```

After running this command, rpbuild should be successfully installed in it's home folder which is located in your home folder/.rpbuild (folder is hidden).

Then, you no longer need the downloaded jar, you run rpbuild just by typing `rpbuild` into terminal / command line.

## What does the rpbuild supports?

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

----------

Proceed to [configuring your build](https://github.com/dobrakmato/rpbuild/wiki/Configuration).