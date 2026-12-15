# Domain 11 — Runtime and Operations

**Canonical identifier:** `v6.00.0.r.o`  
**Version:** 6.00.0  
**Status:** Proposed canonical baseline

## 1. Purpose

Defines local execution resources, process isolation, scheduling, operational observability, and graceful degradation.

## 2. Resource model

The runtime discovers and budgets CPU, GPU, NPU, RAM, storage, battery, thermal headroom, and operating-system constraints. A capability declares its minimum and preferred resource profile. Routing selects only implementations that fit current device constraints and policy.

## 3. Execution isolation

Untrusted or high-risk components execute within an appropriate sandbox with restricted filesystem, network, process, and device access. Privileged operations require explicit, narrowly scoped interfaces. Model loading and inference must respect the user's Generative setting and capability permissions.

## 4. Scheduling and lifecycle

Work is scheduled according to priority, user interaction, resource availability, battery state, thermal limits, and platform background-execution rules. “Always available” Presence means an enduring logical service and resumable state, not a promise of uninterrupted CPU execution or bypassing OS lifecycle controls.

## 5. Telemetry

Operational measurements such as time to first token (TTFT), latency, resource consumption, failures, and queue time should be measured locally. Diagnostic collection must minimize content, avoid secrets, and require explicit export authorization. No cloud telemetry is required for core operation.

## 6. Graceful degradation

When resources or components are unavailable, the runtime should reduce quality, defer non-urgent work, use an approved non-generative alternative, or return a clear unavailable state. It must not silently invoke a cloud service or a disabled generative model.

## 7. Validation

Test thermal pressure, memory pressure, low storage, battery constraints, background suspension, process crashes, cancellation, sandbox escape resistance, and recovery.
