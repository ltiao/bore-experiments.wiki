# Batch

## Synthetic Functions

### Canonical

### High-dimensional

![grid_paper_900x600](https://user-images.githubusercontent.com/1112238/124985451-b5567800-e03a-11eb-8325-9684786e76d3.png)

Notes:
- Batch size is 10.

## AutoML

### BOHB Surrogates

![grid_paper_900x600](https://user-images.githubusercontent.com/1112238/127516345-c8986d0c-dc0d-4249-bd66-72226c8e063d.png)

Notes:
- Batch size is 10.
- We're using 0 as the global minimum for all datasets here. In reality, this is nonzero and different for each dataset. 
- BO-GP LP-EI ran for 40 iterations across 3 repetitions.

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
g = g.set_axis_labels("batch", "regret")  # "best lap time [s]")
g = g.set_titles(r"dataset -- {col_name}")
```

## Miscellaneous

### Racing Line Optimization

# Sequential

## Effects of L2 regularization

Effects of L2 regularization coefficient on synthetic benchmarks. 

![grid_paper_900x600](https://user-images.githubusercontent.com/1112238/124861997-e8562880-dfb4-11eb-898f-48f13c40b9f7.png)