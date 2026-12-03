2027 WPILib Telemetry & Data Logging
====================================

WPILib 2027 removes ``SmartDashboard``, ``Sendable``, and NetworkTables v3 in favor of the output-only **Telemetry API** (``Telemetry``, ``TelemetryTable``, ``TelemetryLoggable``) and the bidirectional **Tunables API** (``Tunables.addDouble(...)``, ``Selectable<T>``). For the official upstream specification and migration reference, see `WPILib Telemetry Documentation <https://github.com/wpilibsuite/allwpilib/blob/main/telemetry/doc/telemetry.md>`_ and :doc:`/course/wpilib_2027/telemetry_tunables`.

This page covers how to record full-robot ``.wpilog`` files and organize robot telemetry cleanly using the 2027 WPILib patterns.

1. Starting On-Robot Data Logging
---------------------------------

Start ``DataLogManager`` inside your ``Robot()`` constructor so every bench test, simulation run, and match is recorded automatically to a ``.wpilog`` file:

.. code-block:: java

   package frc.robot;

   import org.wpilib.framework.TimedRobot;
   import org.wpilib.system.DataLogManager;
   import org.wpilib.driverstation.DriverStation;

   public class Robot extends TimedRobot {
       public Robot() {
           // Starts automatic .wpilog recording (captures NetworkTables & console output)
           DataLogManager.start();

           // Also log Driver Station control state, match metadata, and joystick inputs
           DriverStation.startDataLog(DataLogManager.getLog());
       }
   }

.. tip::

   ``DataLogManager`` automatically manages log filenames (including match numbers when connected to FMS) and prunes the oldest log files if disk space runs low. By default, ``RobotBase`` registers a NetworkTables telemetry backend under the ``/Telemetry`` prefix, which ``DataLogManager`` captures into your ``.wpilog`` file.

2. Everyday Subsystem Pattern: ``Telemetry`` & ``TelemetryTable``
-----------------------------------------------------------------

For standalone values at the root table, call ``Telemetry.log(...)`` directly:

.. code-block:: java

   Telemetry.log("batteryVoltage", RobotController.getBatteryVoltage());
   Telemetry.log("enabled", DriverStation.isEnabled());
   Telemetry.log("RobotPose", m_poseEstimator.getEstimatedPosition());

When a subsystem publishes multiple related values every loop, store a ``TelemetryTable`` field using ``Telemetry.getTable("SubsystemName")``. Entries logged to that table are grouped automatically under ``/SubsystemName/...`` (for example, ``/Drive/leftVelocity``):

.. code-block:: java

   public final class DriveSubsystem extends SubsystemBase {
       private final TelemetryTable m_telemetry = Telemetry.getTable("Drive");

       @Override
       public void periodic() {
           m_telemetry.log("leftVelocity", m_leftEncoder.getRate());
           m_telemetry.log("rightVelocity", m_rightEncoder.getRate());
           m_telemetry.log("estimatedPose", m_poseEstimator.getEstimatedPosition());
           m_telemetry.log("ready", atVelocity());
       }
   }

You can also create nested subtables (such as ``m_telemetry.getTable("Vision")`` and ``m_telemetry.getTable("Odometry")``) to keep large subsystems organized.

3. Complex Objects: ``Field2d`` & ``TelemetryLoggable``
-------------------------------------------------------

* **Objects formerly sent once with ``SmartDashboard.putData()``** (like ``Field2d``): Log them periodically with ``Telemetry.log(...)`` so the backend keeps them refreshed:

  .. code-block:: java

     private final Field2d m_field = new Field2d();

     public void robotPeriodic() {
         m_field.setRobotPose(m_poseEstimator.getEstimatedPosition());
         Telemetry.log("Field", m_field);
     }

* **Custom multi-field objects (``TelemetryLoggable``)**: When you want a reusable snapshot or custom class to define its own subtable fields, implement ``TelemetryLoggable`` and log it with a single ``Telemetry.log(...)`` call:

  .. code-block:: java

     public final class DriveSnapshot implements TelemetryLoggable {
         private final Pose2d m_pose;
         private final double m_gyroYawDeg;
         private final boolean m_closedLoop;

         public DriveSnapshot(Pose2d pose, double gyroYawDeg, boolean closedLoop) {
             m_pose = pose;
             m_gyroYawDeg = gyroYawDeg;
             m_closedLoop = closedLoop;
         }

         @Override
         public String getTelemetryType() {
             return "DriveSnapshot";
         }

         @Override
         public void logTo(TelemetryTable table) {
             table.log("pose", m_pose);
             table.log("gyroYawDeg", m_gyroYawDeg);
             table.log("closedLoop", m_closedLoop);
         }
     }

     // Logged from robot code (populates /drive/pose, /drive/gyroYawDeg, /drive/closedLoop):
     Telemetry.log("drive", new DriveSnapshot(m_drive.getPose(), m_drive.getYawDeg(), true));

4. Keep Telemetry Separate from Tunables
----------------------------------------

Follow WPILib 2027's strict separation of concerns (see `Migration from WPILib 2026 <https://github.com/wpilibsuite/allwpilib/blob/main/telemetry/doc/telemetry.md#migration-from-wpilib-2026>`_):

* **Outbound state & sensors (write-only)**: Log with ``Telemetry.log(...)`` or ``TelemetryTable.log(...)``. Dashboards can read and graph these values, but cannot overwrite them.
* **Editable parameters (bidirectional)**: For any value that previously used ``SmartDashboard.getNumber(...)`` or another ``get*()`` call to feed dashboard edits back into robot behavior, use the **Tunables** API instead:

  .. code-block:: java

     private final TunableDouble m_intakeThrottle =
         Tunables.addDouble("Intake/throttle", 0.65);

     public void robotPeriodic() {
         m_intakeMotor.setThrottle(m_intakeThrottle.get());
     }

* **Startup & fault messages**: Use ``DriverStationDisplay`` (ANSI console output) for high-visibility startup health checks and hardware faults.

5. Prefer Structured Types Over Raw Numbers
-------------------------------------------

``Telemetry.log(...)`` automatically serializes WPILib ``StructSerializable`` and ``ProtobufSerializable`` objects—such as ``Pose2d``, ``Pose3d``, ``ChassisVelocities``, and ``SwerveModuleVelocity[]``—without manually unpacking them into raw ``double[]`` arrays.

For collections or arrays of structured objects, pass the struct serializer explicitly:

.. code-block:: java

   m_telemetry.log("plannedPath", plannedPoses, Pose2d.struct);

Structured entries are automatically recognized by **AdvantageScope** for 2D/3D field rendering, swerve module visualization, and trajectory overlays.

What to Log on Every Robot
--------------------------

As a baseline checklist for 2027 robots, log at least:

* **Drivetrain**: Estimated ``Pose2d``, vision-estimated ``Pose2d`` (if used), desired vs. measured ``ChassisVelocities``, ``SwerveModuleVelocity[]``, and Pigeon 2 gyro heading.
* **Mechanisms**: Target setpoints vs. measured positions/RPMs, motor currents, limit switches/sensors, and active command names.
* **System Health**: Battery voltage, brownout/CAN fault flags, and Driver Station match/alliance state.

References
----------

* `WPILib Telemetry API Design & Migration Guide <https://github.com/wpilibsuite/allwpilib/blob/main/telemetry/doc/telemetry.md#migration-from-wpilib-2026>`_
* `WPILib 2027 Yearly Changelog <https://docs.wpilib.org/en/2027/docs/yearly-overview/yearly-changelog.html>`_
