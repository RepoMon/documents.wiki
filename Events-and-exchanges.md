# Events
* **repo-mon.token.added**
  * store an owner and token in the token service
* **repo-mon.repository.added**
  * insert a repository into the repository service
* **repo-mon.repository.removed**
  * remove a task from the schedule service
  * remove a repository from the repository service
* **repo-mon.repository.activated**
  * insert a task into the schedule service
  * flag a repository as active in the repository service
* **repo-mon.repository.deactivated**
  * remove a task from the schedule service
  * flag a repository as inactive in the repository service
* **repo-mon.update.scheduled** - _is this an event? more of a command_
  * run an update task

# Exchanges
* **repo-mon.main** - currently all events are published to this fanout exchange

For the **update.scheduled** events we want each one consumed _once only_, so don't use a fanout exchange but a work queue instead.

But we might want to log these events for visibility