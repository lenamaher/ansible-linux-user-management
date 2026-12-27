# ansible-linux-user-management

Two small Ansible playbooks for managing Linux (Ubuntu) user accounts across a fleet: one creates a user with sudo and an SSH key, the other removes a user and their home directory. Generic — no inventory, hostnames, or keys from any real environment are included.

## Playbooks

### linux-create-user.yaml

Creates a user, adds them to the `sudo` group, sets a hashed password, and installs an SSH public key. It validates its inputs, checks whether the user already exists first, and uses `no_log` so the password never lands in output.

```
ansible-playbook linux-create-user.yaml -i inventory/aws_ec2.example.yml \
  --extra-vars "new_username=jdoe new_user_password=CHANGEME public_key='ssh-ed25519 AAAA...'"
```

Prefer Ansible Vault or `--ask-vault-pass` over passing the password in plain text on the command line.

### linux-delete-user.yaml

Removes a user and their home directory. Validates that a target username was given first.

```
ansible-playbook linux-delete-user.yaml -i inventory/aws_ec2.example.yml \
  --extra-vars "username_to_delete=jdoe"
```

## Requirements

- Ansible (core 2.14+)
- Collections listed in `requirements.yml`:

```
ansible-galaxy collection install -r requirements.yml
```

`ansible.posix` provides the `authorized_key` module; `amazon.aws` provides the EC2 dynamic inventory used in the example.

## Inventory

`inventory/aws_ec2.example.yml` is a sample AWS dynamic inventory — replace the region and tag filters with your own, or point `-i` at any static inventory file.

## Development

Lint locally before committing:

```
pip install ansible-lint yamllint
yamllint .
ansible-lint
```

## License

MIT
