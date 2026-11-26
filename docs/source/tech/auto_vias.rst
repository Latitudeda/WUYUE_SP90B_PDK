auto_vias.py
====================

Define the vias between different metal line types.

In **Wuyue SP90A PDK**, the vias array of the ``V1_DRW`` layer will be added when the connection is made between the metal lines of the ``M1_DRW`` layer and the ``M2_DRW`` layer. Accordingly, the metal lines on the ``M2_DRW`` layer and the ``M3_DRW`` layer will be connected via the ``V2_DRW`` layer; the metal lines on the ``TM_DRW`` / ``TM2_DRW`` layer and the ``M3_DRW`` layer will be connected via the ``TV_DRW`` layer.

Users are allowed to define vias and change related parameters by their own specific requirements. Please see ``technology > vias.py`` and ``components > via > vias.py`` to modify the default vias. Please note that the structure of the vias needs to follow the design rules of **WUYUE**.

