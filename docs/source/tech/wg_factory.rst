factory.py
===============


Define the straight and bend waveguide factories for auto-routing function in **PhotoCAD**.

#. ``StraightFactory`` : Import the straight waveguide to use it for straight connection.

#. ``CircularBendFactory`` : Import ``BendCircular`` from ``bend_circular`` and assign each component to different situations.

    * Auto-routing uses circular bends by default. The default effective radius (``radius_eff``) is 10 um for WGF, 25 um for WGM, and 50 um for WGS and SNF2. However, users should define the bend radius themselves to meet the design requirements.

#. ``EulerBendFactory`` : Import ``BendEuler`` from ``bend_euler`` and assign each component to different situations.

    * When ``BEND_EULER`` is selected, the default minimum radius (``radius_min``) is 10 um for WGF, 25 um for WGM, and 50 um for WGS and SNF2. The default ``l_max`` is 5 um. However, users should define the bend radius themselves to meet the design requirements.

