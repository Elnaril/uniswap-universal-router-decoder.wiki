# How to install the Python Uniswap Universal Router SDK ?

A good practice is to use [Python virtual environments](https://python.readthedocs.io/en/latest/library/venv.html), here is a [tutorial](https://www.freecodecamp.org/news/how-to-setup-virtual-environments-in-python/).

The library can be pip installed from pypi.org and your terminal as usual:

```bash
# update pip to latest version if needed
pip install -U pip

# install the decoder from pypi.org
pip install uniswap-universal-router-decoder
```

Make sure you have the latest [version](https://github.com/Elnaril/uniswap-universal-router-decoder/releases):
```bash
pip freeze | grep universal
```

To update it:
```bash
pip install -U uniswap-universal-router-decoder
```
