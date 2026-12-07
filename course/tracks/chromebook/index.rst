Chromebook Track (GitHub Codespaces)
====================================

Use this track if you are developing on a **Chromebook** (including school-managed Chromebooks where installing local software is restricted). Instead of installing WPILib locally, you will write, build, and test robot Java code right inside Chrome using **GitHub Codespaces**.

What Works on a Chromebook vs. a Team Windows Laptop
----------------------------------------------------

.. list-table::
   :widths: 35 35 30
   :header-rows: 1

   * - Task
     - On Your Chromebook
     - On a Team Windows Laptop
   * - Writing Java, Git commits, branches & PRs
     - **Yes** (GitHub Codespaces in Chrome)
     - Yes
   * - Compiling code & running JUnit tests (``./gradlew build``)
     - **Yes** (Codespaces terminal)
     - Yes
   * - Generating YAGSL JSON configs (``config.yagsl.com``)
     - **Yes** (Web browser)
     - Yes
   * - GUI Robot Simulator & Desktop AdvantageScope
     - Limited (headless build/tests only in browser)
     - **Yes** (Full Sim GUI & 2D/3D Field)
   * - FRC Driver Station & Deploying to Robot
     - **No** (Driver Station is Windows-only)
     - **Yes** (Pull your GitHub branch & deploy)

Track Objectives
----------------

By the end of this track, you will be able to:

* Set up your GitHub account, join the MRA organization, and verify Chromebook network access for GitHub Codespaces.
* Launch repositories in **GitHub Codespaces**, work on branches, commit/push changes, and stop Codespaces when finished to conserve free monthly hours.
* Compile and unit-test code in Codespaces, then push your branch to GitHub for AdvantageScope simulation and robot deployment on a shared team Windows Driver Station laptop.

After finishing these three pages, continue directly into **Module 2: WPILib 2027 & Systemcore** (click the **Chromebook** tab once on any page, and every tabbed instruction across the site will automatically switch to Chromebook!).

.. toctree::
   :maxdepth: 1

   environment_setup
   codespaces_and_git
   sim_and_deploy
