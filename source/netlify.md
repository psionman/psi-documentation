# Netlify

## Create documentation

Create a folder for the site

In the folder:

```bash
pyenv activate docs
```

```bash
sphinx-quickstart
```

### conf.py

Overwrite *conf.py*

```python
from recommonmark.parser import CommonMarkParser
import sphinx_bootstrap_theme
import os, re
import clipboard
from datetime import datetime
# -- Project information -----------------------------------------------------

project = '<project name>'
copyright = f'{datetime.now().strftime("%Y")}, Jeff Watkins'
author = 'Jeff Watkins'
html_favicon = 'favicon.ico'


# -- General configuration ---------------------------------------------------

html_path = os.sep.join(['build', 'html', 'index.html'])
local_index_page = os.getcwd().replace('source', html_path)
print('-'*len(local_index_page))
print(local_index_page)
clipboard.copy(local_index_page)
print('-'*len(local_index_page))
html_favicon = 'favicon.ico'

extensions = [
    'recommonmark',
    'sphinx_markdown_tables',
    'sphinx_copybutton',
]

source_parsers = {'.md': 'recommonmark.parser.CommonMarkParser',}
source_suffix = {
    '.rst': 'restructuredtext',
    '.txt': 'markdown',
    '.md': 'markdown',
}

numfig = True
exclude_patterns = []

# -- Options for HTML output -------------------------------------------------

html_theme = 'bootstrap'
html_theme_path = sphinx_bootstrap_theme.get_html_theme_path()

html_static_path = ['_static']

html_css_files = [
    'css/custom.css',
]
```

### index.rst

Overwrite *index.rst"

```bash
<Title>
=======

.. toctree::
   :maxdepth: 1
   :caption: Contents:

   introduction
```

### css

Create *<project>/build/html/_static/css/custom.css*

```bash
h1 {
    font-size: 28px;
    color: green;
}

h2 {
    font-size: 22px;
    color: green;
}

h3 {
    font-size: 18px;
    color: green;
}

a {
    color: darkgreen;
}
```

### Favicon

Create *favicon.ico* in *source*

### Git

Add *.gitignore*

```bash
# sphinx build folder
_build

# Compiled source #
###################
*.com
*.class
*.dll
*.exe
*.o
*.so

# Packages #
############
# it's better to unpack these files and commit the raw source
# git has its own built in compression methods
*.7z
*.dmg
*.gz
*.iso
*.jar
*.rar
*.tar
*.zip

# Logs and databases #
######################
*.log
*.sql
*.sqlite

# OS generated files #
######################
.DS_Store?
ehthumbs.db
Icon?
Thumbs.db

# Editor backup files #
#######################
*~
```

Create Bitbucket project

```bash
gitinit
```

### On Netlify

Click on *Add new site* > *Import existing project* > *Bitbucket*

Select repository

Select name

Base directory: /
Publich directory: /build/html
