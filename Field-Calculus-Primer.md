# Field Calculus Primer

Field calculus is a formal language for programming distributed systems as if they were a single machine. The key abstraction is the **computational field**: a function that maps every device in a network to a value at every point in time.

## Core Idea

```
phi : D x T -> V
```

A field `phi` assigns a value of type `V` to every device `d in D` at every time step `t in T`. A program defines how this field evolves.

## The Five Constructs

### 1. `rep(ctx, init, f)` — State Evolution

Maintains per-device state across rounds.

```python
count = rep(ctx, 0, lambda x: x + 1)  # increments each round
```

### 2. `nbr(ctx, value)` — Neighbour Observation

Exports a value and returns what neighbours exported at the same call path.

```python
nbr_values = nbr(ctx, my_value)  # dict: neighbour_id -> their value
```

### 3. `share(ctx, init, f)` — State + Communication

Combines `rep` and `nbr` into one construct. The body function receives the previous state and a dict of neighbour values.

```python
distance = share(ctx, float('inf'), lambda prev, nbrs:
    0.0 if is_source else min(d + ctx.nbr_range_to(n) for n, d in nbrs.items())
)
```

### 4. `branch(ctx, cond, then_fn, else_fn)` — Domain Restriction

Splits the network into two isolated communication domains.

```python
result = branch(ctx, is_leader,
    lambda: leader_program(ctx),
    lambda: follower_program(ctx)
)
```

Devices in different branches **cannot** see each other's exports.

### 5. `foldhood(ctx, init, acc, expr)` — Neighbourhood Fold

General aggregation over the neighbourhood.

```python
total = foldhood(ctx, 0, lambda a, b: a + b, my_value)
```

## Why These Five?

These five constructs are **computationally universal** for distributed systems: any self-stabilising distributed algorithm can be expressed as a composition of these primitives. This was formally proven in the field calculus literature (Viroli et al., 2019).

## Derived Operators

Several convenience functions are built on top:

| Operator | Definition |
|----------|------------|
| `mid(ctx)` | Current device ID |
| `sense(ctx, name)` | Read a sensor |
| `nbr_range(ctx)` | Distance to each neighbour |
| `min_hood(ctx, expr)` | Minimum across neighbourhood |
| `sum_hood(ctx, expr)` | Sum across neighbourhood |
