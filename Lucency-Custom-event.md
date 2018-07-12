## Assign Config
### Custom one event
/lucency/view?params[event]=testEvent
### Custom multi event
/lucency/view?params[events][][event]=testEvent
### Custom action
/lucency/action?params[action]=testAction

## Tags Support
   * Facebook pixel and Google tag only support single event in each request.
   * Google tag not support custom event.
   * Heap support multi events in one request.

## draft
### hierarchy
```
events = [
   ...
   [
      event,
      action
   ]
]
```
