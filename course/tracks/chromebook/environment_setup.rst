Chromebook Environment Setup
============================

With **GitHub Codespaces**, you do not need to install Java, Gradle, Git, or VS Code on your Chromebook—everything runs inside a cloud Linux development container directly in Google Chrome.

1. Create a GitHub Account & Join MRA
-------------------------------------

1. Open `GitHub <https://github.com/>`_ in Chrome and sign in (or select **Sign up** to create a free account).
2. Share your **GitHub username** with your instructor.
3. Accept the invitation to join the **Milwaukee Robotics Academy (MRA)** GitHub organization.

.. tip::

   Personal GitHub accounts include a free monthly **GitHub Codespaces** allowance (and students can unlock additional free hours through `GitHub Education <https://education.github.com/>`_). Always **stop** your Codespace when you finish a session so you do not burn idle hours.

2. Check Chromebook Network & Allowlist Access
----------------------------------------------

If you are using a school-managed Chromebook, verify that Chrome can reach all required web tools without being blocked:

* `GitHub <https://github.com/>`_ and **GitHub Codespaces** (``*.github.dev`` and ``*.app.github.dev``) — Browser-based VS Code and cloud build environment.
* `Milwaukee Robotics Academy <https://milwaukeeroboticsacademy.org/>`_ and `Read the Docs <https://readthedocs.io/>`_ — Course materials and this curriculum.
* `WPILib Documentation <https://docs.wpilib.org/>`_ and `FRC Control System Overview <https://docs.wpilib.org/en/stable/docs/software/overview/control-system.html>`_ — Official WPILib reference.
* `YAGSL Documentation <https://yagsl.yassrobotics.com/>`_ and `YAGSL Configuration Tool <https://config.yagsl.com/>`_ — Generating swerve configuration JSON files directly in Chrome.
* `FRC Community <https://frc-community.org/>`_, `FRC Discord <https://discord.gg/frc>`_, and `FIRST Robotics YouTube <https://www.youtube.com/user/FIRSTRobotics>`_ — Tutorials and community help.
* `FRC Design <https://frcdesign.org>`_ and `Onshape <https://onshape.com>`_ — Browser-based CAD tools (also Chromebook-friendly).

.. tip::

   Need a complete domain, WebSocket, and Codespaces allowlist for your school IT department? See :doc:`/course/about/firewall_allowlist`.

3. Java & WPILib Build Environment in Codespaces
------------------------------------------------

When you open a repository in Codespaces, the container provides VS Code, Git, and a Linux terminal automatically.

.. note::

   **MRA WPILib 2027 Devcontainer (Coming Soon)**: Once MRA publishes a shared ``.devcontainer/devcontainer.json`` template preconfigured with **Java 25** and WPILib 2027 Gradle caches, new Codespaces will launch ready to build immediately. Until then, ask your instructor which repository or branch has Java 25 configured, or check ``java -version`` in the Codespaces terminal before running ``./gradlew build``.
