PDK structure
======================

Process Design Kit (PDK) is a tool for designated users to generate circuit layouts based on **ICRD SIPH** design rules and technology settings.

``ICRD_SIPH_PDK1p1_Latitudeda`` package includes five subfolders: ``components``, ``example``, ``schematic``, ``symbols``, and ``technology``.

* ``components``

    * BlackBox cells : All blackbox cells are named and designed by **ICRD** and cannot be changed.

    * Parametrized cells (PCells): Designed by **Latitudeda**, including ``Bend``, ``Straight``. Please see ``gpdk > components`` for more designed components by **Latitudeda**.

* ``example``

    * ``link_elec.py & link_wg.py`` : Tests that waveguide types, metal wire types, auto routing, and auto link function works normally under the PDK setting. Please see ``gpdk > examples`` for more circuit examples.

* ``schematic``

    * Store the schematic setting for linking PhotoCAD to AdvancedSDL.

* ``symbols``

    * Store the symbol setting for linking PhotoCAD to AdvancedSDL.

* ``technology``

    * Store the technology setting which matched the **ICRD SIPH** design rules. We recommend users not to change the settings in technology folder.

    * See chapter ``Technology setting`` for more specific definition.

* ``ICRD_SIPH_PDK1p1_Latitudeda.lyp``

    * This file allows layout tools e.g. Klayout to recognize the layer information when displaying gds file to the layout tool.

    .. image:: ../images/lyp1.png

    .. image:: ../images/lyp2.png

