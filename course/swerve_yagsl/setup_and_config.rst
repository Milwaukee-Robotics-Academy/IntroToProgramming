YAGSL Setup & Configuration
===========================

We follow the official `YAGSL Getting Started Tutorial <https://yagsl.yassrobotics.com/get-started/tutorial>`_ tailored to Milwaukee Robotics Academy's 2027 swerve chassis.

1. Gather Your Robot Information
--------------------------------

Before generating configuration files, collect the mechanical and electrical details for your swerve drivetrain (module type, drive/angle motor types, gear ratios, CAN IDs, and encoders):

* For this workshop, we start from **last year's robot chassis, motors, and sensors**.
* **Gyro update**: Unlike last year, we are using a **Pigeon 2** gyro in this 2027 setup.
* Follow the checklist in `Step 1 — Gather Your Robot Information <https://yagsl.yassrobotics.com/get-started/01-gather-your-robot-information>`_.

2. Generate Your YAGSL Configuration
------------------------------------

YAGSL provides a web-based generator that produces the JSON files describing your robot's swerve modules, physical dimensions, and PID defaults:

1. Open the `YAGSL Configuration Tool <https://config.yagsl.com/>`_.
2. Follow `Step 2 — Generate Your YAGSL Configuration <https://yagsl.yassrobotics.com/get-started/02-generate-your-yagsl-configuration>`_ using the measurements you gathered in Step 1.
3. Place the generated ``swerve/`` JSON configuration folder into your robot project's deploy directory (``src/main/deploy/swerve`` — or ``src/main/resources`` if specified by your 2027 YAGSL template).

.. tab-set::

   .. tab-item:: Windows
      :sync: windows

      Unzip the downloaded configuration archive in File Explorer and copy the ``swerve/`` folder directly into ``src/main/deploy/swerve`` inside your local robot project.

   .. tab-item:: Chromebook
      :sync: chromebook

      Unzip the downloaded configuration archive in the ChromeOS **Files** app, then drag and drop the ``swerve/`` JSON files into ``src/main/deploy/swerve`` in your GitHub Codespaces file explorer (or right-click the folder -> **Upload...**).

.. note::

   If you are upgrading an existing MRA robot, compare your generated JSON files against last year's ``src/main/deploy/swerve`` configs to double-check CAN IDs, encoder offsets, and motor inversions before deploying to hardware.

3. Install YAGSL Vendor Dependency
----------------------------------

Install YAGSL into your WPILib project following `Step 3 — Install YAGSL <https://yagsl.yassrobotics.com/get-started/03-install-yagsl>`_:

.. tab-set::

   .. tab-item:: Windows
      :sync: windows

      * Open the WPILib Vendor Dependency Manager from the Command Palette (``WPILib: Manage Vendor Libraries`` -> ``Install new libraries (online)``) and paste the YAGSL vendor JSON URL.
      * Run ``WPILib: Build Robot Code`` to confirm Gradle resolves the vendor dependency without errors.

   .. tab-item:: Chromebook
      :sync: chromebook

      * Download the YAGSL vendor JSON file (or create it directly inside your project's ``vendordeps/`` folder in Codespaces—or use ``WPILib: Manage Vendor Libraries`` if the WPILib extension is installed in your Codespace).
      * Run ``./gradlew build`` in the Codespaces terminal to confirm Gradle resolves the dependency without errors.
