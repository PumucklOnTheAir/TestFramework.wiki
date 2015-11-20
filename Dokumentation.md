
In Python fangen _Kommentare_ mit # an.

` #some comment about the code`

Module, Klassen und Functionen werden mit _docstring_ dokumentiert.
Nach [PEP8](https://www.python.org/dev/peps/pep-0008/#comments) gilt
> Write docstrings for all public modules, functions, classes, and methods. Docstrings are not necessary for non-public methods, but you should have a comment that describes what the method does. This comment should appear after the def line.

Mit docstring wird folgend dokumentiert:

> """Return a foobang
>
>Optional plotz says to frobnicate the bizbaz first.
>"""

Wobei bei Mehrzeiligen Kommentare das _"""_ in die nächste Zeile kommt. Das docstring kommt direkt nach der definition einer Klasse etc.



In [PEP257](https://www.python.org/dev/peps/pep-0257/) steht desweiteren noch

> All modules should normally have docstrings, and all functions and classes exported by a module should also have docstrings. Public methods (including the \__init\__ constructor) should also have docstrings. A package may be documented in the module docstring of the \__init\__.py file in the package directory.

Allgemeine Quelle: http://docs.python-guide.org/en/latest/writing/documentation/