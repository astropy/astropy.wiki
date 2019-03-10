# Table performance

This is a home for thoughts and results on table performance.  It is intended
to capture ideas quickly without being polished.  Eventually some of these
will turn into code and/or performance tips.

## Meta impacts performance and there is (was) too much deepcopying

This is addressed to some extent in [#8404](https://github.com/astropy/astropy/pull/8404)

## Info

More than half the time required to slice a table is spent in `DataInfo` just getting / setting attributes.  It is being fancy about managing attributes (e.g. allowing for attributes to live on parent, checking for allowed attributes), but this is all time consuming.

**Astropy 3.1**
```
>>> tb = t['b']
>>> timeit tb.info.name
4.16 µs ± 119 ns per loop (mean ± std. dev. of 7 runs, 100000 loops each)

>>> timeit tb.name
155 ns ± 2.14 ns per loop (mean ± std. dev. of 7 runs, 10000000 loops each)
```

## Table slice

Astropy Table uses the strategy of slicing each column individually and making a new table.
This makes table slicing time scale with the number of columns.
```
>>> t = simple_table(cols=2)
>>> %timeit t[1:2]
1.59 ms ± 48.6 µs per loop (mean ± std. dev. of 7 runs, 1000 loops each)

>>> t = simple_table(cols=2)
>>> %timeit t[1:2]
156 µs ± 2.2 µs per loop (mean ± std. dev. of 7 runs, 10000 loops each)
```

The time to slice a pandas DataFrame is roughly independent of the number of columns, about 80-90 usec.  They are presumably using some sort of stride / slice object which references the original DataFrame.

Using direct column attribute access instead of `info` makes a huge difference:
```
--- a/astropy/table/table.py
+++ b/astropy/table/table.py
@@ -794,18 +794,26 @@ class Table:
         if self.meta:
             table.meta = self.meta.copy()  # Shallow copy for slice
         table.primary_key = self.primary_key
-        cols = self.columns.values()
 
         newcols = []
-        for col in cols:
-            col.info._copy_indices = self._copy_indices
+        for col in self.columns.values():
+            # col.info._copy_indices = self._copy_indices
             newcol = col[slice_]
-            if col.info.indices:
+            if False and col.info.indices:
                 newcol = col.info.slice_indices(newcol, slice_, len(col))
             newcols.append(newcol)
-            col.info._copy_indices = True
+            # col.info._copy_indices = True
+
+        columns = table.TableColumns((name, newcol) for name, newcol
+                                     in zip(self.columns, newcols))
+
+        for col in newcols:
+            col.parent_table = table
+            if table.masked and not hasattr(col, 'mask'):
+                col.mask = FalseArray(col.shape)
+
+        table.columns = columns
 
-        self._make_table_from_cols(table, newcols)
         return table
```


## Column slice

`__array_finalize__` and `_copy_attrs` are the losers here.

**Astropy 3.1**
```
>>> %timeit t['b'][1:2]
26.1 µs ± 401 ns per loop (mean ± std. dev. of 7 runs, 10000 loops each)

# Viewing as ndarray speeds it up alot.  No meta
>>> %timeit t['b'].data[1:2]
1.48 µs ± 8.8 ns per loop (mean ± std. dev. of 7 runs, 1000000 loops each)
```

Though pandas column slice is also slow (compared to numpy), about the 90 usec (similar to time for slicing a 25-column DataFrame).