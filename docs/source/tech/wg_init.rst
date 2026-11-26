__init__.py
===================

Define the WG class which consists of ``WGF.C.WIRE`` / ``WGF.O.WIRE`` / ``WGF.O.MM`` / ``WGM.C.WIRE`` / ``WGM.O.WIRE`` / ``WGS.C.WIRE`` / ``WGS.O.WIRE`` / ``SNF.O.WIRE`` / ``SNF.O.MM`` classes. The width of the waveguide is set here according the parameters in ``constant.py`` file.

**PhotoCAD** also supports CD bias control of the waveguide width. The CD bias setting can be implemented in ``wgf.py`` / ``wgm.py`` / ``wgs.py`` / ``snf.py``.


.. table:: Waveguide Type Table

    ================================  ====================================================================================
    WAVEGUIDE_TYPE                    PARAMETERS
    ================================  ====================================================================================
    `TECH.WG.WGF.C.WIRE`              core_width=0.45, cladding_width=8.45
    `TECH.WG.WGF.O.WIRE`              core_width=0.38, cladding_width=8.38
    `TECH.WG.WGF.O.MM`                core_width=0.84, cladding_width=8.84
    `TECH.WG.WGM.C.WIRE`              core_width=0.47, cladding_width=8.47, core_width2=8.77, cladding_width2=12.47
    `TECH.WG.WGM.O.WIRE`              core_width=0.40, cladding_width=8.40, core_width2=8.70, cladding_width2=12.40
    `TECH.WG.WGS.C.WIRE`              core_width=0.66, cladding_width=8.66, core_width2=8.96, cladding_width2=12.66
    `TECH.WG.WGS.O.WIRE`              core_width=0.61, cladding_width=8.61, core_width2=8.91, cladding_width2=12.61
    `TECH.WG.SNF.O.WIRE`              core_width=0.80, cladding_width=8.80
    `TECH.WG.SNF.O.MM`                core_width=2.00, cladding_width=10.00
    ================================  ====================================================================================