# dev-container
This is a simple Dev Container for use with AI coding assistants. 

Using a Dev Container provides a standardized, isolated environment that maximizes the effectiveness of CLI-based AI assistants (like Claude Code or Aider).

- Security & Isolation: Provides a sandbox for AI-generated commands. If an assistant runs a destructive command, it only affects the container, protecting your host OS and personal files.

- Deterministic Environment: Eliminates "it works on my machine" bugs. The AI always works with the exact OS, language versions, and database drivers defined in the config.

- Pre-configured Tooling: All necessary CLI utilities (jq, ripgrep, linters) are pre-installed in the container, so the AI has everything it needs to "see" and "fix" code immediately.

- Resource Control: Prevents AI indexing or heavy builds from freezing your machine by capping CPU and RAM at the container level.

- Portability: Team members and automated agents can spin up an identical, fully-functional workspace in seconds using the .devcontainer folder.

## Before building and mounting the dev container

1. Mount your local repository into the dev container by modifying line 51 of devcontainer.json:
```
"source=/Users/<YOUR_USERNAME>/path/to/clinical-data-service,target=/workspace/clinical-data-service,type=bind,consistency=delegated"
```

The source must be the path to the repository on your local drive. 
The target can be anything you choose.

2. Create a `.env` file in this project's root and insert the API key for your assistant of choice. For example, an Anthropic API key for Claude Code would look like
```
ANTHROPIC_API_KEY=sk-ant-api03-....<API key content>....
```

## Building and mounting the dev container
Upon opening this repository in VS Code, you should see a rectangular notification in the bottom right corner:
```
Folder containers a Dev Container configuration file. Reopen folder to develop in a container (learn more).
Reopen in Container, Clone in Volume, Don't Show Again
```

The notification might not appear, or may disappear before you can click anything.
In that case, use the Command Palette (Command Shift P) and type "Dev Container Reopen" to see the available commands:

- Reopen in Container: This command checks if a container for this project already exists. If it does, it simply starts it. If not, it builds it using existing cached layers. Use it for daily work when you haven't changed your configuration.

- Rebuild and Reopen in Container: This command forces Docker to look at your configuration files again. It will use cached layers for any steps that haven't changed (like the base OS image) but will re-run the steps you modified (like adding a new apt-get install package). Use it after you add a new VS Code extension to devcontainer.json or add a new dependency to your Dockerfile.

- Rebuild Without Cache and Reopen in Container: This command pulls the latest base images from the internet and executes every single line of your Dockerfile as if it’s the first time it has ever seen them. It is the "factory reset" for your dev environment. Use it When you need to ensure you are getting the absolute latest version of a package that uses a generic tag (like latest), or when you suspect a corrupted cache is causing your environment to behave differently than a teammate's.
