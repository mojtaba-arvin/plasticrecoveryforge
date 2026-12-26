# Capability Scope and Boundaries

This document separates the public concept from implementation claims and unresolved decisions.

## Established concept

| Dimension | Evidence-backed scope |
|---|---|
| Domain | Plastic-recycling operations. |
| Product direction | Process optimization. |
| Outcome areas | Waste sorting, material quality, recovery yield, throughput, resource efficiency. |

## Not established

- Specific plastic types, grades, contamination classes, or material-stream taxonomy.
- Facility types, process stages, equipment, sorting methods, or operating conditions.
- Target user roles, customer segments, or decision authority.
- Measurement systems, data sources, baselines, or KPI definitions.
- Optimization algorithms, simulation methods, AI models, or decision-support methods.
- Sensor, PLC, SCADA, MES, ERP, historian, or other plant integrations.
- Equipment control, automated parameter changes, or production-line actuation.
- Quantified performance improvements, cost savings, environmental benefits, or emissions impact.

## Evidence and performance boundary

A future claim of improvement must identify the material stream, facility/process context, baseline, measurement method, uncertainty, time period, and relevant operating conditions. Do not attribute a measured change to the product without a defensible evaluation design.

## Operational authority boundary

This repository does not modify recycling equipment, process parameters, sorting controls, or production procedures. Any future operational change remains subject to site procedures and authorized personnel.

## Evidence language

Use **planned** for proposed requirements, **implemented** only when repository code and tests demonstrate behavior, and **verified** only when defined acceptance evidence has passed. Passing software tests does not establish a process-performance improvement.
