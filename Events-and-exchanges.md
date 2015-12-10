# Events
* **repo-mon.token.added**
  * store an owner and token in the token service
* **repo-mon.repository.configured**
  * insert a task into the schedule service
* **repo-mon.update.scheduled** - _is this an event?_
  * run an update task****

# Exchanges
* **repo-mon.main** - currently all events are published to this fanout exchange

For the **update.scheduled** events we want each one consumed _once only_, so don't use a fanout exchange but a work queue instead.
But we might want to log these events for visibility