Event naming scheme for $root emitted and listened events.

## Emitted by components
Components emit events to relay states to applications and other components.

The event naming scheme is:
`bv::<component>::<event>`

Examples:
- `bv::modal::shwn`
- `bv::modal::shown`
- `bv::modal::hide`
- `bv::modal::hidden`
- `bv::collapse::state`

These events are typically $emitted with a `BvEvent` object as the first
 argument (but not always)

## Listened to by components
These events will typically trigger an action on some component, and can
be `$emit`ted on `$root` by a user application.

The event naming scheme is:
`bv::<action>::<component>`

Examples:
- `bv::show::modal`
- `bv::hide::modal`
- `bv::toggle::collapse`
- `bv::hide::popover`
- `bv::hide::tooltp`


