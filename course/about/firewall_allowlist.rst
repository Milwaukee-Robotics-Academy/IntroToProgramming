School Firewall & IT Allowlist
==============================

School networks, content filters, and managed Chromebooks often block developer domains, Maven/Gradle package servers, vendor firmware hosts, or WebSocket connections required for FRC programming.

This page provides an **overly inclusive** allowlist that mentors and teachers can hand directly to school or district IT teams at the start of the season so students on both **Windows** and **Chromebook (GitHub Codespaces)** tracks can work without interruptions.

.. tip::

   At the bottom of this page, you will find a single :ref:`copy-paste domain list <course/about/firewall_allowlist:Copy-Paste Wildcard List for IT Tickets>` and important notes on **WebSockets**, **SSL/TLS inspection**, and **local robot networking**.

1. MRA, Curriculum & FIRST Competition Sites
--------------------------------------------

.. list-table::
   :widths: 45 55
   :header-rows: 1

   * - Domain(s)
     - Purpose
   * - ``*.milwaukeeroboticsacademy.org``, ``milwaukeeroboticsacademy.org``
     - Milwaukee Robotics Academy curriculum, programs, and team signup.
   * - ``*.readthedocs.io``, ``*.readthedocs.org``
     - Hosts this curriculum and many FRC/WPILib documentation sites.
   * - ``*.firstinspires.org``, ``firstinspires.org``, ``*.firstfrc.blob.core.windows.net``
     - Official FIRST dashboard, FRC Game Manual PDFs, field drawings, and event info.
   * - ``*.thebluealliance.com``, ``*.statbotics.io``
     - Match schedules, results, scouting data, and event analytics.

2. WPILib, Systemcore, Java, Gradle & Package Managers
------------------------------------------------------

Robot code will **not compile** unless Gradle can download WPILib libraries, Java toolchains, and third-party vendor dependencies:

.. list-table::
   :widths: 45 55
   :header-rows: 1

   * - Domain(s)
     - Purpose
   * - ``*.wpilib.org``, ``docs.wpilib.org``, ``frcmaven.wpi.edu``, ``packages.wpilib.org``
     - Official WPILib 2027 docs, Maven artifacts, and installer packages.
   * - ``*.gradle.org``, ``services.gradle.org``, ``plugins.gradle.org``, ``downloads.gradle.org``
     - Gradle wrapper downloads and GradleRIO build plugins.
   * - ``repo.maven.apache.org``, ``repo1.maven.org``, ``*.maven.org``, ``central.sonatype.com``, ``oss.sonatype.org``, ``s01.oss.sonatype.org``, ``jitpack.io``
     - Core Java/Maven dependency repositories used during ``./gradlew build``.
   * - ``*.adoptium.net``, ``*.azul.com``, ``download.oracle.com``
     - Java / JDK 25 toolchain downloads.
   * - ``*.ni.com``, ``download.ni.com``
     - NI FRC Game Tools and FRC Driver Station (Windows laptops).
   * - ``pypi.org``, ``*.pypi.org``, ``files.pythonhosted.org``
     - Optional Python tooling (RobotPy, Sphinx local docs builds).

3. GitHub, GitHub Codespaces & VS Code (Critical for Chromebooks)
-----------------------------------------------------------------

Required for source control on all machines and **essential** for the Chromebook GitHub Codespaces track:

.. list-table::
   :widths: 45 55
   :header-rows: 1

   * - Domain(s)
     - Purpose
   * - ``github.com``, ``*.github.com``, ``api.github.com``, ``education.github.com``, ``git-scm.com``
     - Git repositories, pull requests, issues, MRA organization, and Git installer.
   * - ``*.githubusercontent.com``, ``raw.githubusercontent.com``, ``objects.githubusercontent.com``, ``release-assets.githubusercontent.com``, ``codeload.github.com``, ``github.githubassets.com``
     - Downloading release zips, vendordeps JSON files, raw docs, and Git objects.
   * - ``*.github.dev``, ``*.app.github.dev``, ``*.preview.app.github.dev``, ``*.github.io``
     - **GitHub Codespaces** browser IDE, forwarded ports, and GitHub Pages docs.
   * - ``code.visualstudio.com``, ``update.code.visualstudio.com``, ``marketplace.visualstudio.com``, ``*.visualstudio.com``, ``*.vscode-cdn.net``, ``*.vscode-unpkg.net``, ``*.gallerycdn.vsassets.io``, ``*.tunnels.api.visualstudio.com``, ``az764295.vo.msecnd.net``, ``*.blob.core.windows.net``
     - VS Code extensions, WPILib extension dependencies, and Codespaces web assets.
   * - ``ghcr.io``, ``*.pkg.github.com``, ``mcr.microsoft.com``, ``*.docker.io``, ``registry-1.docker.io``, ``auth.docker.io``, ``production.cloudflare.docker.com``
     - Container registries used to pull GitHub Codespaces devcontainer images.

4. FRC Hardware Vendors, YAGSL & Firmware Tools
-----------------------------------------------

Required for installing ``vendordeps`` libraries, generating swerve configs, and updating motor controller / sensor / radio firmware:

.. list-table::
   :widths: 45 55
   :header-rows: 1

   * - Domain(s)
     - Purpose
   * - ``*.yagsl.com``, ``config.yagsl.com``, ``*.yassrobotics.com``, ``yagsl.yassrobotics.com``, ``*.broncbotz.org``
     - YAGSL swerve drive documentation and web-based JSON configuration generator.
   * - ``*.ctr-electronics.com``, ``v6.docs.ctr-electronics.com``, ``maven.ctr-electronics.com``
     - CTRE Phoenix 6 (Pigeon 2, CANcoder, TalonFX), Tuner X, and Maven artifacts.
   * - ``*.revrobotics.com``, ``docs.revrobotics.com``, ``maven.revrobotics.com``, ``software-metadata.revrobotics.com``
     - REVLib (SPARK MAX / SPARK Flex), REV Hardware Client, and firmware updates.
   * - ``*.reduxrobotics.com``, ``docs.reduxrobotics.com``, ``maven.reduxrobotics.com``, ``frcsdk.reduxrobotics.com``
     - Redux Robotics (Canandgyro, Canandcolor, Alchemist) SDK and Maven repo.
   * - ``*.studica.com``, ``dev.studica.com``, ``*.kauailabs.com``
     - Studica / navX gyro libraries and documentation.
   * - ``*.playingwithfusion.com``, ``*.thethriftybot.com``, ``*.grapple.robotics``
     - Playing With Fusion, ThriftyBot (ThriftyLib), and Grapple Robotics (LaserCAN).
   * - ``*.vivid-hosting.net``, ``frc-radio.vivid-hosting.net``
     - VH-109 FRC robot radio configuration documentation and firmware downloads.
   * - ``*.andymark.com``, ``*.wcproducts.com``, ``*.swervedrivespecialties.com``
     - Mechanical specs, gear ratios, CAD models, and part documentation.
   * - ``storage.googleapis.com``, ``*.googleapis.com``
     - Cloud storage buckets used by several FRC vendors and build tools for artifacts.

5. Telemetry, Path Planning, Vision & Simulation Tools
------------------------------------------------------

.. list-table::
   :widths: 45 55
   :header-rows: 1

   * - Domain(s)
     - Purpose
   * - ``*.advantagescope.org``, ``docs.advantagescope.org``, ``*.advantagekit.org``, ``docs.advantagekit.org``, ``*.littletonrobotics.org``
     - AdvantageScope telemetry/log viewer tutorials, downloads, and AdvantageKit docs.
   * - ``*.pathplanner.dev``, ``pathplanner.dev``, ``3015rangerrobotics.github.io``, ``*.sleipnirgroup.com``, ``choreo.autos``
     - Autonomous path planning (PathPlanner & Choreo) docs and vendor dependencies.
   * - ``*.photonvision.org``, ``docs.photonvision.org``, ``maven.photonvision.org``, ``*.limelightvision.io``, ``docs.limelightvision.io``, ``downloads.limelightvision.io``
     - AprilTag vision processing (PhotonVision & Limelight) docs, images, and Maven repos.
   * - ``*.reca.lc``, ``reca.lc``
     - ReCalc FRC mechanical, drivetrain, and motor calculators.

6. CAD, Mechanical Design & Team Collaboration
----------------------------------------------

.. list-table::
   :widths: 45 55
   :header-rows: 1

   * - Domain(s)
     - Purpose
   * - ``*.onshape.com``, ``cad.onshape.com``, ``*.onshape.dev``
     - Browser-based CAD (works on Chromebooks; requires WebGL and WebSockets).
   * - ``*.frcdesign.org``, ``frcdesign.org``
     - FRC Design CAD learning curriculum and parts libraries.
   * - ``*.autodesk.com``, ``*.mcmaster.com``, ``*.grabcad.com``
     - Optional CAD tools and off-the-shelf hardware STEP/CAD downloads.
   * - ``docs.google.com``, ``drive.google.com``, ``sheets.google.com``, ``slides.google.com``
     - Shared team notes, wiring tables, CAN ID sheets, and BOMs.

7. FRC Community, Documentation & Video Tutorials
-------------------------------------------------

.. list-table::
   :widths: 45 55
   :header-rows: 1

   * - Domain(s)
     - Purpose
   * - ``*.chiefdelphi.com``, ``chiefdelphi.com``, ``*.frc-community.org``, ``theopenalliance.com``
     - Primary FRC technical Q&A forums, WPILib 2027 design discussions, and build blogs.
   * - ``discord.com``, ``*.discord.com``, ``discord.gg``, ``*.discordapp.com``, ``*.discordapp.net``
     - Real-time FRC, WPILib, and YAGSL community support channels.
   * - ``youtube.com``, ``*.youtube.com``, ``youtu.be``, ``*.ytimg.com``, ``*.googlevideo.com``, ``youtube-nocookie.com``
     - Embedded curriculum videos, FIRST updates, and WPILib/VS Code tutorials.
   * - ``docs.oracle.com``, ``dev.java``, ``stackoverflow.com``, ``*.stackoverflow.com``
     - Java 25 language reference and troubleshooting.

8. AI Coding Assistants (Optional — Per School Policy)
------------------------------------------------------

If your school/team allows AI coding assistants for :doc:`/course/ai_in_frc/index`, IT may also need to allow:

* **Google Gemini / AI Studio**: ``gemini.google.com``, ``aistudio.google.com``, ``generativelanguage.googleapis.com``
* **GitHub Copilot**: ``api.githubcopilot.com``, ``copilot-proxy.githubusercontent.com``, ``*.individual.githubcopilot.com``
* **Other common assistants (if approved by district)**: ``chatgpt.com``, ``claude.ai``

Technical Notes for School IT Administrators
--------------------------------------------

.. warning::

   **SSL/TLS Inspection (MITM Proxies) Breaks Java & Gradle Builds**:
   If the school firewall decrypts and re-signs HTTPS traffic with a district root certificate, **Gradle** (``./gradlew build``), **Git**, and **GitHub Codespaces** will frequently fail with ``PKIX path building failed`` or certificate errors. Either **bypass TLS decryption** for the developer/Maven/GitHub domains above or install the district root CA into the WPILib JDK ``cacerts`` truststore.

* **Required Outbound Protocols**:

  * **HTTPS (``443/TCP``)** for all web, Git, Maven, and Gradle traffic.
  * **Secure WebSockets (``wss://`` on ``443/TCP``)** — required for **GitHub Codespaces**, **Onshape**, and **Discord**.
  * **SSH (``22/TCP``)** — optional (Git over HTTPS on port 443 works if port 22 is blocked).

* **Local Robot Bench-Testing Network (No Internet Required)**:

  * Windows Driver Station laptops connect locally over Ethernet or robot Wi-Fi to ``10.TE.AM.x`` (and USB tether ``172.22.11.2``).
  * Local Windows firewall rules should permit **mDNS (``5353/UDP``)**, **Driver Station (``1110/UDP``, ``1150/UDP``, ``1735/TCP``)**, **NetworkTables 4 (``5810/TCP``)**, and **FRC team ports (``5800-5810/TCP+UDP``)**.

Copy-Paste Wildcard List for IT Tickets
---------------------------------------

.. code-block:: text

   # MRA, Docs & FIRST
   *.milwaukeeroboticsacademy.org
   *.readthedocs.io
   *.readthedocs.org
   *.firstinspires.org
   *.firstfrc.blob.core.windows.net
   *.thebluealliance.com
   *.statbotics.io

   # WPILib, Java, Gradle, Maven & NI
   *.wpilib.org
   frcmaven.wpi.edu
   *.gradle.org
   *.maven.org
   repo.maven.apache.org
   central.sonatype.com
   oss.sonatype.org
   s01.oss.sonatype.org
   jitpack.io
   *.adoptium.net
   *.azul.com
   download.oracle.com
   *.ni.com
   pypi.org
   *.pypi.org
   files.pythonhosted.org

   # GitHub, Codespaces & VS Code
   github.com
   *.github.com
   *.githubusercontent.com
   *.github.dev
   *.app.github.dev
   *.github.io
   github.githubassets.com
   ghcr.io
   *.pkg.github.com
   git-scm.com
   *.visualstudio.com
   *.vscode-cdn.net
   *.vscode-unpkg.net
   *.gallerycdn.vsassets.io
   az764295.vo.msecnd.net
   *.blob.core.windows.net
   mcr.microsoft.com
   *.docker.io
   production.cloudflare.docker.com

   # FRC Vendors & YAGSL
   *.yagsl.com
   *.yassrobotics.com
   *.broncbotz.org
   *.ctr-electronics.com
   *.revrobotics.com
   *.reduxrobotics.com
   *.studica.com
   *.kauailabs.com
   *.playingwithfusion.com
   *.thethriftybot.com
   *.grapple.robotics
   *.vivid-hosting.net
   *.andymark.com
   *.wcproducts.com
   *.swervedrivespecialties.com
   storage.googleapis.com

   # Telemetry, Path Planning, Vision & Calculators
   *.advantagescope.org
   *.advantagekit.org
   *.littletonrobotics.org
   *.pathplanner.dev
   3015rangerrobotics.github.io
   *.sleipnirgroup.com
   choreo.autos
   *.photonvision.org
   *.limelightvision.io
   *.reca.lc

   # CAD, Docs & Collaboration
   *.onshape.com
   *.onshape.dev
   *.frcdesign.org
   *.autodesk.com
   *.mcmaster.com
   *.grabcad.com
   docs.google.com
   drive.google.com
   sheets.google.com
   slides.google.com

   # FRC Community, Forums & Video Tutorials
   *.chiefdelphi.com
   *.frc-community.org
   theopenalliance.com
   discord.com
   *.discord.com
   discord.gg
   *.discordapp.com
   *.discordapp.net
   youtube.com
   *.youtube.com
   youtu.be
   *.ytimg.com
   *.googlevideo.com
   youtube-nocookie.com
   docs.oracle.com
   dev.java
   stackoverflow.com
   *.stackoverflow.com
