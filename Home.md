# Topics
* Monitoring of current application state by admins:
  * Token keys - add a /tokens endpoint to tokens service
  * which scheduled tasks exist - needs an endpoint on schedule service 
  * which repos are configured - endpoint on the repo-man service
* convert web servers to use nginx
* data persistence
 * for schedules, schedule & repository name
 * for tasks, repository, owner, lang, manager
 * for tokens, owner & token
* schedule persistence
* task persistence (owned by repo-man service)

* see http://semver.mwl.be/#?package=madewithlove%2Felasticsearcher&version=%5E0.4.1&minimum-stability=stable