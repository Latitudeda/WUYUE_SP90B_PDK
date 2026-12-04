Frequently Asked Questions (FAQ)
========================================

Fixed BlackBox Cells in the SP90B PDK
-------------------------------------

The FAB requires fixed BlackBox cells to retain their assigned GDS cell names. Mirroring, rotating, or translating an instance can place its geometry off the GDS grid. Automatic flattening can then create placement-specific cells with suffixes such as ``_x1`` and ``_x2``.

The SP90B PDK sets ``black_box=True`` on its fixed BlackBox ``JsonCell`` classes. PhotoCAD automatically treats these classes as allowlisted for ``auto_flatten`` and skips automatic flattening for them. This preserves their assigned names during regular GDS export without manual allowlist entries.

.. code-block:: python

    fp.export_gds(library, file=gds_file)

.. note::

    When placing FAB fixed BlackBox cells, keep translations, rotations, and mirrors aligned to the GDS grid wherever possible. Rounding off-grid placements can cause a mismatch where the routed geometry meets a BlackBox port.

GDS Export with the ``auto_flatten`` Allowlist
----------------------------------------------

For other devices, pass an ``auto_flatten`` dictionary to ``fp.export_gds``. Map each device class you want to exempt from automatic flattening to ``False``. The following example uses ``CustomDevice`` as the device class.

.. code-block:: python

    fp.export_gds(
        library,
        file=gds_file,
        auto_flatten={CustomDevice: False},
    )
