S7-1200 Pump Control

Training project developed in Siemens TIA Portal using an S7-1200 CPU and PLCSIM.



The purpose of this project is to practice structured PLC programming, pump control, fault handling, duty/standby coordination, and process simulation before further development on the S7-1500 platform.



Hardware and Software

PLC: Siemens SIMATIC S7-1200

CPU: CPU 1214C DC/DC/DC

Engineering: TIA Portal

Simulation: S7-PLCSIM

Programming language: LAD

Project Architecture

The application separates individual pump control, physical pump simulation, and two-pump coordination into reusable function blocks.



Main function blocks:



FB\_Pump - individual pump control and fault monitoring

FB\_PumpSimulation - simulation of pump start/stop feedback and failures

FB\_PumpPair - duty/standby coordination for two pumps

OB1 - main program execution

Instance data blocks are used for individual pump instances and simulation instances.



FB\_Pump

FB\_Pump provides reusable control and monitoring logic for an individual pump.



Main inputs

Start

Stop

Reset

MotorFault

PumpRunning

Level

StartTimeout

StopTimeout



Main outputs

PumpCommand

PermitToStart

FaultLatched

StartFailure

StopFailure

Implemented functionality

Start permissive calculation

Start and stop command handling

Motor fault monitoring

Latched fault handling

Pump running feedback monitoring

Start failure detection

Stop failure detection

Configurable start and stop monitoring times

Fault reset logic

Level-based start permissive and automatic stop

The current level logic uses two thresholds:



Start permissive above 30.0

Automatic stop below 20.0

This provides hysteresis between the start permissive and low-level stop conditions.



FB\_PumpSimulation

FB\_PumpSimulation provides a simple simulation of the physical response of a pump.



The simulation block is intentionally separated from FB\_Pump, allowing the control logic to be tested without physical equipment.



Inputs

Command

SimStartFailure

SimStopFailure

StartDelay

StopDelay



Output

Running

Implemented functionality

Configurable physical start delay

Configurable physical stop delay

Simulated running feedback

Start failure simulation

Stop failure simulation

The default start and stop delays are T#2s.



This block is used to test the start/stop monitoring and fault detection implemented in FB\_Pump.



FB\_PumpPair

FB\_PumpPair coordinates two pumps in an automatic duty/standby arrangement.



Main functionality

Automatic system start/stop demand

Duty pump selection

Pump A/B availability calculation

Automatic selection of an available pump

Out-of-service handling

Fault-based pump availability

No-pump-available detection

System reset handling

Start/stop requests for both pumps

Safe stop when leaving Auto mode

Duty/Standby Logic

DutySelect determines the preferred pump.



The control logic also evaluates whether each pump is available. A pump is considered unavailable when it has a latched fault or is marked out of service.



If the preferred pump cannot be used, the logic can request the other available pump.



If neither pump is available while system demand is active:



SystemDemand is reset.

NoPumpAvailable is set.

Mode Change Handling

A falling-edge detector monitors AutoMode.



When Auto mode is disabled, ModeChangeStopPulse is generated and the automatic system demand is removed.



This behavior was implemented to ensure predictable transition between operating modes.



Simulation and Testing

The project was tested using S7-PLCSIM without physical pumps.



Tests included:



Normal pump start

Normal pump stop

Delayed running feedback

Simulated start failure

Simulated stop failure

Motor fault handling

Fault reset behavior

Duty pump selection

Pump unavailable / out-of-service behavior

Switching between operating modes

No-pump-available condition

The tested behavior includes stopping active pump operation during mode transitions.



Current Development Stage

This S7-1200 project represents the first working and tested version of the pump control architecture.



The project is retained as a development milestone rather than being rewritten retrospectively.



Next Development Stage

The next stage is migration and further development on Siemens S7-1500.



Planned topics include:



S7-1500 architecture

SCL programming

Structured PLC data types

Improved reusable function blocks

Analog signal processing

PROFINET

HMI / WinCC

Drive integration

Diagnostics

Commissioning-oriented testing

The S7-1200 version will remain in this repository to document the progression from the initial LAD implementation toward a more structured S7-1500 automation project.

