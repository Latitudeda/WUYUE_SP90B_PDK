tm2.py
===================

Define the ``TM2_DRW`` metal layer used in the **Wuyue SP90B PDK**.

**NOTE**: Design rules prohibit concurrent use of ``TM`` and ``TM2``. ``TM2`` is the default TM metal layer in the PDK. Use the ``TM_SOURCE`` in the ``metal > __init__`` to select either one.