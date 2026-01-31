# Architecture Overview

The project follows a layered architecture, from low-level field calculus primitives up to high-level interactive visualisation.

## Layer Diagram

```
+-----------------------------------------------------------+
|                  Interactive Simulator                      |
|              (Dash UI with Plotly charts)                   |
+-----------------------------------------------------------+
|                  Simulation Engine                          |
|          (synchronous round execution, history)            |
+-----------------------------------------------------------+
|               Self-Stabilising Blocks                      |
|      G (gradient)   C (collect)   S (sparse)   T (time)   |
+-----------------------------------------------------------+
|                 Composite Patterns                          |
|       channel    partition    distributed_average           |
+-----------------------------------------------------------+
|                  Field Calculus Core                        |
|       rep   nbr   share   branch   foldhood                |
+-----------------------------------------------------------+
|                    Network Layer                            |
|        Device   Context   Network   Sensors                |
+-----------------------------------------------------------+
```

## Data Flow

1. **Network** holds devices with positions, sensors, and neighbour lists
2. **SimulationEngine** orchestrates synchronous rounds
3. Each round, every device executes the **aggregate program** with a fresh `Context`
4. The program calls **primitives** (`rep`, `nbr`, `share`, `branch`) which read/write device state and exports
5. **Building blocks** (G, C, S, T) are library functions built on top of primitives
6. **Composite patterns** (channel, partition) compose blocks
7. The **Dash UI** renders results as interactive Plotly charts

## Key Design Decisions

### Call-Path Alignment

Every call to `rep`, `nbr`, or `share` is identified by its position in the call stack (the "call path"). This ensures that when a device reads a neighbour's exported value, it reads the value produced by the **same** primitive invocation — even if the program calls the same function multiple times.

### Synchronous Execution

All devices execute in lockstep. Each round:

1. All devices compute their new state simultaneously
2. All exports are collected atomically
3. Neighbour lists are updated

This simplifies reasoning about convergence and correctness.

### Self-Stabilisation

All building blocks are designed to converge to the correct output from any initial state within a bounded number of rounds. This property composes: if A and B are self-stabilising, then `f(A, B)` is also self-stabilising (under mild conditions on `f`).
