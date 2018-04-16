### PLEASE SEE THE [DOCS](https://bootstrap-vue.js.org/docs) for updated version. Information here may be outdated!

Event naming scheme for $root emitted and listened events.

## Emitted by components
Components emit events to relay states to applications and other components.

The event naming scheme is:
`bv::<component>::<event>`

Examples:
- `bv::modal::show`
- `bv::modal::shown`
- `bv::modal::hide`
- `bv::modal::hidden`
- `bv::collapse::state`
- `bv::tooltip::show`
- `bv::tooltip::shown`
- `bv::tooltip::hide`
- `bv::tooltip::hidden`
- `bv::popover::show`
- `bv::popover::shown`
- `bv::popover::hide`
- `bv::popover::hidden`

These events are typically $emitted with a `BvEvent` object as the first
 argument (but not always)

Usually the `::show` and `::hide` events are cancelable, by calling
the `.preventDefault()` method on the event object.
Most of the Bootstrap-Vue components will be migrating to the above 
event format using the `BvEvent` object.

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
- `bv::refresh::table`

Typically these events take a single argument which is the ID of the
target element (or a reference to the component). Although this may
vary by component/purpose.
