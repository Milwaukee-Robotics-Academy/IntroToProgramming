Observability: Telemetry, Tunables & Logging
============================================

Starting in WPILib 2027 (introduced in Alpha 7), ``SmartDashboard``, ``Sendable``, ``SendableChooser``, and NetworkTables v3 are removed, along with the legacy SmartDashboard and Shuffleboard desktop applications.

The New Architecture
--------------------

Observability in WPILib 2027 is split into explicit, uni-directional design patterns so dashboard edits cannot accidentally corrupt read-only sensor telemetry (see the official `WPILib Telemetry Documentation <https://github.com/wpilibsuite/allwpilib/blob/main/telemetry/doc/telemetry.md#migration-from-wpilib-2026>`_):

* **Telemetry (Write-Only Outbound Data)**: Replaces ``SmartDashboard.put*()`` and ``SmartDashboard.putData()`` for publishing robot state, poses, velocities, and subsystem health to dashboards or log files.

  * ``Telemetry`` — Static convenience facade over the root table (``Telemetry.log(...)``, ``Telemetry.getTable(...)``).
  * ``TelemetryTable`` — Hierarchical namespace for grouping related telemetry values (e.g., ``Telemetry.getTable("Drive")``).
  * ``TelemetryLoggable`` — Interface for complex objects that publish themselves into a table via ``logTo(TelemetryTable table)``.
  * ``TelemetryEntry`` — Backend-facing sink for individual values.

* **Tunables & Selectable (Bidirectional Dashboard Controls)**: Replaces ``SmartDashboard.get*()`` and ``SendableChooser`` for values meant to be edited from a dashboard (PID gains, throttle setpoints, autonomous routines), using ``Tunables.addDouble(...)`` and ``Selectable<T>``.
* **DriverStationDisplay (ANSI Console)**: Built-in terminal output stream on the 2027 Driver Station supporting ANSI color codes for immediate state and error reporting during match startup.
* **Modern Dashboards**: Use **AdvantageScope**, **Glass**, or **Elastic** instead of SmartDashboard or Shuffleboard.

Migration Examples: 2026 vs. 2027
---------------------------------

Subsystem Output (``SmartDashboard.put*`` -> ``TelemetryTable``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. tab-set::

   .. tab-item:: 2027 WPILib (TelemetryTable)

      .. code-block:: java

         private final TelemetryTable m_driveTelemetry =
             Telemetry.getTable("Drive");

         public void robotPeriodic() {
             m_driveTelemetry.log("leftVelocity", m_leftEncoder.getRate());
             m_driveTelemetry.log("rightVelocity", m_rightEncoder.getRate());
             m_driveTelemetry.log("ready", atVelocity());
         }

   .. tab-item:: 2026 WPILib (Legacy SmartDashboard)

      .. code-block:: java

         public void robotPeriodic() {
             SmartDashboard.putNumber("Drive/leftVelocity", m_leftEncoder.getRate());
             SmartDashboard.putNumber("Drive/rightVelocity", m_rightEncoder.getRate());
             SmartDashboard.putBoolean("Drive/ready", atVelocity());
         }

Structured Values & ``Field2d`` (``putNumberArray`` / ``putData`` -> ``Telemetry.log``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. tab-set::

   .. tab-item:: 2027 WPILib (Telemetry)

      .. code-block:: java

         private final Field2d m_field = new Field2d();

         public void robotPeriodic() {
             // Pose2d serializes automatically as a WPILib Struct
             Telemetry.log("RobotPose", m_poseEstimator.getEstimatedPosition());

             // Complex objects like Field2d are logged periodically instead of once in robotInit()
             m_field.setRobotPose(m_poseEstimator.getEstimatedPosition());
             Telemetry.log("Field", m_field);
         }

   .. tab-item:: 2026 WPILib (Legacy SmartDashboard)

      .. code-block:: java

         private final Field2d m_field = new Field2d();

         public void robotInit() {
             SmartDashboard.putData("Field", m_field);
         }

         public void robotPeriodic() {
             Pose2d pose = m_poseEstimator.getEstimatedPosition();
             SmartDashboard.putNumberArray(
                 "RobotPose",
                 new double[] { pose.getX(), pose.getY(), pose.getRotation().getRadians() });
             m_field.setRobotPose(pose);
         }

Dashboard Tuning (``SmartDashboard.get*`` -> ``Tunables``)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. tab-set::

   .. tab-item:: 2027 WPILib (Tunables)

      .. code-block:: java

         private final TunableDouble m_intakeThrottle =
             Tunables.addDouble("Intake/throttle", 0.65);

         public void robotPeriodic() {
             m_intakeMotor.setThrottle(m_intakeThrottle.get());
         }

   .. tab-item:: 2026 WPILib (Legacy SmartDashboard)

      .. code-block:: java

         private double m_intakeSpeed = 0.65;

         public void robotPeriodic() {
             SmartDashboard.putNumber("Intake/speed", m_intakeSpeed);
             m_intakeSpeed = SmartDashboard.getNumber("Intake/speed", m_intakeSpeed);
             m_intakeMotor.set(m_intakeSpeed);
         }

.. admonition:: Software Lab 2 — Telemetry Refactor

   **Goal**: Remove all legacy SmartDashboard dependencies from a subsystem and ``RobotContainer``.

   1. Strip all ``SmartDashboard``, ``Sendable``, and ``SendableChooser`` imports from one subsystem and ``RobotContainer``.
   2. Migrate outbound sensor and state reads to ``Telemetry.log(...)`` or a subsystem ``TelemetryTable`` (``Telemetry.getTable(...)``).
   3. Convert dashboard-editable constants (formerly ``SmartDashboard.getNumber(...)``) to ``Tunables.addDouble(...)`` and autonomous choosers to ``Selectable<T>``.
   4. Run the robot in simulation and verify your topics appear cleanly under ``NT/Telemetry/`` in AdvantageScope.

References
----------

* `WPILib Telemetry API Design & Migration Guide <https://github.com/wpilibsuite/allwpilib/blob/main/telemetry/doc/telemetry.md#migration-from-wpilib-2026>`_
* `WPILib 2027 Yearly Changelog <https://docs.wpilib.org/en/2027/docs/yearly-overview/yearly-changelog.html>`_
* `Chief Delphi — Telemetry & Tunable API Discussion <https://www.chiefdelphi.com/t/telemetry-tunable-api/523577>`_
* `WPILib Dashboard Overview <https://docs.wpilib.org/en/stable/docs/software/dashboards/dashboard-intro.html>`_
* `Legacy SmartDashboard Documentation (for migration reference) <https://docs.wpilib.org/en/stable/docs/software/dashboards/smartdashboard/index.html>`_
