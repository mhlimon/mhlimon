---
title: "Investigating Motor Overload Trips in Parallel Gas Compressor Systems"
date: 2026-04-28
draft: false
categories:
  - Field Notes
tags:
  - Motor Overload
  - Gas Compressor
  - Thermal Protection
  - Parallel Compressors
  - DCS Trends
  - Root Cause Analysis
description: "A structured approach to investigating motor overload trips on gas compressors that supply fuel gas to a gas turbine. Distinguishes protection operation from root cause and emphasises historical trends, parallel comparison and thermal history."
summary: "An overload relay trip confirms that thermal protection criteria were met; it does not identify whether the cause was electrical, mechanical or process-related. Systematic investigation combines first-out records, DCS trends, parallel compressor comparison and thermal history."
---

A motor overload trip in a gas compressor system can have consequences beyond the individual compressor. In installations where multiple compressors supply fuel gas to a gas turbine, the loss of one compressor may affect fuel gas pressure and ultimately lead to turbine load reduction or shutdown.

Effective troubleshooting requires more than identifying the protective relay that operated. Engineers must determine why the motor experienced excessive thermal loading.

## 1. Distinguishing Protection Operation from Root Cause

A thermal overload relay protects an electric motor against excessive thermal stress.

When the relay operates, it confirms that its protection criteria have been met. However, it does not independently identify whether the original problem was electrical, mechanical or process-related.

Possible causes include:

- Increased compressor loading  
- Abnormal operating conditions  
- Mechanical friction or deterioration  
- Electrical supply imbalance  
- Motor winding or connection problems  
- Incorrect protection settings  

## 2. Importance of Historical Trend Analysis

DCS historical trends are valuable for identifying the sequence of events leading to a trip.

Important parameters include:

- Motor current  
- Motor voltage  
- Compressor inlet and discharge pressure  
- Gas temperature  
- Compressor flow  
- IGV position  
- Recycle valve position  
- Equipment vibration  
- Gas turbine load  

The objective is to identify which parameter changed first and how other parameters responded.

## 3. Comparative Analysis of Parallel Compressors

When two compressors operate in parallel, comparison can reveal abnormal operating differences.

If one compressor consistently draws higher current than another, engineers should investigate differences in:

- Compressor loading  
- Gas flow and density  
- Pressure ratio  
- Control valve response  
- Motor efficiency  
- Mechanical condition  
- Electrical supply  

Similar pressure readings and valve positions do not necessarily indicate identical compressor loading. Actual performance data and OEM compressor curves are needed.

## 4. Understanding Thermal Overload Protection

Thermal overload protection may operate based on a thermal model that accounts for current and accumulated heating.

Consequently, the current at the exact trip instant may not fully explain why the protection operated.

The investigation should include:

- Motor rated current  
- Relay current settings  
- Trip class  
- Thermal capacity history  
- Three-phase current records  
- Protection event records  

## 5. Separating Communication Problems from Equipment Faults

A communication failure can cause missing or frozen DCS indications without affecting the physical operation of the equipment.

Engineers should distinguish between:

- Actual equipment shutdown  
- Loss of measurement  
- Loss of communication  
- Protection relay operation  

Local relay event records, process parameters and independent measurements help establish what actually happened.

## 6. Recommended Troubleshooting Approach

A systematic investigation should follow this sequence:

1. Establish the chronological event sequence.  
2. Identify the first-out protection event.  
3. Validate the motor current measurement.  
4. Examine electrical supply conditions.  
5. Review overload protection settings and thermal history.  
6. Compare parallel compressor performance.  
7. Investigate mechanical and process conditions.  
8. Review control system response.  
9. Verify restoration under approved operating conditions.  

## Practical Checklist

After an overload trip on a gas-compressor motor:

- [ ] Capture first-out / event records from the protection relay  
- [ ] Review DCS trends for current, voltage, pressures, flow, IGV/recycle position and turbine load  
- [ ] Identify the first parameter that changed and the sequence that followed  
- [ ] Compare the tripped compressor with its parallel unit(s)  
- [ ] Check three-phase currents and supply balance  
- [ ] Review thermal capacity / trip class history, not only instantaneous current  
- [ ] Confirm whether any indications were frozen due to communication loss  
- [ ] Correlate process and mechanical conditions with the electrical loading  

## Conclusion

An overload relay trip should be treated as the starting point of an investigation, not automatically as its conclusion.

Combining protection relay records, electrical measurements, process trends and comparative compressor analysis provides a more reliable basis for identifying the actual root cause.

The most valuable troubleshooting question is not simply why the relay tripped, but why the equipment reached the condition that caused the relay to operate.