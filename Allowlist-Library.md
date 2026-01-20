# Community Contributed Allowlists

These are suggested service-specific allowlists contributed by community members.

## Beszel

Tested with version 0.18.2

| Method | Allow List
| -------| ----------
| GET    | `(/v1\.\d+)?/(containers/(json\|\w+/(json\|logs\|stats))\|info\|version)(\?\S*)?`

## Diun

Tested with version 4.31

| Method | Allow List
| -------| ----------
| GET    | `(/v1\.\d+)?/(containers/(json\|\w+/json)\|images/\S+/json\|services\|version)(\?\S*)?`
| HEAD   | `(/v1\.\d+)?/_ping`