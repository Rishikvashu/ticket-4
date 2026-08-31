# Ansible Playbook CI

## Objective

Implement Continuous Integration for Ansible Playbooks using Jenkins.

The CI pipeline validates the Ansible Playbook before execution and ensures that syntax, linting, check-mode, and execution checks are successful.

---

## Architecture

```text
Developer
    |
    | Git Push
    v
GitHub
    |
    | Trigger CI
    v
Jenkins
    |
    +--> Checkout
    |
    +--> Ansible Syntax Check
    |
    +--> Ansible Lint
    |
    +--> Ansible Check Mode
    |
    +--> Ansible Playbook Execution
    |
    v
AWS EC2 Target
