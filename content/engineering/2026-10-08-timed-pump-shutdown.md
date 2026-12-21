---
title: "Designing and Commissioning a Timed Pump Shutdown Function to Reduce Unnecessary Auxiliary Power"
date: 2026-10-08
draft: false

categories:
  - Engineering

tags:
  - instrumentation
  - control-system
  - emerson-ovation
  - energy-efficiency
  - pump
  - optimization
---

A utility water pump was identified as a potential source of avoidable auxiliary power consumption.

The pump was normally started when different plant users required water for temporary activities such as cleaning, civil work, gardening and other utility requirements.

The issue was not equipment failure.

The pump could remain running after the actual water requirement had ended because the person requesting the water and the operator controlling the pump were not always the same person.

This created an opportunity for a control-system improvement.

Instead of introducing additional hardware, I developed an optional timed shutdown function using the existing Emerson Ovation Distributed Control System (DCS).

## The Operational Problem

When water was required for a temporary activity, the operator started the pump. After the activity was completed, the user did not always communicate immediately with the operator.

As a result, the pump could continue running without a corresponding water demand.

The objective was to reduce this unnecessary running time through a simple, operator-controlled facility.

## Proposed Solution

The proposed operating philosophy was:

1. A user requests the pump for an estimated duration.
2. The operator starts the required pump.
3. The operator selects and activates the timer.
4. The pump operates normally during the selected period.
5. The pump automatically stops when the timer expires.

The timer was designed as an additional operating facility. It would not replace existing pump operating modes or protective functions.

## Control Function Development

The concept was subsequently developed into an operational DCS function.

I independently designed the control logic in Emerson Ovation Control Builder and developed the operator interface in Graphics Builder.

The function was implemented separately for Pump-A and Pump-B, allowing independent timer operation.

The operator can select a target duration between 1 and 120 minutes, activate the timer and monitor its progress.

The interface provides:

- Selected timer target
- Elapsed time
- Remaining time
- Pump-running indication
- Activate command
- Abort command

The remaining time is calculated as:

**Remaining Time = Target Time − Elapsed Time**

When the selected duration expires, the control logic generates a timed-stop request integrated with the existing pump stop-command arrangement.

The timer is an optional operating facility and does not replace existing equipment protection or safety functions.

## Testing and Commissioning

The complete function was tested, including:

- Timer target entry and adjustment.
- Timer activation.
- Elapsed-time and remaining-time indication.
- Pump-running indication.
- Timer abort operation.
- Automatic pump stopping at timer completion.
- Integration with the existing operator graphic.

The function was successfully commissioned and is now actively used by operators.

## Data-Based Energy Saving Approach

Historical pump running data was collected before estimating the potential benefit.

The data was reviewed to understand:

- Pump running duration
- Frequency of use
- Typical applications
- Operational and non-operational running periods
- Potential avoidable running hours
- Potential energy savings

This is important because an energy-efficiency improvement should be based on actual operating data rather than an assumption that equipment is being left running unnecessarily.

The function provides an opportunity to reduce unnecessary operating hours. Actual savings depend on how frequently the timer is used and how much unnecessary running time it prevents.

## Energy Saving Estimate

If:

**Average pump load = P kW**

and

**Avoidable operating time = T hours/year**

then:

**Annual energy saving = P × T kWh/year**

If the applicable energy cost is **C BDT/kWh**:

**Annual cost saving = P × T × C BDT/year**

For a reliable assessment, actual electrical power measurements and operating-hour records should be used to compare performance before and after implementation.

## Important Control Considerations

A timed shutdown function should not simply be implemented as:

**Timer expired → Pump OFF**

The control philosophy must consider:

- Existing automatic-start requirements
- Actual pump-running feedback
- Operator activation and cancellation
- Existing stop-command arrangement
- Protective interlocks and electrical fault handling
- Abnormal operating conditions
- Other simultaneous water demands
- Clear operator indication

An additional operating function should improve convenience without bypassing existing equipment protection.

## Key Lessons

This project demonstrated that energy efficiency is not always an equipment problem.

Sometimes the equipment is operating correctly but is simply operating longer than necessary.

It also demonstrated that a relatively small DCS modification can address a recurring operational problem without changing the fundamental equipment arrangement.

A successful control improvement requires more than a timer algorithm. The operator command, control logic, equipment feedback and actual pump response must work together.

## Engineering Principle

Good instrumentation and control engineering is not limited to troubleshooting failed equipment.

It also includes identifying operational inefficiencies, developing suitable control improvements and verifying that those improvements work reliably in practice.