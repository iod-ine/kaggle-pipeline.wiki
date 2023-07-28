Welcome to the kaggle-pipeline wiki!

## Using the Poetry environment as a Jupyter kernel

```shell
poetry run ipython kernel install --user \
    --name "project-name" --display-name "Project Name" \
    --env PYTHONPATH $(pwd)
```

Setting the `PYTHONPATH` environment variable to the project root in the kernel definition makes the `src` module importable by Jupyter from the notebooks directory.

## Pointing `pyright` to the Poetry environment

Set the `venvPath` and `venv` parameters in [`pyrightconfig.json`](https://microsoft.github.io/pyright/#/configuration):

```json
{
  "venvPath": "/Users/greg/Library/Caches/pypoetry/virtualenvs",
  "venv": "evironment-name"
}
```

To generate it automatically:

```bash
echo '{"venvPath": "'$(dirname $(poetry env info --path))'", "venv": "'$(basename $(poetry env info --path))'"}' > pyrightconfig.json
```