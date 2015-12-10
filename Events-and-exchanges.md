# Events
* repo-mon.token.added
  * store an owner and token in the token service
* repo-mon.repository.configured
  * insert a task into the schedule service
* repo-mon.update.scheduled - is this an event?

# Exchanges
* repo-mon.main - all events

For the update.scheduled events we want each one consumed once only, so don't use a fanout exchange but a work queue instead.
But we might want to log these events for visibility