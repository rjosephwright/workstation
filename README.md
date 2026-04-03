# workstation

Ansible playbook and roles to set up my Linux workstation, following the [DELAR model](https://www.cloudboss.co/articles/delar-model/).

Currently runs on Fedora 43.

## Usage

Run everything (requires sudo):

```
./ansible-wrapper -K
```

Run only home directory changes:

```
./ansible-wrapper --skip-tags=root
```
