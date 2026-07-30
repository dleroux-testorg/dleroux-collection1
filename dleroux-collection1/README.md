# dleroux-collection1

blah blah

## What's included

### Ansible collections

| Collection | Version | Source |
|---|---|---|
| ansible.controller | 4.8.3 | Private Automation Hub (rh-certified) |
| ansible.eda | 2.13.0 | Private Automation Hub (rh-certified) |



## Details

- **Tags:** `execution-environment`, `latest`

- **Image registry:** `caap27.vmware.tamlab.rdu2.redhat.com/dleroux-collection1:1.0`

## Use this execution environment

If your EE uses collections from private sources (Automation Hub, private automation hub), update the token settings in `ansible.cfg` before building.


Log in to the registry and pull the image:

```bash
podman login caap27.vmware.tamlab.rdu2.redhat.com
podman pull caap27.vmware.tamlab.rdu2.redhat.com/dleroux-collection1:1.0
```

If the registry uses a self-signed certificate, you may need to append `--tls-verify=false` to each `podman` command.

To use it in Ansible Automation Platform:

1. Go to **Automation Execution** > **Infrastructure** > **Execution Environments**.
2. Click **Create execution environment** and enter the image URL: `caap27.vmware.tamlab.rdu2.redhat.com/dleroux-collection1:1.0`
3. Select this execution environment in your job templates.

## Build details

- **Base image:** `registry.redhat.io/ansible-automation-platform/ee-minimal-rhel8:2.18`
- **Definition file:** `dleroux-collection1.yml`
- **Template file:** `dleroux-collection1-template.yml` - import this into Ansible automation portal to let others create EEs from the same starting point.

To make changes, use this EE's template in Ansible automation portal or rebuild manually with `ansible-builder` and the definition file.
