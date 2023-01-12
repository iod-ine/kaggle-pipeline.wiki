Welcome to the kaggle-pipeline wiki!

## Using the Pipenv environment as a Jupyter kernel

```shell
pipenv run ipython kernel install --user \
    --name "project-name" --display-name "Project Name" \
    --env PYTHONPATH $(pwd)
```

Setting the `PYTHONPATH` environment variable to the project root in the kernel definition makes the `src` module importable by Jupyter from the notebooks directory.