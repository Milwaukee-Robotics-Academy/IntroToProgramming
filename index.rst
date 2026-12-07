FRC 2027 Programming with WPILib & YAGSL
========================================

Welcome to Milwaukee Robotics Academy's **2027 FRC Java Programming Curriculum**. This guide walks you step by step from environment and GitHub setup through **WPILib 2027 (Systemcore)**, the new **Telemetry & Tunables APIs**, **YAGSL Swerve Drive**, safe **Bench Testing**, **AdvantageScope Logging**, and **Responsible AI in FRC**.

Choose Your Track
-----------------

Start by choosing the onboarding track that matches your computer. After completing your track, all students follow the same shared core modules (click the **Windows** or **Chromebook** tab once on any shared page, and every tabbed instruction across the site will automatically switch to your track).

.. grid:: 1 1 2 2
   :gutter: 3

   .. grid-item-card:: Windows Track (Standard FRC Setup)
      :link: course/tracks/windows/index
      :link-type: doc

      For Windows laptops with local **WPILib 2027 VS Code**, **Robot Simulator**, **Desktop AdvantageScope**, and direct **Driver Station** deployment.

   .. grid-item-card:: Chromebook Track (GitHub Codespaces)
      :link: course/tracks/chromebook/index
      :link-type: doc

      For Chromebooks using browser-based **GitHub Codespaces**, **YAGSL Web Config**, and pushing branches to a shared team Windows Driver Station laptop.

How to Use This Course
----------------------

Work through the modules below in order:

1. **Choose Your Track** (:doc:`Windows <course/tracks/windows/index>` or :doc:`Chromebook <course/tracks/chromebook/index>`) — Set up your development environment, join the MRA GitHub organization, and learn your build, Git, and deployment workflow.
2. :doc:`course/wpilib_2027/index` — Learn the major 2027 breaking changes, migrate away from ``SmartDashboard`` to ``Telemetry``/``Tunables``, and upgrade 2026 robot code through hands-on labs.
3. :doc:`course/swerve_yagsl/index` — Configure a Pigeon 2 swerve drivetrain with YAGSL, simulate it on the AdvantageScope 2D Field, and log odometry.
4. :doc:`course/testing/index` — Follow the safety and Utility-mode bench testing checklist before driving on the floor.
5. :doc:`course/telemetry_logging/index` — Record ``.wpilog`` data with WPILib 2027's ``Telemetry`` and ``DataLogManager`` APIs, and visualize live telemetry, robot poses, and field locations in AdvantageScope.
6. :doc:`course/ai_in_frc/index` — Learn how to use AI coding assistants safely and responsibly—never trusting AI blindly, reviewing every line, and catching outdated APIs and safety bugs before code touches hardware.

Resources
---------

* :doc:`course/about/about_mra`
* :doc:`course/about/getting_help`
* :doc:`course/about/firewall_allowlist`
* `Milwaukee Robotics Academy Signup <https://www.milwaukeeroboticsacademy.org/programs/team-signup>`_

.. toctree::
   :maxdepth: 2
   :caption: 1. Choose Your Track
   :hidden:

   course/tracks/windows/index
   course/tracks/chromebook/index

.. toctree::
   :maxdepth: 2
   :caption: 2. WPILib 2027 & Systemcore
   :hidden:

   course/wpilib_2027/index

.. toctree::
   :maxdepth: 2
   :caption: 3. Swerve Drive with YAGSL
   :hidden:

   course/swerve_yagsl/index

.. toctree::
   :maxdepth: 2
   :caption: 4. Testing & Bring-Up
   :hidden:

   course/testing/index

.. toctree::
   :maxdepth: 2
   :caption: 5. Telemetry & Logging
   :hidden:

   course/telemetry_logging/index

.. toctree::
   :maxdepth: 2
   :caption: 6. Using AI in FRC
   :hidden:

   course/ai_in_frc/index

.. toctree::
   :maxdepth: 1
   :caption: Resources & Team Signup
   :hidden:

   course/about/about_mra
   course/about/getting_help
   course/about/firewall_allowlist
   Milwaukee Robotics Academy Signup <https://www.milwaukeeroboticsacademy.org/programs/team-signup>
