__init__.py
===================

Define the METAL class, which consists of the ``M1``, ``M2``, ``M3``, ``TM`` and ``TM2`` metal classes. Metal line widths are defined through class constants such as ``W10``, ``W20`` and ``W30``.

**NOTE**: Design rules prohibit concurrent use of ``TM`` and ``TM2``; use the ``TM_SOURCE`` to select either one.