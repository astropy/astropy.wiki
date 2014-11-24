Overall goals of the paper, in no specific order:

- Discuss implementation details, tests with other implementations, show robustness, referring to externals tests such as comparison of PINT (which relies on `Time`) with standard pulsar timing package tempo2
- Give update of new capabalities (enhancements of Quantity, modelling, Tables with time and coordinate columns, etc.) [MHvK: seems slightly premature]
- Show how astropy fits in a larger ecosystem (VO work, fits files, ...) [???]

Ideas, in no specific order:

- Modeling
- SAMP
- Cone search
- Upgrades to units/quantity (including using Numpy arrays)
- Table grouping
- New coordinate framework
- Convolution
- Coordinate benchmarks
- Brief discussion of the ambiguities of Galactic coordinates. (As part of a push to standardize?)
- statistics
- Analytic functions
- The astropy-helpers framework for affiliated packages
- Organizational challenges and how we surmounted them (or didn't...)
- Would it be worth referring to any specific research that has used Astropy in a particularly interesting way?