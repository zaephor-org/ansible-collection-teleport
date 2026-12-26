==============================
Zaephor.Teleport Release Notes
==============================

.. contents:: Topics

v0.1.0
======

Minor Changes
-------------

- Add an approval-gated release pipeline that keeps one release pull request, assembles the changelog with ``antsibull-changelog release``, and tags and publishes GitHub releases when it merges.
- Initialize the ``zaephor.teleport`` collection skeleton with lint, test, integration, and CI gates.
