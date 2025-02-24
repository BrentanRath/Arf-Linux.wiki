# Overview

***

The Arf! Linux Command Engine works in a command-based system. Where each command is its own file, where everything you can import, or is apart from the Command class. The core features of the command are first a single command per file system, which is a system as I might have explained before where each command is its own file that is exported, to keep the code clean and more readable. And to make people understand it a bit better. The second system is the ability to execute code before the command and after the commands execution. Next is the ability to add custom subcommands, and then to have each one of these subcommands have custom parameters. And finally, the system I am still working on is that follow up prompts, where you can input a certain number of fields, letting you control login with each input on what to do next in the flow of the command. The purpose of writing this was because I was feeling motivated and wanted to be lazy later when making commands.
<br><br>
This is split up into 6 parts. The first part is the Command Registration and Executor. This handles all the commands when the server loads, by checking the command files, loading them and making sure they are valid. Then it defines the executors, which is the functions that actually execute the code. It handles some basic session authentication on a per command basis during the registration as well as support for command sessions!
The second part is the Command Class. The command class, well, is a class that holds the structure of the commands that you run. It holds the code for the whole lifecycle of s command, housing most of the code for the Interactive Mode. This is where the actual command authentication, the code for action and parameter verification along with each one of their custom executions.
<br><br>
The third is the Command Phaser, arguably the simplest step of the command system, as it extracts the user input and turns that unto commands, actions and parameters. As well as checking if the number of inputs correlate what was declared in the command file.
The fourth is the Command Files, these are the files themselves where you export a class that extends the Command Class with your own command! I don’t feel like there is really much I have to put here!
<br><br>
The fifth the API Endpoint, which is an express route that is at (/api/command/) for receiving commands that are executed. It is what takes in user input from the client and then passes it along to the Command Phaser for the processing before the command is run. This is where if we want too, we can make even more hardcoded custom logic for certain functions, but we don’t really touch this as it’s more of a pathway for the code, not an assembly line.
<br><br>
The sixth and final core step to the command engine is the Terminal, or if you can even call it that. It is a terminal like interface made with React that mocks a terminal with an input line, and rows above it to simulate lines of text in a normal Command Line Interface (CLI). It uses its own command system to send messages to the backends API Endpoint, which is how commands are executed. As well as this, it holds command history, interaction history, command errors and replies.

***
# Command Creation Guide


***

# Command Registration and Executor.
## Overview
The logic is based in (server/commands.js) in the CommandExecutor class. Here are the steps/flow of the class.
## Command Registration
It reads all the JavaScript files in the command’s directory. Next the process tries to load the Command module from each file creating a new instance of the Command class. Then finally the command in a Map called commands, using the command name as a key for later usage.
### Load Commands Method Source Code
```Javascript
loadCommands() {
        const commandsDir = path.join(__dirname, `commands`);
        console.log(`[CommandExecutor] Loading commands from ${commandsDir}`);

        fs.readdirSync(commandsDir).forEach(file => {
            if (!file.endsWith(`.js`)) return;
            try {
                const CommandClass = require(path.join(commandsDir, file));
                if (typeof CommandClass !== `function`) return;
                const command = new CommandClass();
                this.commands.set(command.name.toLowerCase(), command);
                command.aliases.forEach(alias => this.commands.set(alias.toLowerCase(), command));
                console.log(`[CommandExecutor] Loaded ${command.name}`);
            } catch (error) {
                console.error(`[CommandExecutor] Failed to load ${file}:`, error.message);
            }
        });
    }
```
## Command Execution 
Takes in the command name and parameters and other data from the API endpoint. Then takes in the corresponding command instance that is currently being executed from the commands map. Next it calls the validateParams function with the command map details and its parameters as the call’s parameters. Witch is a function in (server/utils/commandParser.js), which is talked about further down in the documentation. Finally, it checks for the beforeExecute, execute and afterExecute methods. Then it returns the result to the API endpoint. 
### Execute Method Source Code
```JavaScript
async execute(command, params, req, interactionId = null) {
        if (interactionId && this.activeInteractions.has(interactionId)) {
            const interaction = this.activeInteractions.get(interactionId);
            const result = await interaction.command.handleInteractiveInput(command, req);

            if (!result.awaitingInput) {
                this.activeInteractions.delete(interactionId);
            }

            return result;
        }

        const cmd = this.commands.get(command.toLowerCase());
        if (!cmd) throw new Error(`Unknown command: ${command}`);

        if (cmd.isInteractive) {
            const interactionId = Date.now().toString();
            const result = await cmd.startInteractiveMode(req);

            if (result.awaitingInput) {
                this.activeInteractions.set(interactionId, {
                    command: cmd,
                    startTime: Date.now()
                });
                return { ...result, interactionId };
            }
        }

        const validation = validateParams(command, cmd.params, params);
        if (!validation.valid) throw new Error(validation.error);
        await cmd.beforeExecute(req);
        const result = await cmd.execute(params, req);
        await cmd.afterExecute(true);
        return result;
    }
```
## Interactive Command Handling
This part is a little confusing so please stay with me. First when the command execution process starts it checks if the command is an interactive session. Then the CommandExecutor will start an interactive session. Next it generates a unique interactionId and stores the Command instance and session start time in the activeInteractions map. 
<br><br>
For each subsequent input from the user, the CommandExecutor retrieves the Command instance from the activeInteractions map and calls the handleInteractiveInput method.
<br><br>
The handleInteractiveInput method processes the user input and returns a result indicating whether the interactive session is complete or requires further input. Allowing commands to have feedback loops, and much more.
<br><br>
Finally, if the interactive session is complete, the CommandExecutor removes the Command instance from the activeInteractions map ending the interactive command as a basic command’s process would be finished.
<br><br>
The optimizations of this system are a setInterval function that is used to periodically check for and remove stale (An interaction is considered stale if it has been active for longer than the command's interactionTimeout property) interactive sessions from the activeInteractions map.
### Interactive Commands Source Code
```JavaScript
class CommandExecutor {
    constructor() {
        this.commands = new Map();
        this.activeInteractions = new Map();
        this.loadCommands();
        setInterval(this.cleanupStaleInteractions.bind(this), 60000);
    }

    cleanupStaleInteractions() {
        const now = Date.now();
        for (const [id, interaction] of this.activeInteractions) {
            if (now - interaction.startTime > interaction.command.interactionTimeout) {
                this.activeInteractions.delete(id);
            }
        }
    }

    loadCommands() {
        const commandsDir = path.join(__dirname, `commands`);
        console.log(`[CommandExecutor] Loading commands from ${commandsDir}`);

        fs.readdirSync(commandsDir).forEach(file => {
            if (!file.endsWith(`.js`)) return;
            try {
                const CommandClass = require(path.join(commandsDir, file));
                if (typeof CommandClass !== `function`) return;
                const command = new CommandClass();
                this.commands.set(command.name.toLowerCase(), command);
                command.aliases.forEach(alias => this.commands.set(alias.toLowerCase(), command));
                console.log(`[CommandExecutor] Loaded ${command.name}`);
            } catch (error) {
                console.error(`[CommandExecutor] Failed to load ${file}:`, error.message);
            }
        });
    }

    async execute(command, params, req, interactionId = null) {
        if (interactionId && this.activeInteractions.has(interactionId)) {
            const interaction = this.activeInteractions.get(interactionId);
            const result = await interaction.command.handleInteractiveInput(command, req);

            if (!result.awaitingInput) {
                this.activeInteractions.delete(interactionId);
            }

            return result;
        }

        const cmd = this.commands.get(command.toLowerCase());
        if (!cmd) throw new Error(`Unknown command: ${command}`);

        if (cmd.isInteractive) {
            const interactionId = Date.now().toString();
            const result = await cmd.startInteractiveMode(req);

            if (result.awaitingInput) {
                this.activeInteractions.set(interactionId, {
                    command: cmd,
                    startTime: Date.now()
                });
                return { ...result, interactionId };
            }
        }

        const validation = validateParams(command, cmd.params, params);
        if (!validation.valid) throw new Error(validation.error);
        await cmd.beforeExecute(req);
        const result = await cmd.execute(params, req);
        await cmd.afterExecute(true);
        return result;
    }

    getCommands() {
        return [...new Set(this.commands.values())];
    }
}
```
## Related Files
[`server/commands.js`](https://github.com/booboojp/Arf-Linux/blob/main/server/commands.js)
***
### Command Class
The Command class is an abstract base class that defines the structure and lifecycle of a command. It is desinged to be called though external files though the `commandExecutor`. This is mea