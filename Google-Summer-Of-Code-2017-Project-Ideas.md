# Project ideas

Welcome to the project ideas page for the Astropy project!  This page is a repository to collect ideas related to be both the [core Astropy package](http://astropy.readthedocs.io/en/stable/index.html) along with [affiliated packages](http://www.astropy.org/affiliated/).

Astropy will be participating in the Google Summer of Code 2017 under the [OpenAstronomy organization](http://openastronomy.org).  Strong project ideas and good mentor support are needed to make a strong org application to GSoC for OpenAstronomy.

In order to enter an idea please follow the template example idea below and append to the bottom of the document.

## TEMPLATE example for ideas - copy and replace with your idea

### Implement Distribution Support for Quantity

*Package:* Astropy core (or package name)

*Suggested Mentor(s):* [Erik Tollerud](http://github.com/eteq)

*Difficulty:* Beginner to Intermediate

*Astronomy knowledge needed:* none, but statistics knowledge/background useful

*Programming skills:* Python

#### Description

The [Quantity](http://docs.astropy.org/en/stable/units/index.html) class is
powerful but doesn’t have particularly useful support for uncertainties on
quantities or other statistical approaches to thinking about numbers. A very
straightforward way to make progress on this would be to create a subclass of
Quantity called “Distribution” (or similar) that represents a probability
density function of a quantity as Monte-Carlo-sampled arrays. This project would
involve implementing this subclass, propagating operations while combining
distributions, as well as tools for extracting useful information from such
distributions. If there is time, this could also involve expanding this system
to support common analytically-representable distributions such as Gaussian and
Poisson distributions.


## Ideas list

