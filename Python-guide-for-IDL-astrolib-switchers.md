Currently hosted on [AstroBetter](http://www.astrobetter.com/wiki/tiki-index.php?page=Python+Switchers+Guide)

Example entry here:

### ASCII/IO

* ``READCOL``:

There are several ways to read in ASCII data in Python. For very simple tables, you can use Numpy's ``loadtxt``:

```python
import numpy as np
wav, flux = np.loadtxt('spectrum.txt', unpack=True)
```

For standard ASCII table formats (CSV, CDS tables, DAOPhot tables, IPAC tables, etc.) you can make use of Astropy's ``astropy.io.ascii`` module:

```python
from astropy.io.ascii import read
tab = read('spectrum.csv')
```