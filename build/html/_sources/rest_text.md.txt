
# Restructured Text

[Cheat sheet](https://thomas-cokelaer.info/tutorials/sphinx/rest_syntax.html#internal-and-external-links)

## Internal Links

1. To create a link within a document
    ```text
    .. _rst_tutorial:
    ```
1. To access the link:
    * to show the link as text (i.e. *rst_tutorial*)
    ```text
    rst_tutorial_
    ```
    * to show the link as the next heading after the link:
    ```text
    :ref:`rst_tutorial`
    ```

## External Links

To link to a document
```bash
:doc:`registration`
```

To link to a label in another rst file
1. Create the label
    ```bash
    _the_frame:

    Chapter 1 -  The Frame
    ======================
    ```
1. Create the link to the label
    ```bash
    Next ... :ref:`the_frame`
    ```


## To use figure numbers
(Set up numfig in conf.py.)

1. A figure element should look like:

    ```text
    .. figure:: /images/simple_modern_acol.png
       :scale: 30
       :alt: Convention Card
       :figclass: align-center
       :name: simple_modern_acol

       Convention Card
    ```
1. Any reference to the figure should take the form:

    ```text
    (See :numref:`simple_modern_acol` A sample convention card)
    ```

## Display imported code 
```bash

```
