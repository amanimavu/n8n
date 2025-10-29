# n8n with zrok Public Access

This project uses Docker Compose to run an [n8n](https://n8n.io/) instance for workflow automation and exposes it to the internet using a persistent, reserved URL from [zrok](https://zrok.io/).

## Setup Instructions

Follow these steps to configure and run the application.

### 1. Prerequisites

-   **Docker and Docker Compose**: This project runs in containers. Install Docker.
-   **A zrok Account**: Sign up for a free account at zrok.io.

### 2. Configure zrok

You need to reserve a public share in your zrok account. This gives you a permanent, predictable URL.

1.  **Install the zrok CLI**: Follow the official zrok installation guide to install the `zrok` command-line tool on your local machine.

2.  **Enable Your Environment**: Log in to your zrok account, create an environment (if you haven't already), and copy the `zrok enable` command. It will look like this:

    ```bash
    zrok enable your-long-token-here
    ```

    Run this command in your terminal. This authenticates your local `zrok` CLI with your account.

3.  **Reserve a Public Share**: Now, reserve a unique name for your share. The `compose.yaml` is pre-configured to use the name `automation`. Run the following command:

    ```bash
    zrok reserve public --unique-name "automation" http://n8n:5678
    ```

    -   `--unique-name "automation"`: This is the name for your share, which becomes part of the URL (e.g., `https://automation.share.zrok.io`).
    -   `http://n8n:5678`: This target is one that the zrok service can listen to the n8n service

    > **Note on Docker Networking**: When `zrok` runs inside a Docker container, `localhost` refers to the `zrok` container itself, not your host machine or other containers. To connect services, Docker Compose creates a shared network. Containers on this network can reach each other using their service names as hostnames. That is why the `command` for the `zrok` service in `compose.yaml` uses `http://n8n:5678`—it's telling `zrok` to connect to the `n8n` service over the internal Docker network.

### 3. Create the Environment File

This project uses an `.env.example` file as a template for the required environment variables.

First, copy the example file to a new `.env` file:

```bash
cp .env.example .env
```

**Important**:

-   Update `WEBHOOK_URL` to match your zrok reserved share URL.
-   Choose a strong password for `N8N_BASIC_AUTH_PASSWORD`.

### 2. Update `compose.yaml` (If Necessary)

If your zrok reserved share is **not** named `automation`, you must update the `command` in the `zrok` service definition in `compose.yaml`:

```yaml
# compose.yaml
...
    zrok:
        ...
        command: share reserved "your-share-name" --headless
...
```

## Running the Application

The `compose.yaml` is configured to run the `zrok` container with your local user's permissions to avoid file ownership issues with the `.zrok` directory on your host machine.

Open your terminal and run the following command:

```bash
UID=$(id -u) docker-compose up -d
```

-   `UID=$(id -u)` passes your current user ID to Docker Compose, which uses it for the `zrok` container's `user` property.
-   `-d` runs the containers in detached mode (in the background).

Alternatively,

You can run run this on your terminal, then set the output to be the value of `UID` variable in .env

```bash
id -u
```

## Accessing n8n

Once the containers are running, your n8n instance will be available at your zrok reserved share URL:

**`https://automation.share.zrok.io`** (or whatever you configured)

## Stopping the Application

To stop the containers, run:

```bash
docker-compose down
```

To stop the containers and remove the data volumes (this will delete your n8n workflows and zrok identity), run:

```bash
docker-compose down -v
```
