PDK structure
======================

Process Design Kit (PDK) is a tool for designated users to generate circuit layouts based on **WUYUE SP90B** design rules and technology settings.

``Wuyue_SP90B_V0p5_PDK_Latitudeda`` package includes five subfolders: ``components``, ``examples``, ``schematic``, ``symbols``, and ``technology``.

* ``components``

    * BlackBox cells : All blackbox cells are named and designed by **WUYUE** and cannot be changed.

    * Parametrized cells (PCells): Designed by **Latitudeda**, including ``Bend``, ``Straight``. Please see ``gpdk > components`` for more designed components by **Latitudeda**.

* ``examples``

    * ``tech_test.py`` : Tests that waveguide types, metal wire types, auto routing, auto link and auto vias function work normally under the PDK setting. Please see ``gpdk > examples`` for more circuit examples.

* ``schematic``

    * Store the schematic setting for linking PhotoCAD to AdvancedSDL.

* ``symbols``

    * Store the symbol setting for linking PhotoCAD to AdvancedSDL.

* ``technology``

    * Store the technology setting which matched the **WUYUE SP90B** design rules. We recommend users not to change the settings in technology folder.

    * See chapter ``Technology setting`` for more specific definition.

* ``Wuyue_SP90B_V0p5_PDK_Latitudeda.lyp``

    * This file allows layout tools e.g. KLayout to recognize the layer information when displaying gds file to the layout tool.

    .. image:: ../images/lyp.png

