This is a to-do list that got passed around in various release issues in the issue tracker but which diverged from the actual aim for the releases, so just keeping it here in case it's useful some day:

**Integration of units:**

* [ ] Implement masked quantities (#1852) - @adrn @mhvk 

**Coordinates, Time, and Observatories:**

* [ ] automate `IERS` updates (#1697) and other data with expiration dates. @mhvk @taldcroft @eteq
* [ ] barycentric coordinates and velocities, ideally at VLBI precision (if things go quickly enough)

**Stabilize modeling API:**

* [ ] implement support for Quantities(#1464, see #3852 for proposed implementation) @nden @embray @wkerzendorf
* [ ] add 'default_fitter', 'last_fitter' and 'fit' method to models (#1330, #979) @nden @embray @wkerzendorf
* [ ] add support for getting uncertainties on parameters (#1827)

**Miscellaneous:**

* [ ] Implement any backward-incompatible API changes needed for the future generalized WCS (even if the full thing isn't implemented) - @nden @perrygreenfield @jehturner
* [ ] Remove things scheduled for removal, in config, units and utils.  (#3500).
* [ ] :warning: We need to update the contributor list! :warning: 

In addition, the following documentation/help-related issues should be addressed:

* [ ] Implement a help system tied to exceptions/warnings - @demetri

Lower priority issues

* [ ] Better integration of FITS tables and VO tables with the Table class - @mdboom @taldcroft @embray