# Summary
The Concept of Operations or "ConOps" is the narrative of using the AgOpen software and related hardware ("the system"). It describes, at a high level, the desired behavior and interactions with the system and serves as a guide for development of requirements, controls, designs, and tests. 

# Definitions
The key words "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", and "MAY" in this document are to be interpreted as described in the IETF RFC 2119 as found at http://www.ietf.org/rfc/rfc2119.txt. "MUST", "MUST NOT", "REQUIRED", "RECOMMENDED",  and "OPTIONAL" are not to be used in this document. 

**Vehicle:** The equipment that includes motor and drive, steering, and mounting points. A typical example would be a tractor or the base of a combine.

**Implement:** The tool attached to the vehicle that performs the work. Examples include plows, floats, harrows, planters, spray booms, and combine decks. Note that this may or may not be separable from the vehicle

**IMU:** Inertial Measurement Unit- a suite of sensors that are used to detect rotation and acceleration. Typically include multi-axis accelerometers, gyroscopes, and magnetometers. Provide raw, unfused readings in most cases.

**MARG:** Magnetic, Angular Rate, and Gravity - a sensor suite that detects multi-axis acceleration, rotation, and magnetic heading. Often used as synonym for IMU, sometimes incorrectly used to refer to AHRS.

**AHRS:** Attitude and Heading Reference System - a system that uses IMU/MARG sensors along with data fusion, filtering, and processing to provide roll, pitch, yaw, and direction information.

**GNSS:** Global Navigation Satellite System - any of GPS, GLONASS, Galileo, Beidou, etc systems that use satellite signals to localize a receiver's position on Earth.

**dGNSS:** Differential GNSS - a GNSS system that uses wide area correction signals to improve spatial resolution

**RTK-GNSS:** Real-Time Kinetic GNSS - a GNSS system that uses a second, local base-station base-station receiver which is at a well known position. The base-station communicates correction data to RTK-enabled receivers in the area improving the spatial resolution beyond that of dGNSS

# System Installation
The user SHOULD be able to install the software package ("AgOpen") on standard x86 computer hardware with a host OS of Windows, Linux, or MacOS. "AgOpen" MAY be install able on an embedded system (e.g. a raspberry pi). Self contained installer containing all dependencies MAY be provided for Windows 7 and 10, Linux Ubuntu 18.04 LTS, and MacOS 10.13 and 10.14.

Additional hardware MAY be necessary to be installed on the vehicle to be controlled. This hardware can include GPS, IMU, AHRS, steering motors, and similar. The hardware installation SHOULD NOT interfere with normal operations of the vehicle, require bypassing safety functions, or substantially alter existing systems and subsystems including but not limited to the Engine Control Unit, steering, hydraulics, chassis, and drive train.

A RTK-GNSS base station MAY be required at the site where the vehicle is to be operated.

# System Configuration
Additional configuration MAY be required the system is installed. This can be divided into vehicle configuration, implement configuration, and field configuration. 

## Vehicle Configuration
Post installation calibration and configuration SHOULD be done for all attached sensors, in-situ where possible. Any resulting calibration constants SHALL be manually editable but SHOULD be settable using automated and machine-guided calibration procedures. These calibrations MAY be vehicle dependent, but SHOULD NOT be time or temperature dependent.

## Implement Configuration
The implement(s) to be used similarly require settings and definitions. These MAY include such information as hitch length and type, width, available work switches, etc. An implement MAY have controllable units exposed as work-switches, where each switch controls work done over a specified region of the implement.

## Field Configuration
Each field SHALL be defined by a set of geo-coordinates that SHALL be settable by driving the edge of the field in the vehicle and MAY be entered by e.g. , construction of a shape file using QGIS or similar, construction of a KML file using Google Earth of similar, or GNSS based survey points. Additional information regarding "no-travel" zones, headlands/turn-rows, pathing information, etc. MAY be supported

# Typical Usage
The three typical use-cases for AgOpen are described here as exemplars. These cases SHALL be supported, but additional operational cases SHOULD be possible. The first case represents the minimal automation case, where an indicator is provided to the operator for when they are on and off course as well as when a work switch should be enabled or disabled. The second increases the automation by steering the vehicle during across/around the field, but does not handle speed, turns, and managing the implement. The final case is a fully autonomous system, where a human operator is not required to be on the vehicle. All steering, implement management, speed, etc. are controlled by the system.

## Light-bar guided manual steer
In this use-case the operator is in full control of the vehicle and implement at all times. They start the AgOpen system, select the appropriate vehicle, implement, and field. A display SHALL indicate the vehicle position, relative implement position, field boundaries, no-travel zones, and a set of paths to be traversed. The operator SHALL be provided one or more indicators for direction and relative magnitude of steering input required to move the implement to the current path. Additional indicators SHOULD be provided for activation/deactivation/state of the implement when sensible.

## Automated steer, manual turn
The next major step in machine assistance is to automate the steering of the vehicle during passes across/around the field, but to require operator intervention during turns. A display SHALL provide indication of the vehicle position, relative implement position, field boundaries, no-travel zones, and traversal paths. Path error indication, work tracking, and work switch control SHOULD be available via the user interface. The AgOpen system SHALL NOT attempt to control the implement state or steering while in the turn rows. Additionally, the auto steer system SHALL disengage with any operator steering input.

## Fully Autonomous
At the extreme is a fully autonomous system where all control of the vehicle and implement are handled by the AgOpen system. In this mode a display MAY be provided on the vehicle and a remote display SHOULD be made available for the operator. Control of vehicle speed, steering, and implement work/state SHALL be by the AgOpen system after the system is initialized and a job is started. The vehicle SHALL navigate the field, and exit the field to a stop point at the end of a job.