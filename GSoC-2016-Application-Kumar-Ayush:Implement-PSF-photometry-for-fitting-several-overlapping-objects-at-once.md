#### Organization/Sub Organization
OpenAstronomy/AstroPy

#### Personal Information

**Name**: Kumar Ayush<br />
**Email**: cheekujodhpur@gmail.com<br />
**Telephone**: +91 946 88 54691<br />
**Time zone**: GMT +5:30<br />
**Github username**: cheekujodhpur<br />
**Homepage**: http://cheekujodhpur.github.io<br />
**Blog**: http://cheekujodhpur.github.io/gsoc <br />

#### Bio
**About Me:** A 19 yo who loves doing Physics and writing code. I play the Violin in my free time. I also love road trips. I am a Convener for the Web n Coding Club in my institute.<br />
**Astronomy Experience:** I have represented India twice at International Astronomy Olympiads and can brag silver medals. Last year, I contributed to selecting and mentoring the Indian team to the Olympiad which won 3 golds and the Best Team Award. 
<br />Apart from this, I would like you to take a look at my Astronomy [Projects](http://cheekujodhpur.github.io/projects). One of them involved writing a neural network for calculating photometric redshifts and the most recent one made me well acquainted with photutils where I had to study variable star populations and microlensing events in globular clusters. The relevant code for this is documented in the appendix of our report [here](http://cheekujodhpur.github.io/media/nius-2015.pdf).
<br />I also gave a talk on CCD Photometry this semester catering to the Astronomy Club in my institute.<br />
**Coding Experience:** I started my Open Source experience at Google Code-In with Sugar Labs. I participated twice and completed only a handful of tasks as I always used to have other commitments in December. But this tiny experience taught me all about IRC, Github, PRs, CI. I also solved a beginner bug for Mozilla. My serious coding contributions are towards the astronomy codes mentioned in the previous section and writing a [software system](https://github.com/cheekujodhpur/ipho2015) for International Physics Olympiad held in India last year. I encourage you to check my [Github](http://github.com/cheekujodhpur) profile also linked above. 

#### University Information

**University**: Indian Institute of Technology, Bombay<br />
**Major**: Engineering Physics<br />
**Current Year and Expected Graduation date**: Sophomore, graduating in 2018<br />
**Degree**: B. Tech

#### Project Proposal

**Title**: [AstroPy] Implement PSF photometry for fitting several overlapping objects at once<br />
**Abstract**: There are several ways to do photometry and the package currently implements aperture photometry (just add up all the flux in an image in some some area) and single source point-spread-function (PSF) fitting (fit a function such as a Gaussian to the image). In many situations, sources may overlap in the image, e.g. when observing a dense star cluster, so that we need to fit many functions at once. However, the simple brute-force approach “just fit a model with hundreds of parameters” if there are hundreds of stars usually fails.

The popular standard DAOPHOT splits the sources into subgroups to reduce the number of parameters. In this project, I try to implement this algorithm at least and a proposed modification based on Barnes-Hut tree [<a href="#ref2">2</a>] and then look at how other more modern astronomy codes tackle this problem. Speed critical parts would be jitted or coded in Cython. I plan to do elaborate testing at every stage to compare performance both in terms of quality of fits and speed.

I want to be less ambitious and first perfect a system which works at par with an established code before looking at modern alternatives.

**Technical Details**: <br />
Here are the technical details referenced in my timeline and proposal. <br />
<ul>
    <li>DAOPHOT GROUP: This is the DAOPHOT algorithm that I keep mentioning through the loop [<a href="#ref2">2</a>]. The task of fitting N stars involves O(N<sup>3</sup>) computations which can be reduced to O(N<sup>3</sup>/v<sup>2</sup>) computations if divided into v subgroups. This division can be done based on a parameter where stars that fall closer than this are part of the same group.</li>
    <li>The exact method of grouping the stars can be relevant to the optimization you obtain in terms of quality of the fit. In addition to the naive single paramter based approach, I am thinking of using a Barnes-Hut tree [<a href="#ref3">3</a>] to form and store these groups.</li>
    <li>The above grouping can lead me towards a modification in DAOPHOT GROUP. We can fit for fewer parameters for all groups on a higher level and then fit for more parameters on a lower level only if the residuals exceed a pre-defined error limit. For example, in a field of 400 stars, we can fit for 300 stars ignoring the 100 stars which are close to some of the other 300 and if the residuals between PSF and aperture magnitude vary by more than a parameter for a subgroup of say 25 stars, we fit again withing this subgroup. This is partially inspired from Adaptive Quadrature. [<a href="#ref4">4</a>]</li>
</ul>

**Timeline**: <br />
<table>
  <tr>
    <th>Period</th>
    <th>Task</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>April 25-<br />April 29</td>
    <td><i>End of semester Examinations</i></td>
    <td>I will have my end semester examinations till April 30. I should spend this time studying for them, but I would want to get familiar with the people who have worked on photutils during my leisure time this week.</td>
  </tr>
  <tr>
    <td>May 2-<br />May 6</td>
    <td>Measuring the mountain</td>
    <td><a target="_blank" href="http://arxiv.org/abs/1212.0564">arXiv:1212.0564</a> provides a performance comparison for source extraction between DAOPHOT/ALLSTAR and SExtractor. Their emphasis is on the reliability of detection and quality of results in terms of magnitudes and centroids. <br />They use artifical image simulations from Stuff and SkyMaker which allow us to know exactly the percentage and the type of input sources and their photometric properties. I will test the performance of photutils and IRAF DAOPHOT/ALLSTAR in crowded stellar fields based on photometric depth, residuals between PSF and input magnitudes and several other paramters as described in the reference. [<a href="#ref1">1</a>]
<br /> You would notice and point out that I am already placing an emphasis on DAOPHOT. Being a part of IRAF, DAOPHOT stands to be the standard among professional astronomers as of now. Before we step into checking what else is available, I believe it is a safer bet to try imitating DAOPHOT's results</td>
  </tr>
  <tr>
    <td>May 9-<br />May 13</td>
    <td>The Secret Ingredient</td>
    <td>My test results from previous week should describe the problems with photutils naive fitting approach better. I am guessing there are issues with quality of the fits rather than this being a computational cost problem alone. <br />This week, I will try to implement the naive DAOPHOT GROUP algorithm this week. Most importantly, I will write the pseudo code for my modified approach to GROUP as mentioned.</td>
  </tr>
  <tr>
    <td>May 16-<br />May 20</td>
    <td>Sharpening the Sword</td>
    <td>Before I go ahead to implement the said pseudo-code, I would want to take a quick look into literature and learn more about the alternative approaches. I have used photutils for aperture photometry but am not very familiar with PSF photometry aspects. This is also the time I get familiar with the code in detail, deepen my community bonding and gather opinion about my implementation ideas.</td>
  </tr>
  <tr>
    <td>May 23-<br />May 27</td>
    <td>Strike #1</td>
    <td>Implement the modified DAOPHOT algorithm for fitting multiple sources in Python</td>
  </tr>
  <tr>
    <td>May 30-June 3</td>
    <td>Strike #1 contd.</td>
    <td>With the critical assumption that I am able to make the algorithm work in the previous week, I think it will take me this full week to integrate it with the astropy and photutils data types and framework, while furnishing the code to work with different parameters or options and documentation.</td>
  </tr>
  <tr>
    <td>June 6-June 10</td>
    <td>Testing the prototype</td>
    <td>I will run performance tests whose nature I have already mentioned in the second week, to compare how my code works against the DAOPHOT standard. In the ideal scenario, there should be a difference in speed but the quality of fitting ought to be identical or better. If we're deviating from the ideal scenario, I will have to find the cause and fix it. In either case, I will also identify the speed critical parts of the code.</td>
  </tr>
  <tr>
    <td>June 13-June 17</td>
    <td>Strike #2</td>
    <td>Write speed critical parts in Cython. If I am able to get that working within a week, I am enthusiastic about trying out jit for the speed critical parts or a wrapper on FORTRAN code. This is partly for learning and fun.</td>
  </tr>
  <tr>
    <td>June 20-<br />June 25</td>
    <td>Midterm Evaluation</td>
    <td>One day can be devoted to midterm evaluations. I should have a demo for the photutils implementation of the DAOPHOT algorithm for fitting overlapped sources. I will write preliminary documentation for that too.</td>
  </tr>
  <tr>
    <td>June 27-<br />July 1</td>
    <td>Strike #2 contd./Buffer</td>
    <td>I will complete the cythonization as mentioned. And I am keeping this week as buffer if there are unprecedented delays in my timeline above.</td>
  </tr>
  <tr>
    <td>July 4-<br />July 8</td>
    <td>Strike #3</td>
    <td>Write methods and/or object classes for the complete loop of processing overlapped sources:detecting, fitting, subtracting; detecting again to find sources which we missed in the previous run because of neighboring brighter sources, fitting, subtracting;repeat. If I have the code for fitting multiple sources ready, writing and perfecting this loop should be finished withing this week.</td>
  </tr>
  <tr>
    <td>July 11-<br />July 15</td>
    <td>Strike #3-contd./Buffer</td>
    <td>I have a system that works. I can now document and test it against IRAF DAOPHOT. Second buffer this week if something is off schedule.</td>
  </tr>
  <tr>
    <td>July 18-<br />July 22</td>
    <td>What's new in town?</td>
    <td>There are several other packages for PSF fitting such as T-PHOT and PYGFIT. Modern literature holds claims into advanced machine learning and statistical methods such as Artifical Neural Networks and <a target="_blank" href="https://en.wikipedia.org/wiki/Reversible-jump_Markov_chain_Monte_Carlo">RJMCMC</a>. I can compare performances of these packages versus my code for a variety of odd situations such as asymmetric fitting and noisy background.</td>
  </tr>
  <tr>
    <td>July 25-<br />July 29</td>
    <td>Doing something about it</td>
    <td>Write object classes and skeletal structures which can incorporate some of these new ideas easily into our current framework. I can then open feature request issues. I do not plan to get even close to completing. integrating these fancier methods into photutils but I believe opening up a path and taking a step is important</td>
  </tr>
  <tr>
    <td>August 1-<br />August 5</td>
    <td>Roughed Up Strikes/Buffer</td>
    <td>I have no major task for the previous two weeks, so I can buffer this week to fix issues if they arise form the community within that time. I will write as much code as possible for newer methods from literature as mentioned above if the community deems them useful. Again, the aim is to jot down a skeleton which can be filled later.</td>
  </tr>
  <tr>
    <td>August 8-<br />August 12</td>
    <td>Documentation, tests and CI</td>
    <td>I will write documentation about my code, write the tests I've been using into standard photutils tests and pay greater attention to CI warnings if any. The current tests look fairly simple but as perfect as they have to be, I believe much thought goes into them so that could take time to write.</td>
  </tr>
  <tr>
    <td>August 15-<br />August 23</td>
    <td>Final Blow</td>
    <td>Correcting lints, improving documentation, checking if all tests and builds work fine. Anyone should be able to use and improve the code without my intervention - those are the ideals I aim to achieve this week. 1 day for writing mentor evaluation</td>
  </tr>
  <tr>
    <td>August 24-August 30</td>
    <td><i>Party</i></td>
    <td>I would take some time to visit the beautiful beaches in Mumbai or maybe take a weekend off to Goa.</td>
  </tr>
</table>

**Pull Request**: [Pending] https://github.com/astropy/photutils/pull/335<br />

## References
<span id="ref1">[1]</span>: <a target="_blank" href="http://arxiv.org/abs/1212.0564">arXiv:1212.0564</a><br />
<span id="ref2">[2]</span>: DAOPHOT 1987PASP...99..191S <br />
<span id="ref3">[3]</span>: <a href="http://arborjs.org/docs/barnes-hut">Barnes Hut</a><br />
<span id="ref4">[4]</span>: <a href="https://en.wikipedia.org/wiki/Adaptive_quadrature">Adaptive Quadrature</a><br />