---
sidebar_position: 1
---

# Main concepts

Agama manages four main concepts: _system info_, _config_, _extended config_ and _proposal_. They
are exposed by the HTTP API and each one has its own endpoint and JSON schema (see the
[OpenAPI reference](./openapi/index.md)).

| Concept         | Endpoint                | Schema                 | Who changes it                      |
| --------------- | ----------------------- | ---------------------- | ----------------------------------- |
| System info     | `GET /system`           | `system.schema.json`   | Nobody (only indirectly by actions) |
| Config          | `GET PUT PATCH /config` | `config.schema.json`   | The user                            |
| Extended config | `GET /extended_config`  | `config.schema.json`   | Nobody (it is calculated)           |
| Proposal        | `GET /proposal`         | `proposal.schema.json` | Nobody (it is calculated)           |

## Definitions

### System info

What the running system is and what it offers: hardware, available products, storage devices,
network connections, available locales, etc. It is read from the system, not derived from the
config. It is read-only for the clients, although some actions (e.g., activating an iSCSI target or
reloading the system) can change it.

### Config

What the user asked for, nothing else. It is provided by the user with the web UI, with the CLI
(e.g., `agama config load`) or with a profile. Every value is optional: if the user does not set
something, then it is not part of the config. For example, if the user only sets the locale, then
the config has no keymap.

The manager stores the config as it was given. `PUT /config` replaces it and `PATCH /config` merges
the given changes into it.

### Extended config

The complete config used to configure the target system. It is the config provided by the user plus
the values inferred from the system info and from the selected product. For example, if the user
only set the locale, then the extended config also has a keymap and a timezone.

The extended config has exactly the same shape as the config (both use `config.schema.json`), but
the values that the user did not set are filled in. Each service calculates its part of the extended
config, and the manager only collects them in `GET /extended_config`. It is the input for
calculating the proposal.

### Proposal

What is going to be done in the target system as a result of applying the extended config, in
particular, the things that cannot be expressed as config. For example, the actions to perform on
the storage devices or the packages to install with all their dependencies and the space they need.

The proposal is read-only and it has its own schema. It is not available until a product is
selected.

## How they are related

```
                        ┌─────────────┐
                        │ system info │
                        └──────┬──────┘
                               │ defaults inferred from system info and product
                               ▼
┌────────┐   merge     ┌─────────────────┐        calculate        ┌──────────┐
│ config ├────────────►│ extended config ├────────────────────────►│ proposal │
└────────┘             └─────────────────┘                         └──────────┘
```

- _config + defaults = extended config_. The user values always win over the defaults.
- _extended config + system info = proposal_.

## Example

The user sets the following config:

```json
{
  "l10n": { "locale": "es_ES.UTF-8" },
  "storage": { "drives": [{ "search": "/dev/vda" }] }
}
```

- The _config_ is exactly that.
- The _extended config_ also contains the values inferred by Agama, for instance, the keymap and the
  timezone from the system, or the partitions that the product requires for the selected drive.
- The _proposal_ contains what would be done with those values, for instance, the list of storage
  actions (create a partition, format it, etc.) or the patterns and space needed by the software.
