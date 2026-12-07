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

1. **Choose Your Track (Windows or Chromebook)** — Set up your development environment, join the MRA GitHub organization, and learn your build, Git, and deployment workflow.
2. **WPILib 2027 & Systemcore** — Learn the major 2027 breaking changes, migrate away from ``SmartDashboard`` to ``Telemetry``/``Tunables``, and upgrade 2026 robot code through hands-on labs.
3. **Swerve Drive with YAGSL** — Configure a Pigeon 2 swerve drivetrain with YAGSL, simulate it on the AdvantageScope 2D Field, and log odometry.
4. **Testing & Bring-Up** — Follow the safety and Utility-mode bench testing checklist before driving on the floor.
5. **Telemetry & Logging** — Record ``.wpilog`` data with WPILib 2027's ``Telemetry`` and ``DataLogManager`` APIs, and visualize live telemetry, robot poses, and field locations in AdvantageScope.
6. **Using AI in FRC** — Learn how to use AI coding assistants safely and responsibly—never trusting AI blindly, reviewing every line, and catching outdated APIs and safety bugs before code touches hardware.

.. toctree::
   :maxdepth: 2
   :caption: 1. Choose Your Track

   course/tracks/windows/index
   course/tracks/chromebook/index

.. toctree::
   :maxdepth: 2
   :caption: 2. WPILib 2027 & Systemcore

   course/wpilib_2027/index

.. toctree::
   :maxdepth: 2
   :caption: 3. Swerve Drive with YAGSL

   course/swerve_yagsl/index

.. toctree::
   :maxdepth: 2
   :caption: 4. Testing & Bring-Up

   course/testing/index

.. toctree::
   :maxdepth: 2
   :caption: 5. Telemetry & Logging

   course/telemetry_logging/index

.. toctree::
   :maxdepth: 2
   :caption: 6. Using AI in FRC

   course/ai_in_frc/index

.. toctree::
   :maxdepth: 1
   :caption: Resources & Team Signup

   course/about/about_mra
   course/about/getting_help
   Milwaukee Robotics Academy Signup <https://www.milwaukeeroboticsacademy.org/programs>
