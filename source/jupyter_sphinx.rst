Jupyter-Sphinx
==============

See `this document <https://jupyter-sphinx.readthedocs.io/en/latest/#:~:text=Jupyter-sphinx%20is%20a%20Sphinx%20extension%20that%20executes%20embedded,execution%20with%20minimal%20effort.%20Get%20jupyter-sphinx%20from%20pip%3A>`_

Installation
------------

1. Install ::

    pip install jupyter-sphinx


2. In *conf.py* ::

    extensions.append("jupyter_sphinx")

Basic Usage
-----------

A simple example::

    .. jupyter-execute::

        name = 'world'
        print('hello ' + name + '!')


will produce

.. jupyter-execute::

    name = 'world'
    print('hello ' + name + '!')

