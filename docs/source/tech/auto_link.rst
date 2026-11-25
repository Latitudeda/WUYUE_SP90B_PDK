auto_link.py
=============

Define the auto link policies between different waveguide type.

For example:

``(WG.SIWG.C >> WG.SIWG.C, fpt.StraightPrefer(WG.SIWG.C.WIRE), fpt.BendUsing(WG.SIWG.C.WIRE.BEND_EULER)),``

It means that when the start and end waveguide are both ``WG.SIWG.C``, the automated waveguide type for routing will be ``WG.SIWG.C.WIRE`` and an automated bend ``WG.SIWG.C.WIRE.BEND_EULER`` will be added.


Users are allowed to define and set ``DEFAULT`` to their own specific linking policy.
