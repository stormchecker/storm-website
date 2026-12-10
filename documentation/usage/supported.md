---
title: Supported functionality
layout: default
documentation: true
category_weight: 2
categories: [Use Storm]
---

<h1>Supported functionality</h1>

{% include includes/toc.html %}

This overview details the support for model checking the various [model types]({{ '/documentation/background/models.html' | relative_url }}) and [properties]({{ '/documentation/background/properties.html' | relative_url }}) in Storm.
We distinguish between three main groups of value types to represent the probabilities/rates in Storm:

1. Typically, numbers are represented by **floating points**, or **exact** (rational) numbers.
2. **Parametric** models represent values as rational functions (see [parametric models]({{ '/documentation/usage/running-storm-on-parametric-models.html' | relative_url }})).
3. Interval models represent values as **intervals** with floating point bounds or **exact intervals** with rational number bounds.

For each of the three main groups we provide the support for the four main model types:

- [discrete-time Markov chains (DTMC)]({{ '/documentation/background/models.html#discrete-time-markov-chains-dtmcs' | relative_url }})
- [Markov decision processes (MDP)]({{ '/documentation/background/models.html#discrete-time-markov-decision-processes-mdps' | relative_url }})
- [continuous-time Markov chains (CTMC)]({{ '/documentation/background/models.html#continuous-time-markov-chains-ctmcs' | relative_url }})
- [Markov automata (MA)]({{ '/documentation/background/models.html#markov-automata-mas' | relative_url }})

For each model type we provide a table listing the support.
The rows represent the different types of [properties]({{ '/documentation/background/properties.html' | relative_url }}), the columns correspond to the different [engines]({{ '/documentation/background/engines.html' | relative_url }}) in Storm: [sparse]({{ '/documentation/background/engines.html#sparse' | relative_url }}), [hybrid]({{ '/documentation/background/engines.html#hybrid' | relative_url }}), [dd]({{ '/documentation/background/engines.html#dd' | relative_url }}) and [dd-to-sparse]({{ '/documentation/background/engines.html#dd-to-sparse' | relative_url }}).

Each cell shows for which value types the property is supported:

- `✓` all value types of the table support it
- `–` not supported by any value type
- Otherwise, we explicitly list the supported ones:
  - `F` float,
  - `E` exact (rational numbers),
  - `P` parametric (rational functions),
  - `I` interval and
  - `EI` exact interval (intervals with rational bounds).

Engines without support for any property are omitted from a table and listed below it.
Model types without support for any engine are listed without a table.

Functionality not covered by these tables, such as additional engines, model types and domain-specific inputs, is described at the [end of this page](#further-functionality).


## Floating point and exact

### DTMC {#float-dtmc}

Considered value types: float (`F`), exact (`E`).

| Property | Example | sparse | hybrid | dd | dd-to-sparse |
|---|---|:-:|:-:|:-:|:-:|
| Reachability probability | <code>P=? &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Probability threshold | <code>P&gt;=1/2 &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Until | <code>P=? &#91;!&quot;bad&quot; U &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Next | <code>P=? &#91;X &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Globally | <code>P=? &#91;G !&quot;bad&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Step-/time-bounded reachability | <code>P=? &#91;F&lt;=5 &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Interval-bounded reachability | <code>P=? &#91;F&#91;1,5&#93; &quot;goal&quot;&#93;</code> | ✓ | – | – | ✓ |
| Reward-bounded reachability | <code>P=? &#91;F{&quot;r&quot;}&lt;=5 &quot;goal&quot;&#93;</code> | ✓ | – | – | ✓ |
| Conditional probability | <code>P=? &#91;F &quot;goal&quot; &#124;&#124; F s=1&#93;</code> | ✓ | – | – | ✓ |
| LTL | <code>P=? &#91;G F &quot;goal&quot;&#93;</code> | ✓ | – | – | ✓ |
| Reachability reward | <code>R{&quot;r&quot;}=? &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Cumulative reward | <code>R{&quot;r&quot;}=? &#91;C&lt;=5&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Total reward | <code>R{&quot;r&quot;}=? &#91;C&#93;</code> | ✓ | – | – | ✓ |
| Instantaneous reward | <code>R{&quot;r&quot;}=? &#91;I=5&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Discounted total reward | <code>R{&quot;r&quot;}=? &#91;Cdiscount=9/10&#93;</code> | `F` | – | – | `F` |
| Long-run average reward | <code>R{&quot;r&quot;}=? &#91;LRA&#93;</code> | ✓ | ✓ | – | ✓ |
| Long-run average probability | <code>LRA=? &#91;&quot;goal&quot;&#93;</code> | ✓ | ✓ | – | ✓ |
| Expected time | <code>T=? &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Multi-objective | <code>multi(P=? &#91;F &quot;goal&quot;&#93;, P&gt;=1/10 &#91;F &quot;bad&quot;&#93;)</code> | – | – | – | – |
| Lexicographic multi-objective | <code>multilex(P=? &#91;F &quot;goal&quot;&#93;, P=? &#91;F &quot;bad&quot;&#93;)</code> | – | – | – | – |
| Quantile | <code>quantile(min k, P&gt;=1/2 &#91;F{&quot;r&quot;}&lt;=k &quot;goal&quot;&#93;)</code> | ✓ | – | – | ✓ |

### MDP {#float-mdp}

Considered value types: float (`F`), exact (`E`).

| Property | Example | sparse | hybrid | dd | dd-to-sparse |
|---|---|:-:|:-:|:-:|:-:|
| Reachability probability | <code>Pmax=? &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Probability threshold | <code>Pmax&gt;=1/2 &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Until | <code>Pmax=? &#91;!&quot;bad&quot; U &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Next | <code>Pmax=? &#91;X &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Globally | <code>Pmax=? &#91;G !&quot;bad&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Step-/time-bounded reachability | <code>Pmax=? &#91;F&lt;=5 &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Interval-bounded reachability | <code>Pmax=? &#91;F&#91;1,5&#93; &quot;goal&quot;&#93;</code> | ✓ | – | – | ✓ |
| Reward-bounded reachability | <code>Pmax=? &#91;F{&quot;r&quot;}&lt;=5 &quot;goal&quot;&#93;</code> | ✓ | – | – | ✓ |
| Conditional probability | <code>Pmax=? &#91;F &quot;goal&quot; &#124;&#124; F s=1&#93;</code> | ✓ | – | – | ✓ |
| LTL | <code>Pmax=? &#91;G F &quot;goal&quot;&#93;</code> | ✓ | – | – | ✓ |
| Reachability reward | <code>R{&quot;r&quot;}max=? &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Cumulative reward | <code>R{&quot;r&quot;}max=? &#91;C&lt;=5&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Total reward | <code>R{&quot;r&quot;}max=? &#91;C&#93;</code> | ✓ | – | – | ✓ |
| Instantaneous reward | <code>R{&quot;r&quot;}max=? &#91;I=5&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Discounted total reward | <code>R{&quot;r&quot;}max=? &#91;Cdiscount=9/10&#93;</code> | `F` | – | – | `F` |
| Long-run average reward | <code>R{&quot;r&quot;}max=? &#91;LRA&#93;</code> | ✓ | – | – | ✓ |
| Long-run average probability | <code>LRAmax=? &#91;&quot;goal&quot;&#93;</code> | ✓ | – | – | ✓ |
| Expected time | <code>Tmax=? &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Multi-objective | <code>multi(Pmax=? &#91;F &quot;goal&quot;&#93;, P&gt;=1/10 &#91;F &quot;bad&quot;&#93;)</code> | ✓ | ✓ | – | ✓ |
| Lexicographic multi-objective | <code>multilex(Pmax=? &#91;F &quot;goal&quot;&#93;, Pmax=? &#91;F &quot;bad&quot;&#93;)</code> | ✓ | – | – | ✓ |
| Quantile | <code>quantile(min k, Pmax&gt;=1/2 &#91;F{&quot;r&quot;}&lt;=k &quot;goal&quot;&#93;)</code> | ✓ | – | – | ✓ |

### CTMC {#float-ctmc}

Considered value types: float (`F`), exact (`E`).

| Property | Example | sparse | hybrid | dd-to-sparse |
|---|---|:-:|:-:|:-:|
| Reachability probability | <code>P=? &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ |
| Probability threshold | <code>P&gt;=1/2 &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ |
| Until | <code>P=? &#91;!&quot;bad&quot; U &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ |
| Next | <code>P=? &#91;X &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ |
| Globally | <code>P=? &#91;G !&quot;bad&quot;&#93;</code> | ✓ | – | ✓ |
| Step-/time-bounded reachability | <code>P=? &#91;F&lt;=5 &quot;goal&quot;&#93;</code> | `F` | `F` | `F` |
| Interval-bounded reachability | <code>P=? &#91;F&#91;1,5&#93; &quot;goal&quot;&#93;</code> | `F` | `F` | `F` |
| Reward-bounded reachability | <code>P=? &#91;F{&quot;r&quot;}&lt;=5 &quot;goal&quot;&#93;</code> | – | – | – |
| Conditional probability | <code>P=? &#91;F &quot;goal&quot; &#124;&#124; F s=1&#93;</code> | – | – | – |
| LTL | <code>P=? &#91;G F &quot;goal&quot;&#93;</code> | ✓ | – | ✓ |
| Reachability reward | <code>R{&quot;r&quot;}=? &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ |
| Cumulative reward | <code>R{&quot;r&quot;}=? &#91;C&lt;=5&#93;</code> | `F` | `F` | `F` |
| Total reward | <code>R{&quot;r&quot;}=? &#91;C&#93;</code> | ✓ | – | ✓ |
| Instantaneous reward | <code>R{&quot;r&quot;}=? &#91;I=5&#93;</code> | `F` | `F` | `F` |
| Discounted total reward | <code>R{&quot;r&quot;}=? &#91;Cdiscount=9/10&#93;</code> | – | – | – |
| Long-run average reward | <code>R{&quot;r&quot;}=? &#91;LRA&#93;</code> | ✓ | ✓ | ✓ |
| Long-run average probability | <code>LRA=? &#91;&quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ |
| Expected time | <code>T=? &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ |
| Multi-objective | <code>multi(P=? &#91;F &quot;goal&quot;&#93;, P&gt;=1/10 &#91;F &quot;bad&quot;&#93;)</code> | – | – | – |
| Lexicographic multi-objective | <code>multilex(P=? &#91;F &quot;goal&quot;&#93;, P=? &#91;F &quot;bad&quot;&#93;)</code> | – | – | – |
| Quantile | <code>quantile(min k, P&gt;=1/2 &#91;F{&quot;r&quot;}&lt;=k &quot;goal&quot;&#93;)</code> | – | – | – |

Engines without support for any property: dd.

### MA {#float-ma}

Considered value types: float (`F`), exact (`E`).

| Property | Example | sparse | hybrid | dd-to-sparse |
|---|---|:-:|:-:|:-:|
| Reachability probability | <code>Pmax=? &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ |
| Probability threshold | <code>Pmax&gt;=1/2 &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ |
| Until | <code>Pmax=? &#91;!&quot;bad&quot; U &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ |
| Next | <code>Pmax=? &#91;X &quot;goal&quot;&#93;</code> | ✓ | – | ✓ |
| Globally | <code>Pmax=? &#91;G !&quot;bad&quot;&#93;</code> | ✓ | – | ✓ |
| Step-/time-bounded reachability | <code>Pmax=? &#91;F&lt;=5 &quot;goal&quot;&#93;</code> | `F` | `F` | `F` |
| Interval-bounded reachability | <code>Pmax=? &#91;F&#91;1,5&#93; &quot;goal&quot;&#93;</code> | `F` | `F` | `F` |
| Reward-bounded reachability | <code>Pmax=? &#91;F{&quot;r&quot;}&lt;=5 &quot;goal&quot;&#93;</code> | – | – | – |
| Conditional probability | <code>Pmax=? &#91;F &quot;goal&quot; &#124;&#124; F s=1&#93;</code> | – | – | – |
| LTL | <code>Pmax=? &#91;G F &quot;goal&quot;&#93;</code> | ✓ | – | ✓ |
| Reachability reward | <code>R{&quot;r&quot;}max=? &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ |
| Cumulative reward | <code>R{&quot;r&quot;}max=? &#91;C&lt;=5&#93;</code> | – | – | – |
| Total reward | <code>R{&quot;r&quot;}max=? &#91;C&#93;</code> | ✓ | – | ✓ |
| Instantaneous reward | <code>R{&quot;r&quot;}max=? &#91;I=5&#93;</code> | – | – | – |
| Discounted total reward | <code>R{&quot;r&quot;}max=? &#91;Cdiscount=9/10&#93;</code> | – | – | – |
| Long-run average reward | <code>R{&quot;r&quot;}max=? &#91;LRA&#93;</code> | ✓ | ✓ | ✓ |
| Long-run average probability | <code>LRAmax=? &#91;&quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ |
| Expected time | <code>Tmax=? &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ |
| Multi-objective | <code>multi(Pmax=? &#91;F &quot;goal&quot;&#93;, P&gt;=1/10 &#91;F &quot;bad&quot;&#93;)</code> | ✓ | – | ✓ |
| Lexicographic multi-objective | <code>multilex(Pmax=? &#91;F &quot;goal&quot;&#93;, Pmax=? &#91;F &quot;bad&quot;&#93;)</code> | – | – | – |
| Quantile | <code>quantile(min k, Pmax&gt;=1/2 &#91;F{&quot;r&quot;}&lt;=k &quot;goal&quot;&#93;)</code> | – | – | – |

Engines without support for any property: dd.

## Parametric

The tables below cover standard model checking, which computes the solution function for parametric models.
Further analyses of parametric models, such as feasibility checking, parameter space partitioning and monotonicity analysis, are provided by the dedicated `storm-pars` library, see [running Storm on parametric models]({{ '/documentation/usage/running-storm-on-parametric-models.html' | relative_url }}).

### DTMC {#parametric-dtmc}

Considered value types: parametric (`P`).

| Property | Example | sparse | hybrid | dd | dd-to-sparse |
|---|---|:-:|:-:|:-:|:-:|
| Reachability probability | <code>P=? &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Probability threshold | <code>P&gt;=1/2 &#91;F &quot;goal&quot;&#93;</code> | – | – | – | – |
| Until | <code>P=? &#91;!&quot;bad&quot; U &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Next | <code>P=? &#91;X &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Globally | <code>P=? &#91;G !&quot;bad&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Step-/time-bounded reachability | <code>P=? &#91;F&lt;=5 &quot;goal&quot;&#93;</code> | – | ✓ | ✓ | – |
| Interval-bounded reachability | <code>P=? &#91;F&#91;1,5&#93; &quot;goal&quot;&#93;</code> | – | – | – | – |
| Reward-bounded reachability | <code>P=? &#91;F{&quot;r&quot;}&lt;=5 &quot;goal&quot;&#93;</code> | – | – | – | – |
| Conditional probability | <code>P=? &#91;F &quot;goal&quot; &#124;&#124; F s=1&#93;</code> | ✓ | – | – | ✓ |
| LTL | <code>P=? &#91;G F &quot;goal&quot;&#93;</code> | ✓ | – | – | ✓ |
| Reachability reward | <code>R{&quot;r&quot;}=? &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Cumulative reward | <code>R{&quot;r&quot;}=? &#91;C&lt;=5&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Total reward | <code>R{&quot;r&quot;}=? &#91;C&#93;</code> | ✓ | – | – | ✓ |
| Instantaneous reward | <code>R{&quot;r&quot;}=? &#91;I=5&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Discounted total reward | <code>R{&quot;r&quot;}=? &#91;Cdiscount=9/10&#93;</code> | – | – | – | – |
| Long-run average reward | <code>R{&quot;r&quot;}=? &#91;LRA&#93;</code> | ✓ | ✓ | – | ✓ |
| Long-run average probability | <code>LRA=? &#91;&quot;goal&quot;&#93;</code> | ✓ | ✓ | – | ✓ |
| Expected time | <code>T=? &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ | ✓ |
| Multi-objective | <code>multi(P=? &#91;F &quot;goal&quot;&#93;, P&gt;=1/10 &#91;F &quot;bad&quot;&#93;)</code> | – | – | – | – |
| Lexicographic multi-objective | <code>multilex(P=? &#91;F &quot;goal&quot;&#93;, P=? &#91;F &quot;bad&quot;&#93;)</code> | – | – | – | – |
| Quantile | <code>quantile(min k, P&gt;=1/2 &#91;F{&quot;r&quot;}&lt;=k &quot;goal&quot;&#93;)</code> | – | – | – | – |

### MDP {#parametric-mdp}

Considered value types: parametric (`P`).

Not supported by any engine.

### CTMC {#parametric-ctmc}

Considered value types: parametric (`P`).

| Property | Example | sparse | hybrid | dd-to-sparse |
|---|---|:-:|:-:|:-:|
| Reachability probability | <code>P=? &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ |
| Probability threshold | <code>P&gt;=1/2 &#91;F &quot;goal&quot;&#93;</code> | – | – | – |
| Until | <code>P=? &#91;!&quot;bad&quot; U &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ |
| Next | <code>P=? &#91;X &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ |
| Globally | <code>P=? &#91;G !&quot;bad&quot;&#93;</code> | ✓ | – | ✓ |
| Step-/time-bounded reachability | <code>P=? &#91;F&lt;=5 &quot;goal&quot;&#93;</code> | – | – | – |
| Interval-bounded reachability | <code>P=? &#91;F&#91;1,5&#93; &quot;goal&quot;&#93;</code> | – | – | – |
| Reward-bounded reachability | <code>P=? &#91;F{&quot;r&quot;}&lt;=5 &quot;goal&quot;&#93;</code> | – | – | – |
| Conditional probability | <code>P=? &#91;F &quot;goal&quot; &#124;&#124; F s=1&#93;</code> | – | – | – |
| LTL | <code>P=? &#91;G F &quot;goal&quot;&#93;</code> | ✓ | – | ✓ |
| Reachability reward | <code>R{&quot;r&quot;}=? &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ |
| Cumulative reward | <code>R{&quot;r&quot;}=? &#91;C&lt;=5&#93;</code> | – | – | – |
| Total reward | <code>R{&quot;r&quot;}=? &#91;C&#93;</code> | ✓ | – | ✓ |
| Instantaneous reward | <code>R{&quot;r&quot;}=? &#91;I=5&#93;</code> | – | – | – |
| Discounted total reward | <code>R{&quot;r&quot;}=? &#91;Cdiscount=9/10&#93;</code> | – | – | – |
| Long-run average reward | <code>R{&quot;r&quot;}=? &#91;LRA&#93;</code> | ✓ | ✓ | ✓ |
| Long-run average probability | <code>LRA=? &#91;&quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ |
| Expected time | <code>T=? &#91;F &quot;goal&quot;&#93;</code> | ✓ | ✓ | ✓ |
| Multi-objective | <code>multi(P=? &#91;F &quot;goal&quot;&#93;, P&gt;=1/10 &#91;F &quot;bad&quot;&#93;)</code> | – | – | – |
| Lexicographic multi-objective | <code>multilex(P=? &#91;F &quot;goal&quot;&#93;, P=? &#91;F &quot;bad&quot;&#93;)</code> | – | – | – |
| Quantile | <code>quantile(min k, P&gt;=1/2 &#91;F{&quot;r&quot;}&lt;=k &quot;goal&quot;&#93;)</code> | – | – | – |

Engines without support for any property: dd.

### MA {#parametric-ma}

Considered value types: parametric (`P`).

Not supported by any engine.

## Interval and exact interval

### DTMC {#interval-dtmc}

Considered value types: interval (`I`), exact interval (`EI`).

| Property | Example | sparse |
|---|---|:-:|
| Reachability probability | <code>P=? &#91;F &quot;goal&quot;&#93;</code> | ✓ |
| Probability threshold | <code>P&gt;=1/2 &#91;F &quot;goal&quot;&#93;</code> | ✓ |
| Until | <code>P=? &#91;!&quot;bad&quot; U &quot;goal&quot;&#93;</code> | ✓ |
| Next | <code>P=? &#91;X &quot;goal&quot;&#93;</code> | – |
| Globally | <code>P=? &#91;G !&quot;bad&quot;&#93;</code> | – |
| Step-/time-bounded reachability | <code>P=? &#91;F&lt;=5 &quot;goal&quot;&#93;</code> | ✓ |
| Interval-bounded reachability | <code>P=? &#91;F&#91;1,5&#93; &quot;goal&quot;&#93;</code> | ✓ |
| Reward-bounded reachability | <code>P=? &#91;F{&quot;r&quot;}&lt;=5 &quot;goal&quot;&#93;</code> | – |
| Conditional probability | <code>P=? &#91;F &quot;goal&quot; &#124;&#124; F s=1&#93;</code> | – |
| LTL | <code>P=? &#91;G F &quot;goal&quot;&#93;</code> | – |
| Reachability reward | <code>R{&quot;r&quot;}=? &#91;F &quot;goal&quot;&#93;</code> | ✓ |
| Cumulative reward | <code>R{&quot;r&quot;}=? &#91;C&lt;=5&#93;</code> | ✓ |
| Total reward | <code>R{&quot;r&quot;}=? &#91;C&#93;</code> | – |
| Instantaneous reward | <code>R{&quot;r&quot;}=? &#91;I=5&#93;</code> | – |
| Discounted total reward | <code>R{&quot;r&quot;}=? &#91;Cdiscount=9/10&#93;</code> | – |
| Long-run average reward | <code>R{&quot;r&quot;}=? &#91;LRA&#93;</code> | – |
| Long-run average probability | <code>LRA=? &#91;&quot;goal&quot;&#93;</code> | – |
| Expected time | <code>T=? &#91;F &quot;goal&quot;&#93;</code> | ✓ |
| Multi-objective | <code>multi(P=? &#91;F &quot;goal&quot;&#93;, P&gt;=1/10 &#91;F &quot;bad&quot;&#93;)</code> | – |
| Lexicographic multi-objective | <code>multilex(P=? &#91;F &quot;goal&quot;&#93;, P=? &#91;F &quot;bad&quot;&#93;)</code> | – |
| Quantile | <code>quantile(min k, P&gt;=1/2 &#91;F{&quot;r&quot;}&lt;=k &quot;goal&quot;&#93;)</code> | – |

Engines without support for any property: hybrid, dd, dd-to-sparse.

### MDP {#interval-mdp}

Considered value types: interval (`I`), exact interval (`EI`).

| Property | Example | sparse |
|---|---|:-:|
| Reachability probability | <code>Pmax=? &#91;F &quot;goal&quot;&#93;</code> | ✓ |
| Probability threshold | <code>Pmax&gt;=1/2 &#91;F &quot;goal&quot;&#93;</code> | ✓ |
| Until | <code>Pmax=? &#91;!&quot;bad&quot; U &quot;goal&quot;&#93;</code> | ✓ |
| Next | <code>Pmax=? &#91;X &quot;goal&quot;&#93;</code> | ✓ |
| Globally | <code>Pmax=? &#91;G !&quot;bad&quot;&#93;</code> | ✓ |
| Step-/time-bounded reachability | <code>Pmax=? &#91;F&lt;=5 &quot;goal&quot;&#93;</code> | ✓ |
| Interval-bounded reachability | <code>Pmax=? &#91;F&#91;1,5&#93; &quot;goal&quot;&#93;</code> | ✓ |
| Reward-bounded reachability | <code>Pmax=? &#91;F{&quot;r&quot;}&lt;=5 &quot;goal&quot;&#93;</code> | – |
| Conditional probability | <code>Pmax=? &#91;F &quot;goal&quot; &#124;&#124; F s=1&#93;</code> | – |
| LTL | <code>Pmax=? &#91;G F &quot;goal&quot;&#93;</code> | – |
| Reachability reward | <code>R{&quot;r&quot;}max=? &#91;F &quot;goal&quot;&#93;</code> | ✓ |
| Cumulative reward | <code>R{&quot;r&quot;}max=? &#91;C&lt;=5&#93;</code> | ✓ |
| Total reward | <code>R{&quot;r&quot;}max=? &#91;C&#93;</code> | ✓ |
| Instantaneous reward | <code>R{&quot;r&quot;}max=? &#91;I=5&#93;</code> | – |
| Discounted total reward | <code>R{&quot;r&quot;}max=? &#91;Cdiscount=9/10&#93;</code> | – |
| Long-run average reward | <code>R{&quot;r&quot;}max=? &#91;LRA&#93;</code> | – |
| Long-run average probability | <code>LRAmax=? &#91;&quot;goal&quot;&#93;</code> | – |
| Expected time | <code>Tmax=? &#91;F &quot;goal&quot;&#93;</code> | ✓ |
| Multi-objective | <code>multi(Pmax=? &#91;F &quot;goal&quot;&#93;, P&gt;=1/10 &#91;F &quot;bad&quot;&#93;)</code> | – |
| Lexicographic multi-objective | <code>multilex(Pmax=? &#91;F &quot;goal&quot;&#93;, Pmax=? &#91;F &quot;bad&quot;&#93;)</code> | – |
| Quantile | <code>quantile(min k, Pmax&gt;=1/2 &#91;F{&quot;r&quot;}&lt;=k &quot;goal&quot;&#93;)</code> | – |

Engines without support for any property: hybrid, dd, dd-to-sparse.

### CTMC {#interval-ctmc}

Considered value types: interval (`I`), exact interval (`EI`).

Not supported by any engine.

### MA {#interval-ma}

Considered value types: interval (`I`), exact interval (`EI`).

Not supported by any engine.

## Further functionality

The tables above only cover the main model types and the engines which build the complete model.
Storm offers further functionality which is not part of this overview:

- **Further engines** such as the [exploration engine]({{ '/documentation/background/engines.html#exploration' | relative_url }}) and the [abstraction-refinement engine]({{ '/documentation/background/engines.html#abstraction-refinement' | relative_url }}) do not build the complete model beforehand. Both engines only support discrete-time models and reachability properties.
- **Parametric models** are analyzed with the dedicated binary `storm-pars`. Besides computing solution functions as listed in the tables above, it provides further analyses such as feasibility, verification, region partitioning and monotonicity analysis, see [running Storm on parametric models]({{ '/documentation/usage/running-storm-on-parametric-models.html' | relative_url }}).
- **Partially observable MDPs (POMDPs)** are analyzed with the dedicated binary `storm-pomdp`.
- **Dynamic fault trees (DFTs)** are analyzed with the dedicated binary `storm-dft`, see [running Storm on DFTs]({{ '/documentation/usage/running-storm-on-dfts.html' | relative_url }}).
- **Generalized stochastic Petri nets (GSPNs)** are analyzed with the dedicated binary `storm-gspn`, see [running Storm on GSPNs]({{ '/documentation/usage/running-storm.html#running-storm-on-gspns' | relative_url }}).
