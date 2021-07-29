# Batch

Unless otherwise specified, we are
- using a batch size of 10, and
- each method is executed with 5 repetitions

## Synthetic Functions

### Canonical

![grid_paper_900x600](https://user-images.githubusercontent.com/1112238/127523309-d02510f6-bdde-45fe-9b75-696fd008a0bc.png)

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

Notes:
- We're using 0 as the global minimum for all datasets here. In reality, this is nonzero and different for each racetrack. 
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

# Sequential

## Effects of L2 regularization

Effects of L2 regularization coefficient on synthetic benchmarks. 

![grid_paper_900x600](https://user-images.githubusercontent.com/1112238/124861997-e8562880-dfb4-11eb-898f-48f13c40b9f7.png)