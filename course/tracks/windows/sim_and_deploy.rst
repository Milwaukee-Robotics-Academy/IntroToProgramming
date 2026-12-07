Building, Simulating & Deploying (Windows)
==========================================

On Windows, you can build, simulate, visualize telemetry in AdvantageScope, and deploy directly to the robot from one machine.

1. Building & Testing Locally
-----------------------------

* Open the Command Palette (``Ctrl + Shift + P``) and run ``WPILib: Build Robot Code``, or run ``./gradlew build`` in the integrated terminal.
* Fix any compiler errors before launching simulation or deploying to hardware.

2. Running the Local Robot Simulator & AdvantageScope
-----------------------------------------------------

1. Run ``WPILib: Simulate Robot Code`` from the Command Palette (or ``./gradlew simulateJava``).
2. Enable **Sim GUI** so you can toggle Disabled, Teleop, Autonomous, and Utility modes and attach a USB controller or virtual keyboard.
3. Launch **AdvantageScope** on your Windows desktop and select **File** -> **Connect to Simulator** to inspect live telemetry and the 2D/3D Field.

3. Deploying to the Physical Robot
----------------------------------

1. Connect your Windows laptop to the robot's radio Wi-Fi or Ethernet tether.
2. Open the **FRC Driver Station** and verify robot communication (stay **Disabled** during deploy).
3. In WPILib VS Code, run ``WPILib: Deploy Robot Code`` (``Shift + F5``).
4. Follow the :doc:`/course/testing/bench_testing` checklist before enabling the robot.

Next Step
---------

Your Windows environment is ready—continue to :doc:`/course/wpilib_2027/index`.
