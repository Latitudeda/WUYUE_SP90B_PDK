__init__.py
===================

Define the WG class which consists of ``WGF.C.WIRE`` / ``WGF.O.WIRE`` / ``WGF.O.MM`` / ``WGM.C.WIRE`` / ``WGM.O.WIRE`` / ``WGS.C.WIRE`` / ``WGS.O.WIRE`` / ``SNF2.C.WIRE`` / ``SNF2.O.WIRE`` classes. The width of the waveguide is set here according the parameters in ``constant.py`` file.

**PhotoCAD** also supports CD bias control of the waveguide width. The CD bias setting can be implemented in ``wgf.py`` / ``wgm.py`` / ``wgs.py`` / ``snf2.py``.


.. table:: Waveguide Type Table

    ================================  ====================================================================================
    WAVEGUIDE_TYPE                    PARAMETERS
    ================================  ====================================================================================
    `TECH.WG.WGF.C.WIRE`              core_width=0.45, cladding_width=8.45
    `TECH.WG.WGF.O.WIRE`              core_width=0.38, cladding_width=8.38
    `TECH.WG.WGF.O.MM`                core_width=0.84, cladding_width=8.84
    `TECH.WG.WGM.C.WIRE`              core_width=0.47, cladding_width=8.47, core2_width=8.77, cladding2_width=12.47
    `TECH.WG.WGM.O.WIRE`              core_width=0.40, cladding_width=8.40, core2_width=8.70, cladding2_width=12.40
    `TECH.WG.WGS.C.WIRE`              core_width=0.66, cladding_width=8.66, core2_width=8.96, cladding2_width=12.66
    `TECH.WG.WGS.O.WIRE`              core_width=0.61, cladding_width=8.61, core2_width=8.91, cladding2_width=12.61
    `TECH.WG.SNF2.C.WIRE`             core_width=1.00, cladding_width=9.00
    `TECH.WG.SNF2.O.WIRE`             core_width=0.80, cladding_width=8.80
    ================================  ====================================================================================