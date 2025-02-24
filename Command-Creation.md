# YSWS Command System Guide

This document provides a comprehensive guide to our terminal-based web application command system. It covers how to create new commands, both standard and interactive, with detailed explanations and code samples to ensure clarity for team members integrating new commands.

## Table of Contents

- [Overview](#overview)
- [Command Class Structure](#command-class-structure)
- [Creating Standard Commands](#creating-standard-commands)
- [Creating Interactive Commands](#creating-interactive-commands)
- [Command Parameters and Validation](#command-parameters-and-validation)
- [Advanced Use Cases](#advanced-use-cases)
- [Examples](#examples)
- [Error Handling and Debugging](#error-handling-and-debugging)
- [Testing](#testing)
- [Performance and Security Guidelines](#performance-and-security-guidelines)
- [Troubleshooting](#troubleshooting)
- [Advanced Examples and Extensions](#advanced-examples-and-extensions)
- [Project Structure and Deployment](#project-structure-and-deployment)

## Overview

Our command system is built around a base `Command` class located in the `server/utils/Command.js` file. Each command is implemented as a class that extends this base class. The system supports both standard and interactive commands. Commands are loaded dynamically from the `server/commands` folder at startup, and the `CommandExecutor` in `server/commands.js` manages command execution, interactive sessions, and parameter validation.

## Command Class Structure

All commands must extend the base class. The base class defines:

- **Properties**:
	- `name`: Command identifier.
	- `aliases`: Alternative names for the command.
	- `params`: List of expected parameters for the command.
	- `requiresAuth`: Determines if authentication is required.
	- `description`: A brief description of the command.
	- `isInteractive`: Determines if the command supports interactivity.
	- `interactionTimeout`: Time (in ms) before an interactive session expires.

- **Methods**:
	- `beforeExecute(req)`: Invoked before command execution; handles authentication.
	- `execute(params, req)`: The main command logic.
	- `afterExecute(success)`: Cleanup routine after execution.
	- `startInteractiveMode(req)`: Used to start an interactive session. Returns a prompt and timeout information.
	- `handleInteractiveInput(input, req)`: Processes subsequent inputs in interactive commands.

## Creating Standard Commands

When creating a new command file under `server/commands`, follow these steps:

1. Extend the `Command` class.
2. Define the required properties within the constructor. Use aliases if needed.
3. Implement the `execute` method with proper parameter handling.
4. Optionally override `beforeExecute` and `afterExecute` for any additional logic.

### Example:

```JavaScript
class SampleCommand extends Command {
	constructor() {
		super({
			name: `sample`,
			aliases: [`s`],
			params: [`data`],
			requiresAuth: true,
			description: `A sample command example.`
		});
	}

	async execute(params, req) {
		const [data] = params;
		if (!data) return { success: false, result: `Missing parameter: data` };
		// Process the command...
		return { success: true, result: `Processed: ${data}` };
	}
}

module.exports = SampleCommand;
```

## Creating Interactive Commands

Interactive commands differ in that they maintain a session and require multiple inputs from the user. To create an interactive command:

1. Set the `isInteractive` property to `true` in the constructor.
2. Override the `startInteractiveMode` method if you want to customize the initial prompt.
3. Implement the `handleInteractiveInput` method to manage subsequent inputs.

### Interactive Flow Explanation

- **Start Interactive Session**: The command executor calls `startInteractiveMode(req)` which returns an object with `awaitingInput`, `prompt`, and `timeout` properties. This initiates an interactive session and assigns an `interactionId`.

- **Subsequent Inputs**: When additional input is provided, `handleInteractiveInput(input, req)` is called. The command should process the input and determine if more input is required.

- **Completion**: Once the interactive input handling is complete (i.e. `awaitingInput` is false), the session is removed from the active interactions map.

### Example:

```JavaScript
class InteractiveCommand extends Command {
	constructor() {
		super({
			name: `interactive`,
			aliases: [`i`],
			params: [],
			description: `An interactive command example.`,
			isInteractive: true,
			interactionTimeout: 300000
		});
	}

	getNextPrompt() {
		if (!this.interactiveState || this.interactiveState.step === 0) {
			return `Enter first parameter:`;
		}
		return `Enter second parameter:`;
	}

	nextStep(input) {
		if (this.interactiveState.step === 0) {
			this.interactiveState.data.first = input;
			this.interactiveState.step++;
			return { awaitingInput: true, prompt: this.getNextPrompt(), timeout: this.interactionTimeout };
		}
		this.interactiveState.data.second = input;
		return { awaitingInput: false, result: `Data received: ${this.interactiveState.data.first} & ${input}` };
	}

	async handleInteractiveInput(input, req) {
		if (!this.interactiveState) {
			throw new Error(`Interactive session not started`);
		}
		return this.nextStep(input);
	}

	async execute(params, req) {
		// Fallback execution if run in non-interactive mode
		return { success: false, result: `This command requires interactive mode` };
	}
}

module.exports = InteractiveCommand;
```

## Command Parameters and Validation

Each command defines the parameters it expects in the `params` property. The system validates the number of parameters before executing the command. If an expected parameter is missing, the command throws an error. To ensure robust commands:

- Include clear error messages for missing parameters.
- Validate and sanitize inputs within your `execute` or `handleInteractiveInput` methods.

## Advanced Use Cases

### Subcommands / Actions

Some commands work as multi-action commands. For instance, the `YSWS` command supports actions like `create`, `search`, and `list`. In such cases:

- The first parameter typically denotes the action, and subsequent parameters are action-specific.
- Use a switch or early-return style with inverted conditions to avoid deep nesting.

#### Sample Snippet:

```JavaScript
async execute(params, req) {
	const [action, ...rest] = params;
	if (!action) return { success: false, result: `Action is required` };

	if (action === `create`) {
		if (rest.length < 2) return { success: false, result: `Usage: create <title> <description> [tags...]` };
		// Create logic here...
		return { success: true, result: `Created project` };
	}

	if (action === `list` || action === `search`) {
		// Validation and processing...
		return { success: true, result: `List of projects` };
	}

	return { success: false, result: `Unknown action: ${action}` };
}
```

### Combining Interactive with Subcommands

It is possible for a command to support both direct actions and interactive sessions. For example, if a user omits required parameters, the command may fallback to interactive mode to gather them. In such cases:

- Check for parameters in the `execute` method.
- If missing, initiate interactive mode via `startInteractiveMode`.

#### Example Concept:

```JavaScript
async execute(params, req) {
	if (params.length === 0) {
		return await this.startInteractiveMode(req);
	}
	// If parameters provided, handle as usual...
}
```

## Additional Custom Use Cases

Beyond the basic command functionalities, our system supports creative, complex use cases. The following sections illustrate some unique implementations that demonstrate the versatility of the command system.

### 1. Interactive Voting Command

This command allows users to vote on projects interactively. It gathers a vote and a comment in a two-step process. Using inverted conditions to reduce nesting, the command first prompts for a vote value and then asks for an optional comment before finalizing the vote.

#### Concept & Code Example:

```JavaScript
class VoteCommand extends Command {
	constructor() {
		super({
			name: `vote`,
			aliases: [`v`],
			params: [],
			description: `Interactively cast a vote on a project.`,
			isInteractive: true,
			interactionTimeout: 180000
		});
	}

	getNextPrompt() {
		if (!this.interactiveState || this.interactiveState.step === 0) {
			return `Enter vote (1-5):`;
		}
		return `Optional comment (press enter to skip):`;
	}

	nextStep(input) {
		if (this.interactiveState.step === 0) {
			const vote = parseInt(input.trim());
			if (!vote || vote < 1 || vote > 5) {
				return { awaitingInput: true, prompt: `Invalid vote. Enter a number between 1 and 5:` };
			}
			this.interactiveState.data = { vote };
			this.interactiveState.step++;
			return { awaitingInput: true, prompt: this.getNextPrompt(), timeout: this.interactionTimeout };
		}
		this.interactiveState.data.comment = input.trim();
		return { awaitingInput: false, result: `Vote recorded: ${this.interactiveState.data.vote} with comment: ${this.interactiveState.data.comment || 'None'}` };
	}

	async handleInteractiveInput(input, req) {
		if (!this.interactiveState) throw new Error(`Interactive session not initiated`);
		return this.nextStep(input);
	}

	async execute(params, req) {
		// Fallback for non-interactive execution
		return { success: false, result: `Please use interactive mode for voting.` };
	}
}

module.exports = VoteCommand;
```

#### Full Command Example:

Place this file as `server/commands/VoteCommand.js`. The command guides the user through input validation for vote value and an optional comment, ensuring clear feedback and minimal nesting using early returns.

---

### 2. Conditional Workflow Command

This command demonstrates a complex multi-step workflow that adapts based on previous answers. It can be used for setting up detailed project workflows or gathering conditional inputs.

#### Concept & Code Example:

```JavaScript
class WorkflowCommand extends Command {
	constructor() {
		super({
			name: `workflow`,
			aliases: [`wf`],
			params: [],
			description: `Configures a project workflow with conditional steps.`,
			isInteractive: true,
			interactionTimeout: 300000
		});
	}

	getNextPrompt() {
		const { step, data } = this.interactiveState;
		if (step === 0) return `Select workflow type (basic/advanced):`;
		if (step === 1 && data.type === `advanced`) return `Enter number of approval steps:`;
		if (step === 1 && data.type === `basic`) return `Enter project deadline (YYYY-MM-DD):`;
		if (step === 2 && data.type === `advanced`) return `Enter description for approval step ${data.stepsCompleted + 1}:`;
		if (step === 2 && data.type === `basic`) return `Workflow configuration complete.`;
		return `Enter next input:`;
	}

	nextStep(input) {
		const { step, data } = this.interactiveState;
		if (step === 0) {
			const type = input.trim().toLowerCase();
			if (type !== `basic` && type !== `advanced`) return { awaitingInput: true, prompt: `Invalid type. Enter either 'basic' or 'advanced':` };
			this.interactiveState.data = { type, stepsCompleted: 0 };
			this.interactiveState.step++;
			return { awaitingInput: true, prompt: this.getNextPrompt(), timeout: this.interactionTimeout };
		}
		if (step === 1 && data.type === `advanced`) {
			const steps = parseInt(input.trim());
			if (!steps || steps < 1) return { awaitingInput: true, prompt: `Enter a valid number of steps (min 1):` };
			this.interactiveState.data.totalSteps = steps;
			this.interactiveState.data.approvalSteps = [];
			this.interactiveState.step++;
			return { awaitingInput: true, prompt: this.getNextPrompt(), timeout: this.interactionTimeout };
		}
		if (step === 1 && data.type === `basic`) {
			this.interactiveState.data.deadline = input.trim();
			return { awaitingInput: false, result: `Basic workflow set with deadline ${data.deadline}` };
		}
		if (step === 2 && data.type === `advanced`) {
			this.interactiveState.data.approvalSteps.push(input.trim());
			this.interactiveState.data.stepsCompleted++;
			if (this.interactiveState.data.stepsCompleted < this.interactiveState.data.totalSteps) {
				return { awaitingInput: true, prompt: this.getNextPrompt(), timeout: this.interactionTimeout };
			}
			return { awaitingInput: false, result: `Advanced workflow configured with ${this.interactiveState.data.totalSteps} approval steps.` };
		}
		return { awaitingInput: false, result: `Workflow configuration complete.` };
	}

	async handleInteractiveInput(input, req) {
		if (!this.interactiveState) throw new Error(`Interactive session not started`);
		return this.nextStep(input);
	}

	async execute(params, req) {
		if (params.length === 0) return await this.startInteractiveMode(req);
		return { success: false, result: `This command requires interactive mode for setup.` };
	}
}

module.exports = WorkflowCommand;
```

#### Full Command Example:

Save the file as `server/commands/WorkflowCommand.js`. This command dynamically adjusts its prompt sequence based on user input, offering a flexible system for complex configurations without deep nesting.

---

### 3. External API Integration Command

A command can serve as an integration point with external APIs. For example, this command fetches live data from an external service and displays results interactively or directly based on user input.

#### Concept & Code Example:

```JavaScript
const fetch = require(`node-fetch`);

class ApiFetchCommand extends Command {
	constructor() {
		super({
			name: `fetchapi`,
			aliases: [`api`],
			params: [`endpoint`],
			description: `Fetches data from an external API and displays results.`
		});
	}

	async execute(params, req) {
		const [endpoint] = params;
		if (!endpoint) return { success: false, result: `Endpoint parameter is required.` };

		const url = `https://api.example.com/${endpoint}`;
		const response = await fetch(url);
		if (!response.ok) return { success: false, result: `API error: ${response.statusText}` };
		const data = await response.json();
		return { success: true, result: JSON.stringify(data, null, 2) };
	}
}

module.exports = ApiFetchCommand;
```

#### Full Command Example:

Place as `server/commands/ApiFetchCommand.js`. This command exemplifies a direct, non-interactive approach, integrating with an external API for real-time data fetching. Ensure proper error handling and security practices when interacting with external services.

---

These examples underscore the extensibility of the command system, accommodating a variety of scenarios ranging from fully interactive multi-step workflows to direct API integrations. Developers are encouraged to adapt these samples, maintaining clean, scalable code that leverages early returns and modular design practices.

## Examples

### Complete Standard Command Example

```JavaScript
// File: server/commands/Create.js
class CreateCommand extends Command {
	constructor() {
		super({
			name: `create`,
			aliases: [],
			params: [`title`, `description`],
			description: `Creates a new project.`
		});
	}

	async execute(params, req) {
		const [title, description] = params;
		// Validate input and interact with DB via supabase
		return { success: true, result: `Project '${title}' created successfully.` };
	}
}

module.exports = CreateCommand;
```

### Complete Interactive Command Example

```JavaScript
// File: server/commands/InteractiveSetup.js
class InteractiveSetupCommand extends Command {
	constructor() {
		super({
			name: `setup`,
			aliases: [`s`],
			params: [],
			description: `Interactive setup for a new project.`,
			isInteractive: true
		});
	}

	getNextPrompt() {
		if (!this.interactiveState || this.interactiveState.step === 0) {
			return `Enter project name:`;
		}
		return `Enter project description:`;
	}

	nextStep(input) {
		if (this.interactiveState.step === 0) {
			this.interactiveState.data = { name: input };
			this.interactiveState.step++;
			return { awaitingInput: true, prompt: this.getNextPrompt(), timeout: this.interactionTimeout };
		}
		this.interactiveState.data.description = input;
		return { awaitingInput: false, result: `Project setup complete for: ${this.interactiveState.data.name}` };
	}

	async handleInteractiveInput(input, req) {
		if (!this.interactiveState) throw new Error(`Interactive session not started`);
		return this.nextStep(input);
	}

	async execute(params, req) {
		if (params.length === 0) return await this.startInteractiveMode(req);
		return { success: false, result: `This command requires interactive mode` };
	}
}

module.exports = InteractiveSetupCommand;
```

## Error Handling and Debugging

- Always log errors with sufficient detail (error message, command name, parameters, and user context).
- Implement robust try/catch blocks in commands to catch unexpected exceptions and ensure graceful recovery.
- Log interactive session failures: include session state, step information, and input data to aid debugging.
- Use external logging tools where possible to persist error logs and monitor system health.

## Testing

- Write unit tests for each command using frameworks such as Mocha or Jest.
- Develop integration tests to simulate interactive command sessions, validating proper multi-step processing.
- Use mocks/stubs for external dependencies (e.g. supabase, external APIs) to ensure deterministic tests.
- Continuously run tests as part of your CI/CD pipeline to maintain reliability.

## Performance and Security Guidelines

- Sanitize all user inputs to prevent injection attacks and maintain data integrity.
- Ensure authentication is robust; validate tokens thoroughly and handle refresh processes securely.
- Implement rate limiting on command execution to mitigate abuse and ensure scalability.
- Optimize command logic for performance by avoiding unnecessary computations and deep nesting.

## Troubleshooting

- Document common pitfalls such as incomplete interactive sessions, parameter mismatches, or timed-out interactions.
- Provide step-by-step guidance on recovering from failed sessions (e.g. automatic cleanup and detailed error messages).
- Encourage developers to reference error logs and testing outputs to trace and resolve issues.

## Advanced Examples and Extensions

- Explore extending the command system with command chaining, conditional branching, or dynamic command registration.
- When integrating with external services, abstract authentication logic and use environment-based configurations.
- Consider designing plugin modules to allow secure and testable dynamic extensions without server restarts.

## Project Structure and Deployment

- The project is divided into a `server` and a `client` component, each with specific roles.
- Commands are dynamically loaded at server startup; changes must be tested and versioned appropriately.
- Follow deployment best practices using Docker and Docker Compose. CI/CD pipelines should automate tests, linting, and deployments.
- Refer to `docs/COMMIT_MESSAGE_GUIDELINES.md` and other docs for versioning and deployment strategies.

## Final Notes

For best practices:

- Use inverted conditions (e.g. `if (!condition) return;`) to reduce nesting.
- Always validate inputs thoroughly. 
- Keep your code modular and optimize for readability and performance.

This guide should serve as the definitive reference when adding new commands to the YSWS command system. If any uncertainties arise, consult this document or reach out to the team (Just me :3 ) for clarification.
