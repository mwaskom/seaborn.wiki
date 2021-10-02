This is a collection of answers to questions that are commonly raised about `seaborn`. It may eventually be integrated into the docs. Suggested topics are very welcome!

## Why aren't my plots showing up?

You're calling seaborn functions — maybe in an IDE with an integrated IPython console — and they are printing statements like `<AxesSubplot:>` or `<seaborn.axisgrid.FacetGrid at 0x7fe0a963ec40>` but not showing any plots.

In matplotlib, there is a distinction between *defining* a figure and *showing* it, and in some cases it's necessary to explicitly call [`plt.show()`](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.show.html) at the point when you want to see the plot.

Most of the examples in the seaborn docs do not have this line because there are multiple ways to avoid needing it. In a Jupyter notebook with the "inline" (default), "notebook", or "widget" backends, `plt.show` is automatically called after executing a cell, so any figures that were created will appear in outputs. You can also activate a more interactive experience by executing `%matplotlib` in any Jupyter or IPython interface or by calling `plt.ion()` anywhere in Python. Both methods will configure matplotlib to show or update the figure after every plotting command.

## Why do I see something printed after every notebook cell?

You're using seaborn in a Jupyter notebook and every cell prints a statement like `<AxesSuplot:>` or `<seaborn.axisgrid.FacetGrid at 0x7f840e279c10>` before showing the plot.

Jupyter notebooks will print the result of the final statement in the cell as part of its outputs, and seaborn's plotting functions return references to matplotlib or seaborn objects that contain the plot they created. If this is bothersome, you can suppress this output in a few ways:

- Always assign the result of the final statement to a variable (e.g. `ax = sns.histplot(...)`)
- Add a semicolon to the end of the final statement (e.g. `sns.histplot(...);`)
- End every cell with a function that has no return value (e.g. `plt.show()`, which isn't needed but also causes no problems)
- Add [cell metadata tags](https://nbformat.readthedocs.io/en/latest/format_description.html#cell-metadata), if you're converting the notebook to a different representation

## I've installed seaborn, why can't I import it?

It looks like you successfully installed seaborn by doing `pip install seaborn`, but it cannot be imported: you get `ModuleNotFoundError: No module named 'seaborn'` when you try.

This is probably not a `seaborn` problem, *per se*. If you have multiple Python environments on your computer, it is possible that you did `pip install` in one environment and tried to import the library in another. On a unix system, you could check whether the terminal commands `which pip`, `which python`, and (if applicable) `which jupyter` point to the same `bin/` directory. If not, you'll need to sort out the definition of your `$PATH` variable.

Two alternate patterns for installing with `pip` may also be more robust to this problem:

- Invoke `pip` on the command line with `python -m pip install ...` rather than `pip install ...`
- Use `%pip install ...` in a Jupyter notebook to install a package in the same place as the kernel

## I can't import seaborn even though it's definitely installed

You've definitely [installed seaborn in the right place](#ive-installed-seaborn-why-cant-i-import-it), but importing it produces a long traceback and a confusing error message, perhaps something like `ImportError: DLL load failed: The specified module could not be found`.

Such errors usually indicate a problem with the way Python libraries are using compiled resources. Because seaborn is pure Python, it won't directly encounter these problems, but its dependencies (numpy, scipy, matplotlib and pandas) might. To fix the problem, you'll first need to read through the traceback and figure out which dependency was being imported at the time of the error. Then consult the installation documentation for the relevant package, which might have advice for getting an installation working on your specific system.

The most common culprit of these issues is scipy, which has many compiled dependencies. Starting in seaborn version 0.12, scipy will become an optional dependency, which should help to reduce the frequency of these issues.

## How do I use seaborn with matplotlib subplots?

TODO (use `ax=` for axes-level and `g.figure` for figure-level).

## Can I use seaborn in dark mode?

TODO (use `plt.style.use("dark_background")` after `sns.set_theme` and maybe before `sns.set_palette`)