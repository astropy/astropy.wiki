<span style="font-family: verdana, geneva;"><strong><strong>Background </strong></strong></span>
</ul>

---

<p><span style="font-family: verdana, geneva;">&nbsp;</span></p>
<p><span style="font-family: verdana, geneva;">I am a third-year Computer Engineering student, mainly interested in software development and engineering.</span></p>
<p><span style="font-family: verdana, geneva;">Regarding my experience, I have been coding in Java for three years,took a C/C++ class and worked with algorithms, database, web, and mobile implementation using mainly Java.</span></p>
<p><span style="font-family: verdana, geneva;">I use Eclipse for Java and C++ and Android Studio for android. I use Windows machine but I worked on Linux before for approximately one year so switching OS if needed won't be a problem. &nbsp;</span></p>
<p><span style="font-family: verdana, geneva;">As I am &nbsp;new to Python I found myself very comfortable learning and writing it because of its C-style syntax and it became more powerful when I used OOP with it, I use Anaconda and Spyder IDE and tried pycharm, worked with ipython notebooks and experimented with packages, including Astropy and SciPy.</span></p>
<p><span style="font-family: verdana, geneva;">I took three physics classes and a Statistics and Probability class, which served as an introductory point to understand the nature of this project. In addition, I am doing further self-study courses on related subjects to this project before the program starts to make sure my progress will meet the timeline suggested.</span></p>
<p><span style="font-family: verdana, geneva;">I am generally interested in astronomy and cosmology and very interested in computational science implementation. Other hobbies include reading, sci-fi movies and documentaries, video games and open source hardware (Arduino and recently Raspberry Pi).</span></p>
---
<p><span style="font-family: verdana, geneva;"><strong>Project&nbsp;Details&nbsp;</strong></span></p>
<li><span style="font-family: verdana, geneva;">Proposal Abstract:</span></li>
</ul>
<p><span style="font-family: verdana, geneva;">The <code>Quantity</code> class is powerful but doesn't have particularly useful support for uncertainties on quantities or other statistical approaches to thinking about numbers. A very straightforward way to make progress on this would be to create a subclass of <code>Quantity</code> called &ldquo;<code>Distribution</code>&rdquo; (or similar) that represents a probability density function of a quantity as Monte-Carlo-sampled arrays. This project would involve implementing this subclass, propagating operations while combining distributions, as well as tools for extracting useful information from such distributions. If there is time, this could also involve expanding this system to support common analytically-representable distributions such as Gaussian and Poisson distributions.</span></p>
---
<ul>
<li><span style="font-family: verdana, geneva;">Proposal Detailed Description:</span></li>
</ul>
<p><span style="font-family: verdana, geneva;">This project aims to provide a new class in Astropy capable of performing some statistical functionality on quantities. The <code>Distribution</code> class will improve the accuracy and clarity when interrupting data by making meaningful predictions and analyses on the given data.</span></p>
<p><span style="font-family: verdana, geneva;">I will start this project by discussing with my mentors the best approach to develop the <code>Distribution</code> class. I will use the section in the <code>Quantity</code> docs for subclassing as a guide, <code>Distribution</code> will benefit from <code>Numpy</code> characteristic, which <code>Quantity</code> uses, as an example implementing the mean and the variance (standard deviation) for the distribution to provide a <code>Quantity</code> like operations for&nbsp;<code>Distribution</code> to make it as easy as possible for the user to use, <a href="https://docs.scipy.org/doc/scipy-0.15.1/reference/stats.html"><code>scipy.stats</code></a> and <a href="http://docs.scipy.org/doc/numpy/reference/routines.random.html"><code>numpy.random</code></a> may work as a reference during the process.</span></p>
<p><span style="font-family: verdana, geneva;">After that, add some methods to actually implement a statistical logic, it will involve getting the Gaussian/Normal distribution for continuous variables and Poisson distribution for discrete variables, combine two distributions based on the mean (and variance if applicable), calculate the PDF and CDF for a distribution. &nbsp;</span></p>
<p><span style="font-family: verdana, geneva;">Next, I&rsquo;ll write an API for the <code>Distribution</code> class quite familiar to the Astropy logic as stated before, it will look something like this to get a Gaussian /Normal &nbsp;distribution:</span></p>
<p><span style="font-family: verdana, geneva;"><code>#To define a quantity</code></span></p>
<p><span style="font-family: verdana, geneva;"><code>from astropy import units as u</code></span></p>
<p><span style="font-family: verdana, geneva;"><code>q = &nbsp;[1.,2.,3.] *u.m &nbsp;</code></span></p>
<p><span style="font-family: verdana, geneva;"><code>#To define a distribution</code></span></p>
<p><span style="font-family: verdana, geneva;"><code>from astropy import distribution as dist</code></span></p>
<p><span style="font-family: verdana, geneva;"><code>var = 0.5 * u.m &nbsp;&nbsp;</code></span></p>
<p><span style="font-family: verdana, geneva;"><code>#norm is a normal continuous random variable</code></span></p>
<p><span style="font-family: verdana, geneva;"><code>d= dist.norm(q, var=var, sample=size)</code></span></p>
<p><span style="font-family: verdana, geneva;"><code>q</code> works as the mean, which is the center of the distribution. <code>var</code> is the variance; the standard deviation of the distribution, <code>sample</code> is the output shape of the distribution. later on,the&nbsp;user will be able to query any distribution easily by invoking some methods that will look like this; <code>some_distribution.mean()</code> returns mean, <code>some_distribution.get_size()</code> returns the size and <code>norm.pdf(d)</code> to get the probability density function.</span></p>
<p><span style="font-family: verdana, geneva;">Then, if time is available, &nbsp;some features will be added to make even more accurate data interruptions, examples (if they have not already been added during the development process): normality check, error analysis and dealing with uncertainties.</span></p>
<ul>
<li><span style="font-family: verdana, geneva;">Link to a patch: <a href="https://github.com/astropy/astropy/pull/3609">https://github.com/astropy/astropy/pull/3609</a></span></li>
</ul>
<p>&nbsp;</p>
---
<ul>
<li><span style="font-family: verdana, geneva;">Timeline:</span></li>
</ul>
<table style="border-color: black; float: left;" border="1" cellpadding="0.069">
<tbody>
<tr>
<td>
<p><span style="font-family: verdana, geneva;">April 27 to May 24 (Community Bonding Period)</span></p>
</td>
<td>
<p style="text-align: justify;"><span style="font-family: verdana, geneva;">Discuss with the mentors how the final class should look like, read the documentation for quantity and Astropy development best practice, become familiar with statistical implementations in Python look on other classes with a similar concept and come with a general idea on how the new class will serve in Astropy.</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-family: verdana, geneva;">May 25 to June 1 (weeks 1 and 2)</span></p>
</td>
<td>
<p style="text-align: justify;"><span style="font-family: verdana, geneva;">Begin working on the class defining the essential methods and determine what other methods should be override that will make sense to use with the distribution.</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-family: verdana, geneva;">June 8 (week 3)</span></p>
</td>
<td>
<p style="text-align: justify;"><span style="font-family: verdana, geneva;">Test the class, find if there are any &nbsp;bugs, unnecessary or &nbsp;necessary code make sure it follows the Astropy best practice.</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-family: verdana, geneva;">June 15, June 22 (weeks 4 and 5)</span></p>
</td>
<td>
<p style="text-align: justify;"><span style="font-family: verdana, geneva;">Writing the specific statistical methods that will help make the best use of the class, like generating Gaussian/normal and Poisson distribution then calculate the PDF and CDf.</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-family: verdana, geneva;">June 29 (week 6)</span></p>
</td>
<td>
<p style="text-align: justify;"><span style="font-family: verdana, geneva;">Test the methods functionality, add or remove extra methods, make sure everything is intact and working like it should.</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-family: verdana, geneva;">July 6, July 13 (weeks 7 and 8)</span></p>
</td>
<td>
<p style="text-align: justify;"><span style="font-family: verdana, geneva;">Write an appropriate API to make the most of the class in a simple and user-friendly way, define how the class components should interact with each other and with other classes.</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-family: verdana, geneva;">June 20 (week 9)</span></p>
</td>
<td>
<p style="text-align: justify;"><span style="font-family: verdana, geneva;">Test the API in various situations, try to make sure everything falls in place and performing as it is meant to.</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-family: verdana, geneva;">June 27 (week 10)</span></p>
</td>
<td>
<p style="text-align: justify;"><span style="font-family: verdana, geneva;">Debug the project as a whole, making sure it performs as optimal as possible</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-family: verdana, geneva;">August 3, August 10 (weeks 11 and 12)</span></p>
</td>
<td style="text-align: justify;">
<p><span style="font-family: verdana, geneva;">Serve as a buffer in case something goes wrong or any delay happens. Add other features that will improve or make a valuable addition to the nature of the class like: standard error, normality check and uncertainty distribution, etc.</span></p>
</td>
</tr>
<tr>
<td>
<p><span style="font-family: verdana, geneva;">12-21 August</span></p>
</td>
<td style="text-align: justify;">
<p><span style="font-family: verdana, geneva;">Add final pieces to the documentation to make it easy for future changes and write a how-to guide to help the users understand how to work with the Distribution class.</span></p>
</td>
</tr>
</tbody>
</table>