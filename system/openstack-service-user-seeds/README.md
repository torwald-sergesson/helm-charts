# openstack-service-user-seeds

A Helm chart that creates an `OpenstackSeed` resource for a single OpenStack service user.
Managed by the [openstack-seeder](https://github.com/sapcc/openstack-seeder) operator.

One chart release = one user. Deploy one release per service.

## Usage

```bash
helm dependency update .
helm upgrade --install <release-name> . -f my-values.yaml -n <namespace>
```

## Values

| Key | Required | Description |
|-----|----------|-------------|
| `enabled` | no | Render the OpenstackSeed resource (default: `true`) |
| `requires` | no | List of `namespace/seed-name` prerequisites |
| `userDomain.name` | yes | Keystone domain where the user is created |
| `userDomain.user.name` | yes | Username |
| `userDomain.user.password` | yes | Password — `vault+kvv2://` paths supported via secrets-injector |
| `userDomain.user.description` | no | User description |
| `userDomain.user.roleAssignments` | no | Role assignments within `userDomain` (only `role` required; optionally add `project`, `domain`, or `system`) |
| `projectDomains` | no | List of domains with project-level role assignments for this user |

Role assignments on `projectDomains[].projects[].roleAssignments` automatically reference the user
as `<userDomain.user.name>@<userDomain.name>`.

## Example

```yaml
requires:
  - monsoon3/keystone-seed
  - monsoon3/designate-seed

userDomain:
  name: monsoon3
  user:
    name: disco
    description: "DISCO (Designate IngresS Cname Operator)"
    password: "vault+kvv2://path/to/disco-password"
    roleAssignments:
      - role: service
        project: service

projectDomains:
  - name: ccadmin
    projects:
      - name: master
        roleAssignments:
          - role: admin
          - role: cloud_dns_admin
```
