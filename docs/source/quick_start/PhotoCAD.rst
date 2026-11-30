PhotoCAD
=======================================

This section demonstrates how to import the **Wuyue SP90B PDK** into **PhotoCAD**. It is divided into two steps: creating a **PhotoCAD** workspace and importing the **Wuyue SP90B PDK**. If a **PhotoCAD** workspace has already been created, the user can skip to step 2: :ref:`import-pdk-step`.

Create a PhotoCAD Workspace
*******************************************

Click on **PhotoCAD** to open the **PhotoCAD Launcher** in **PIC Studio**. Click ``IDE Config`` and select either ``Visual Studio Code`` or ``PyCharm`` as the IDE. Then click ``Create Workspace`` to configure the workspace.


.. image:: ../images/PhotoCAD_1.png

Configure the workspace in the pop-up window.

* ``Workspace Template``

    * There are two options to choose from. ``Blank Workspace`` generates a cleaner package and ``Playground Workspace`` adds an extra example folder based on the first option.

* ``Workspace Parent Folder``

    * Select the workspace path.

* ``Workspace Name``

    * Define the name of the workspace.

* ``VirtualEnv Folder Name``

    * Specify the name of the virtual environment. We recommend that users do not change this setting. Use the default name or leave the .venv_ prefix and change only the suffix name.

* ``Python Version``

    * Select the Python version. We recommend that users select Python 3.10.

.. image:: ../images/PhotoCAD_2.png

After the configuration, click ``Create and Open`` and the workspace will be automatically opened in the selected IDE. Based on the configuration in the figure above, a workspace named demo will be created and opened by PyCharm. On the left side you can see the workspace structure. Please make sure that the interpreter is the same as the configuration.

.. image:: ../images/PhotoCAD_3.png

Double-click the ``welcome.py`` in the demo folder. Run this code by right-clicking on the code interface and selecting ``Run 'welcome'``.

.. image:: ../images/PhotoCAD_4.png

The workspace has been created successfully if you see a pop-up window like the one shown below.

.. image:: ../images/PhotoCAD_5.png


.. _import-pdk-step:

Import Wuyue SP90B PDK into PhotoCAD
*******************************************

First, make sure that the **Wuyue SP90B PDK** version matches the version of **PhotoCAD**. The version of **PhotoCAD** can be obtained in ``Run`` by running scripts in **PhotoCAD**.

Extract the ``Wuyue_SP90B_PDK0.5_Layout_Latitudeda.zip`` archive and copy the pdk folder to the workspace folder. As shown in the figure below, the ``Wuyue_SP90B_V0p5_PDK_Latitudeda`` folder is in the ``demo05`` workspace, alongside ``.venv_demo05``.

.. image:: ../images/PhotoCAD_6.png

It's important to note that the PDK folder structure is the same as in the figure. Subfolders such as ``components`` and ``examples`` should be seen when expanding the ``Wuyue_SP90B_V0p5_PDK_Latitudeda`` folder. Otherwise, the import path will be wrong when you run the code.

Open and run ``Wuyue_SP90B_V0p5_PDK_Latitudeda/examples/tech_test.py``. PDK will be imported successfully if there are no errors and ``examples/local/tech_test.gds`` will be exported.

.. image:: ../images/PhotoCAD_7.png




