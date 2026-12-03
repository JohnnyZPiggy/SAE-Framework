# Kernel Research Note — <topic>

> English normative | [简体中文](../i18n/zh-CN/templates/KERNEL_RESEARCH_STUDY.md)

In the algorithm project, use `docs/research/<topic>-kernel.md` or extend the R1–R3 note. Keep relevant sections only.

**Issue:** #… · **Entry:** problem / technology · **Sources:** … · **Decision:** RESEARCH_READY / RESEARCH_BLOCKED / NOT_TENSORIZABLE

## Match and prior art
Important workload; original equations and bottleneck; candidate primitive/technology; strongest inspected baseline(s), version/date and gap. Mark unverified gaps.

## Reformulation
Original → candidate, shapes/domain, structural identity, matrix-free/IO/parallelism, equivalence or approximation obligations, stability and convergence if affected. Compare reuse, direct PyTorch and custom candidate where relevant. Theory is not measurement.

## Prototype and acceptance
Smallest falsifiable experiment; independent oracle, metric/tolerance, sizes, dtype/device, relevant edge regime; kernel layout/precision/support if needed; fair baselines; predeclared success criterion.

## Decision and handoff
Proved / hypothesized / unverified; link evidence and exact SHA; one next Issue or stop. Optional reusable knowledge link.
