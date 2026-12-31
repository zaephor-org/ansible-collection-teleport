==============================
Zaephor.Teleport Release Notes
==============================

.. contents:: Topics

v0.1.1
======

Bugfixes
--------

- Integration harness - pull the throwaway Teleport image with a bounded retry so the transient ECR Public anonymous-pull throttle ("Data limit exceeded") no longer fails CI outright.

v0.1.0
======

Minor Changes
-------------

- Add an approval-gated release pipeline that keeps one release pull request, assembles the changelog with ``antsibull-changelog release``, and tags and publishes GitHub releases when it merges.
- Initialize the ``zaephor.teleport`` collection skeleton with lint, test, integration, and CI gates.
