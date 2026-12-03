Odometry Basics
===============

Understanding odometry is essential for accurate field-oriented driving, autonomous path following, and vision fusion. Odometry estimates the robot's pose — **X position**, **Y position**, and **heading (theta)** — on the field using wheel encoders and the gyro (Pigeon 2).

For the underlying math and WPILib classes, review the official `WPILib Swerve Drive Odometry Guide <https://docs.wpilib.org/en/stable/docs/software/kinematics-and-odometry/swerve-drive-odometry.html>`_.

Logging Robot Pose to Telemetry
-------------------------------

Log your robot's ``Pose2d`` (and optional individual X, Y, and heading signals) in your swerve subsystem's ``periodic()`` method so you can inspect them live in AdvantageScope:

.. tab-set::

   .. tab-item:: 2027 WPILib (Telemetry API)

      .. code-block:: java

         private final TelemetryTable m_odometryTelemetry =
             Telemetry.getTable("Odometry/Swerve");

         // Inside your swerve subsystem's periodic() method:
         Pose2d pose = getPose();
         m_odometryTelemetry.log("Pose", pose); // Structured Pose2d for AdvantageScope 2D/3D Field
         m_odometryTelemetry.log("HeadingDeg", pose.getRotation().getDegrees());
         m_odometryTelemetry.log("X", pose.getX());
         m_odometryTelemetry.log("Y", pose.getY());

   .. tab-item:: 2026 WPILib (Legacy SmartDashboard)

      .. code-block:: java

         import edu.wpi.first.wpilibj.smartdashboard.SmartDashboard;

         // Legacy 2026 pattern (removed in WPILib 2027):
         SmartDashboard.putNumber("Odometry/Swerve/Heading", getPose().getRotation().getDegrees());
         SmartDashboard.putNumber("Odometry/Swerve/X", getPose().getX());
         SmartDashboard.putNumber("Odometry/Swerve/Y", getPose().getY());

.. tip::

   Build your code and run it in the WPILib Simulator to verify that ``Odometry/Swerve/Pose`` (as well as ``X``, ``Y``, and ``HeadingDeg``) updates smoothly in AdvantageScope as you drive. For full AdvantageScope 2D/3D Field visualization steps, see :doc:`/course/telemetry_logging/advantagescope_field`.
