Changelog
=========

.. You should *NOT* be adding new change log entries to this file.
   You should create a file in the news directory instead.
   For helpful instructions, please see:
   https://github.com/plone/plone.releaser/blob/master/ADD-A-NEWS-ITEM.rst

.. towncrier release notes start

5.0.0a3 (2026-12-15)
--------------------

Bug fixes:


- Security: RSS portlet: when downloading a feed, only connect to public IP addresses.
  A host name may pass the url validator, but still resolve to an internal address.
  Enforce the size limit for chunked responses, and read all chunks instead of only the last one.
  Do not use the site link of the feed when it is not a normal http(s) url, for example a ``javascript:`` url.
  @mauritsvanrees


Internal:


- Remove some deprecation warnings.
  @ale-rt
- Update configuration files.
  [plone devs]


5.0.0a2 (2026-11-03)
--------------------

Internal:


- Update configuration files.
  [plone devs]


5.0.0a1 (2026-10-19)
--------------------

Breaking changes:


- Merge ``plone.app.portlets``, ``plone.portlet.collection`` and ``plone.portlet.static`` into this distribution, with their complete git history.
  Import paths do not change.
  The three former distributions are continued as empty packages that depend on ``plone.portlets``.
  See `PLIP 4137 <https://github.com/plone/Products.CMFPlone/issues/4137>`_.
  @jensens (#4137)


Internal:


- Move package metadata from ``setup.py`` to ``pyproject.toml``.
  [plone devs]


The changelog starts fresh with version 5.0.0, when ``plone.app.portlets``,
``plone.portlet.collection`` and ``plone.portlet.static`` were merged into this
distribution.
The changelogs of the four former distributions are kept in ``docs/archive/``.
