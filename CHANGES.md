Changes
=======

Unreleased
==========

* 2026-12-15 A request-scoped service could still be instantiated twice in one request with
  pyramid_services 2.0+, which caches services per context object: `request.find_service(Service)`
  in a view, where `request.context` is set, built a second instance next to the one `autowired()`
  returns. Now every lookup of a request-scoped service gets the same instance, whatever the context.

* 2026-12-15 Deprecate `context_iface` for request-scoped services. `autowired()`, which looks
  request-scoped services up without a context, can't find such a service, and with pyramid_services
  2.0+ it is created once per context object, not once per request. It still works with
  `request.find_service(Service, context)`, and now warns when registered.

0.4.4
=====

* 2025-01-28 Add Python 3.14 support.

0.4.3
=====

* 2025-01-28 Add support for pyramid_services 2.0+, Python 3.12 and 3.13. Drop support for Python 3.6-3.8.

0.4.2
=====

* 2023-05-28 Change from TravisCI to Github Actions, update testing matrix to cover Python 3.10 and Pyramid 2.0+.


0.4.1
=====

* 2021-03-19 The request-scoped services were not quite correct as they could have been instantiated twice
  - once in the traversal-time and the other time after context was set. Now the context is forced to None
  for the request-scoped services.

0.4.0
=====

* 2020-11-25 Python 3.6+ only; better test coverage, fixes for scoped services, deprecations and so forth.

0.3.dev0
========

* 2020-11 Unreleased development version


0.2.dev0
========

* 2020-11-04 Require Python 3 for cleaner code

0.1
===

* 2018-03-26 Initial release
