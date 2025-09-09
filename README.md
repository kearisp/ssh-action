# kearisp/ssh-action

[![Version](https://img.shields.io/badge/version-0.0.1-blue.svg)](https://github.com/kearisp/ssh-action)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](./LICENSE)

A GitHub Action that enables secure SSH connections to remote servers for executing commands during your workflow.

## Requirements

- SSH private key for authentication
- Target server details (IP, port, username)
- Working directory path on remote server

## Input Parameters

| Parameter   | Required | Default    | Description                          |
|-------------|----------|------------|--------------------------------------|
| HOST        | No       | ssh-action | Hostname/alias for SSH config        |
| IP          | Yes      | -          | Server IP address                    |
| PORT        | No       | 22         | SSH port number                      |
| USER        | Yes      | -          | SSH username                         |
| PRIVATE_KEY | Yes      | -          | SSH private key                      |
| WORKDIR     | Yes      | -          | Working directory on remote server   |
| RUN         | No       | -          | Commands to execute on remote server |

## Usage

```yaml
steps:
  - name: Execute ssh
    uses: kearisp/ssh-action@v0.0.1
    with:
        HOST: ${{ vars.HOST }}
        IP: ${{ secrets.SSH_IP }}
        PORT: ${{ secrets.SSH_PORT }}
        USER: ${{ secrets.SSH_USER }}
        PRIVATE_KEY: ${{ secrets.SSH_KEY }}
        WORKDIR: ${{ secrets.SSH_WORKDIR }}
        RUN: |
            pwd
```