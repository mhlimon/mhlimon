---
title: "Developing a Custom Control Function in Emerson Ovation DCS: Control Builder and Graphics Builder"
date: 2026-12-21
draft: false

categories:
  - Engineering

tags:
  - emerson-ovation
  - dcs
  - control-builder
  - graphics-builder
  - instrumentation
  - control-logic
  - power-plant
---

Emerson Ovation provides an engineering environment for developing control logic, configuring operator graphics and integrating new functions into an existing Distributed Control System (DCS).

For an I&C engineer, understanding these capabilities requires more than operating existing graphics or modifying display parameters. A deeper understanding develops through designing, implementing and commissioning a complete control function.

I recently completed a project involving the development of an operator-controlled timed shutdown function for utility water pumps.

The project provided practical experience in Ovation Control Builder and Graphics Builder, including algorithm configuration, point connections, macro investigation, graphic source editing, operator command configuration and functional commissioning.

This article documents the technical aspects and engineering lessons from that work.

## 1. Project Overview

The objective was to introduce an optional timer that would allow an operator to select a pump running duration and initiate automatic shutdown when the selected duration expired.

The main functional requirements were:

- Adjustable timer target from 1 to 120 minutes.
- Operator-controlled activation.
- Operator-controlled abort.
- Actual pump-running indication.
- Elapsed-time display.
- Remaining-time display.
- Automatic shutdown at timer completion.

Separate timer functions were developed for Pump-A and Pump-B.

I independently designed the control logic and implemented it in Ovation Control Builder. I also developed the corresponding operator interface using Graphics Builder.

## 2. Control Logic Development in Control Builder

The control logic was constructed using several Ovation algorithms.

### FLIPFLOP — Maintaining the Activation State

A momentary activation command needs to establish a maintained state for the timer operation.

A FLIPFLOP algorithm was used to maintain the activation state until a defined reset or cancellation condition occurred.

This provided the basic state-management element of the timer function.

### OR — Combining Stop Conditions

OR logic was used to combine relevant stop and reset conditions.

This allowed different conditions to contribute to the termination of the timer operation through a common logical path.

### AND — Evaluating Operating Conditions

AND logic was used to combine the required conditions for the timed-stop sequence.

The control logic considered the activation state and pump-running condition before proceeding with the timer operation.

### TDON — Time Delay

The TDON algorithm provided the time-delay function.

Its configuration and available parameters were investigated during development. Understanding the timer's time base and control pins was necessary to connect it correctly to the rest of the logic.

### SETPOINT — Operator Timer Target

The SETPOINT algorithm was used to support the operator-selected timer target.

The operator could select a duration within the configured 1–120-minute range.

### Remaining-Time Calculation

The timer provided elapsed-time information. However, the operator also needed a clear indication of the time remaining.

The calculation was:

**Remaining Time = Target Time − Elapsed Time**

This was implemented using a gain of -1 and a summation algorithm.

For example:

| Parameter | Value |
|---|---:|
| Target time | 5.0 min |
| Elapsed time | 0.2 min |
| Remaining time | 4.8 min |

The calculated value was connected to the graphic display.

### Timed-Stop Integration

When the selected duration expired, the logic generated a timed-stop request integrated with the existing pump stop-command arrangement.

The timer function was designed as an additional operating facility, retaining the existing pump protection and control philosophy.

## 3. Graphics Builder Development

After developing the control logic, I designed the operator interface in Emerson Ovation Graphics Builder.

The interface included:

- Timer target display and adjustment.
- Elapsed-time indication.
- Remaining-time indication.
- Pump-running status.
- Activate button.
- Abort button.

The timer popup was integrated into the existing Service Water Pump graphic.

This required connecting the graphic objects to the appropriate control points and configuring operator interactions.

![Ovation Control Builder logic diagram showing the pump timer control sequence](/static/images/Control-logic-swp.webp)

*Figure 1. Control logic developed for the pump timer function.*

![Ovation Graphics Builder timer popup showing target, elapsed time and remaining time](/static/images/Faceplate-swp.webp)

*Figure 2. Timer operator interface.*

## 4. Understanding Buttons and POKE Configuration

One important investigation involved understanding how existing graphic buttons were configured.

I examined button properties, POKE-related settings and the associated macro interactions.

The objective was to understand how a graphical button translates an operator action into a command or interaction with the control system.

During development, the Activate button initially did not operate as expected after downloading the configuration.

I investigated its configuration and the relationship between the operator command and the underlying logic. After correcting the issue, successful timer activation was demonstrated through the countdown.

This reinforced the importance of checking the entire command path rather than assuming that a visible button is correctly connected simply because it appears on the graphic.

## 5. Macro Structures and Graphic Components

I also investigated the macro structures used in existing Ovation graphics.

The areas explored included:

- Macro definitions and instances.
- Macro parameters.
- Pointers and references.
- Local variables.
- Nested macro structures.
- Positioning and scaling parameters.
- Reusable graphic components.

Understanding these structures helped me investigate how graphic objects are reused and how their behaviour and appearance are configured.

It also provided a better foundation for modifying existing graphics without unnecessarily rebuilding components.

## 6. Graphic Source Editing and Object Layering

During development, a background rectangle was covering another graphic object.

Changing the object's placement through the graphical editing interface did not resolve the problem as expected.

I investigated the underlying graphic source and found that the drawing-command sequence affected the visible object layering.

By examining and adjusting the source-command order, I resolved the issue.

This was a useful introduction to the importance of understanding the source behind the graphic rather than relying exclusively on the visual editing environment.

I also worked with the Integrated Source Editor, source-text editing, compilation and the generated graphic configuration.

## 7. Testing and Commissioning

The function was tested as a complete control sequence.

The following operations were verified:

| Test | Result |
|---|---|
| Timer target entry and adjustment | Successful |
| Timer activation | Successful |
| Elapsed-time indication | Verified |
| Remaining-time calculation | Verified |
| Pump-running indication | Verified |
| Timer abort | Successful |
| Automatic shutdown at timer completion | Successful |
| Integration with existing pump graphic | Verified |
| Overall commissioning | Completed |

The function was successfully commissioned and is actively used by operators.

This was an important distinction from a simple graphic modification or an experimental logic configuration: the complete function was tested against its intended operating behaviour.

## 8. Engineering Lessons

### Control Builder and Graphics Builder must work together

The control logic and operator interface are two parts of the same engineering function. Both must be correctly designed, configured and tested.

### Algorithm names are not enough

An engineer needs to understand the algorithm's parameters, inputs, outputs, control pins and actual behaviour before using it in a new application.

### Point connections require careful verification

A correct-looking graphic does not guarantee that its commands and indications are connected to the intended control points.

### Existing graphics are valuable learning resources

Investigating existing buttons, macros and graphic objects can reveal configuration practices that are difficult to understand from the operator display alone.

### Source inspection can solve difficult graphic problems

When graphical editing does not produce the expected result, examining the underlying source can reveal problems such as object layering and command order.

### Commissioning verifies the complete function

Successful compilation is only one stage of development. Operator commands, timer operation, cancellation and actual equipment response must all be verified.

## 9. Conclusion

Developing this timed shutdown function was an opportunity to apply Emerson Ovation engineering tools to a real operational requirement.

I independently designed and implemented the control logic in Control Builder, developed the operator interface in Graphics Builder, investigated configuration issues, tested the complete function and completed its commissioning.

The project strengthened my practical understanding of Ovation algorithms, macro structures, graphic configuration, operator interaction and source editing.

For an I&C engineer working with Emerson Ovation, the next step beyond routine maintenance and graphic modification is learning to develop complete control functions.

That requires understanding how control algorithms, point connections, operator commands and graphics work together—and verifying the result through actual commissioning.