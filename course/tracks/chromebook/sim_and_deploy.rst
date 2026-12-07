Building, Testing & Deploying (Chromebook)
==========================================

Because the FRC Driver Station and GUI Robot Simulator require Windows, Chromebook developers use a clean **Cloud Build -> GitHub Push -> Team Windows Laptop Deploy** workflow.

1. Building & Running Unit Tests in Codespaces
----------------------------------------------

Open the integrated terminal in your Codespace and use Gradle directly:

.. code-block:: bash

   # Compile robot code and run unit tests
   ./gradlew build

   # Compile only (faster check while editing)
   ./gradlew compileJava

   # Run unit tests only
   ./gradlew test

.. tip::

   Because there is no local WPILib VS Code extension menu on ChromeOS, Gradle commands in the terminal (``./gradlew build``) do the exact same compilation and verification as ``WPILib: Build Robot Code`` on Windows.

2. Uploading Web-Generated Files (Such as YAGSL Configs)
--------------------------------------------------------

Tools like the `YAGSL Configuration Tool <https://config.yagsl.com/>`_ run directly in Chrome:

1. Download the generated configuration ZIP to your Chromebook's **Downloads** folder and unzip it in the ChromeOS **Files** app.
2. Drag and drop the ``swerve/`` JSON files directly from ChromeOS **Files** into the ``src/main/deploy/swerve`` folder inside your Codespaces file explorer (or right-click the folder in Codespaces and select **Upload...**).
3. Run ``./gradlew build`` to verify everything compiles cleanly.

3. Simulating, Viewing AdvantageScope & Deploying to the Robot
--------------------------------------------------------------

When you are ready to run the GUI Robot Simulator, inspect live 2D/3D Field poses in AdvantageScope, or bench-test on the physical robot:

1. **Commit and push** your tested branch from Codespaces to GitHub:

   .. code-block:: bash

      git push

2. Move to a **shared team Windows Driver Station laptop** (or pair with a teammate on Windows).
3. Fetch and check out your branch on the Windows laptop:

   .. code-block:: bash

      git fetch origin
      git checkout <your-branch-name>
      git pull

4. From the Windows laptop, run ``WPILib: Simulate Robot Code`` with **AdvantageScope**—or connect to the robot and run ``WPILib: Deploy Robot Code`` following the :doc:`/course/testing/bench_testing` checklist.
5. After bench testing or a match, you can download ``.wpilog`` files from the team laptop (or review them together on the Windows workstation in AdvantageScope) to debug and iterate back in Codespaces.

Next Step
---------

Your Chromebook Codespaces workflow is ready—continue to :doc:`/course/wpilib_2027/index`.
