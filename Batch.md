These are the initial set of results from the first prototype implementation of QS-BORE. No attempt has been made yet to explore the effects of its hyperparameters, which are fixed as follows:

```yaml
activation: elu
batch_size: 10
batch_size_training: 64
gamma: 0.25
lambd: null
length_scale: null
num_epochs: null
num_layers: 2
num_random_init: 10
num_steps_per_iter: 100
num_units: 32
optimizer: adam
step_size: 0.001
tau: 1.0
```

To make this more concise and informative, note the setting of `tau=1` and `lambd=None` recovers the basic SVGD algorithm, for which we are using an (AdaDelta) step size of `1e-3` and where the kernel bandwidth is unspecified and thus set according to the well-known median rule-of-thumb. 

The other settings mostly pertain to BORE itself, and the neural network classifier employed therein. In particular, `gamma=0.25` and we're using
- 3 hidden layers, each with
- 32 hidden units, and 
- `elu` activations.

In each iteration, the classifier is trained for 100 gradient steps using the Adam optimizer with a batch size of 64. 

Furthermore, we consider two variants: either applying SVGD to the classifier directly or in "logit-space". More specifically, if the classifier is defined by `G(x) = \sigmoid(g(x))`, the variants consist of applying SVGD to either `G(x)` or to `g(x)`.

Unless otherwise specified, we are
- using a batch size of 10, and
- each method is executed with 5 repetitions (ideally, we pump this number up to a minimum of 20)

## Synthetic Functions

### Basic

![grid_paper_900x600](https://user-images.githubusercontent.com/1112238/127523309-d02510f6-bdde-45fe-9b75-696fd008a0bc.png)

Findings:
1. The performance of QS-BORE is particularly compelling on the Goldstein-Price and Six-hump camel problems (what is special about these problems other than being multi-modal?)
2. Applying SVGD in logit-space consistently works better.

Notes:
- BO-GP LP-EI on the Branin and Six-hump Camel benchmarks ran for 60 iterations but with only 3 repetitions. On all other benchmarks, it ran for 40 iterations with 5 repetitions.
- BO-GP q-KG ran for 50 iterations with 3 repetitions.

Code:
```python
g = sns.relplot(x="batch", y="regret",
                col="benchmark", col_wrap=3,
                hue="method",
                ci=get_ci(ci), err_style="band",
                facet_kws=dict(sharey=False),
                height=height, aspect=aspect, kind="line",
                alpha=0.6, legend=legend, data=data)
g = g.set(yscale="log")
g = g.set_axis_labels("batch", "regret")
g = g.set_titles(r"{col_name}")
```

### High-dimensional

![grid_paper_900x600](https://user-images.githubusercontent.com/1112238/127542781-5c22dad2-3242-4526-b8f9-4f0275bc5a52.png)

Findings:
1. BO-GP LP-EI performs spectacularly in the higher-dimensional instances of Michalewicz. It's hard to imagine beating it with just hyperparameter tuning on QS-BORE.
2. On the other hand, QS-BORE performs quite spectacularly in the higher-dimensional instances of Rosenbrock.

Notes:
- BO-GP LP-EI ran for 50 iterations.
- BO-GP q-KG ran for 45 iterations.

Code:
```python
g = sns.relplot(x="batch", y="regret",
                row="benchmark", col="dimensions",
                hue="method", 
                ci=get_ci(ci), err_style="band",
                facet_kws=dict(sharey=False),
                height=height, aspect=aspect, kind="line",
                alpha=0.6, legend=legend, data=data)
g = g.set(yscale="log")
g = g.set_axis_labels("batch", "regret") 

g = g.set_titles(r"{row_name} ($D={col_name}$)")
```

## AutoML

### BOHB Surrogates

![grid_paper_900x600](https://user-images.githubusercontent.com/1112238/127516345-c8986d0c-dc0d-4249-bd66-72226c8e063d.png)

Findings:
1. QS-BORE consistently does relatively poorly on all of these problems. Need to do some introspection to see if anything funny might be going on here.

Notes:
- We're using 0 as the global minimum for all datasets here. In reality, this is nonzero and different for each dataset. 
- BO-GP LP-EI ran for 40 iterations with 3 repetitions.
- BO-GP q-KG is missing entirely.

Code:
```python
g = sns.relplot(x="batch", y="regret",
                col="dataset name", col_wrap=3,
                hue="method",
                ci=get_ci(ci), err_style="band",
                facet_kws=dict(sharey=False),
                height=height, aspect=aspect, kind="line",
                alpha=0.6, legend=legend, data=data)
g = g.set(yscale="log")
g = g.set_axis_labels("batch", "regret")
g = g.set_titles(r"dataset -- {col_name}")
```

## Miscellaneous

### Racing Line Optimization

![grid_paper_900x600](https://user-images.githubusercontent.com/1112238/127543999-8f0219e2-2050-4bc6-a3c2-4c98d5247444.png)

Findings:
1. BO-GP LP-EI performs quite well on these problems, but it's conceivable that QS-BORE could surpass it with a bit of hyperparameter tuning.

Notes:
- We're using 0 as the global minimum for all racetracks here. In reality, this is nonzero and different for each racetrack. 
- BO-GP LP-EI ran for 20 iterations.
- BO-GP q-KG is missing entirely.

Code:
```python
g = sns.relplot(x="batch", y="regret",
                col="benchmark", col_wrap=3,
                hue="method",
                ci=get_ci(ci), err_style="band", 
                facet_kws=dict(sharey=False),
                height=height, aspect=aspect, kind="line",
                alpha=0.6, legend=legend, data=data)
g = g.set(yscale="log")
g = g.set_axis_labels("batch", "best lap time [s]")
g = g.set_titles(r"{col_name}")
```