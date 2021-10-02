This is a collection of answers to questions that are commonly raised about `seaborn`. It may eventually be integrated into the docs. Suggested topics are very welcome!

## Why aren't my plots showing up?

TODO (`plt.show` or equivalent).

## I've installed seaborn — why can't I import it?

Some users encounter an issue where seaborn appears to successfully install, but it cannot be imported: `ModuleNotFoundError: No module named 'seaborn'`.

This is probably not a `seaborn` problem, *per se*. If you have multiple Python environments on your computer, it is possible that you did `pip install` in one environment and tried to import the library in another. On a unix system, you could check whether the terminal commands `which pip`, `which python`, and (if applicable) `which jupyter` point to the same `bin/` directory. If not, you'll need to sort out the definition of your `$PATH` variable.

Two alternate patterns for installing with `pip` may also be more robust to this problem:

- Invoke `pip` on the command line with `python -m pip install ...` rather than `pip install ...`
- Use `%pip install ...` in a Jupyter notebook to install a package in the same place as the kernel

## How do I use seaborn with matplotlib subplots?

TODO (use `ax=` for axes-level and `g.figure` for figure-level).