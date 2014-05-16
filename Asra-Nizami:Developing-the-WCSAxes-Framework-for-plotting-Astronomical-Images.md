###Project Proposal Information:
>Title: Astropy: Developing the WCSAxes Framework for plotting Astronomical Images

>Abstract: Plotting Astronomical images is an essential part of research in Astronomy and this project is designed to develop a new framework to plot Astronomical images in world coordinate systems (WCS). Although there are packages capable of plotting Astronomical images such as APLpy, we want to develop a package that can be completely integrated with Astropy. A basic implementation of the new framework, WCSAxes already works but a lot more work still needs to be done on this before it can be released.

Proposed Project Timeline:
<center>
<table frame="void" rules="none">
<colgroup><col>
<col>
</colgroup><tbody valign="top">
<tr><th colspan="2">Community Bonding Period April 21 - May 18:</th></tr>
<tr>
<td>Experiment with the existing WCSAxes implementation and work on integrating extra features. My mentor, Tom already has suggestions for features that can be implemented. Read literature on curvilinear coordinates and projections. Interact with other GSoC students and mentors for the project.</td>
</tr>
<tr><th colspan="2">Week 1 May 19- May 25:</th></tr>
<tr>
<td>Write the documentation for the existing features of the WCSAxes</td>
</tr>
<tr><th colspan="2">June 2 -- June 8 (1 week):</th></tr>
<tr>
<td>Begin to implement support for non-pixel coordinate systems and study the "Integration with astropy.wcs and astropy.coordinates" section in the API.</td>
</tr>
<tr><th colspan="2">Week 2 May 26 - June 1:</th></tr>
<tr>
<td>Write a testing framework for the package.</td>
</tr>

<tr><th colspan="2">Week 3 June 2 - June 8:</th></tr>
<tr>
<td>Continue work on tests. I'm setting aside two weeks (weeks 2 and 3) for this in case there are a lot of bugs that need to be fixed.</td>
</tr>

<tr><th colspan="2">Week 4 June 9 - June 15:</th></tr>
<tr>
<td>Read documentation of NDData. Start writing code that will allow WCSAxes to produce plots of NDData.</td>
</tr>

<tr><th colspan="2">Week 5 June 16 - June 22:</th></tr>
<tr>
<td>Write tests to check if WCSAxes works with NDData objects.</td>
</tr>
<tr><th colspan="2">Week 6 June 23 - June 29:</th></tr>
<tr>
<td>Write documentation for the new code and do more tests/fix bugs if required.</td>
</tr>
<tr><th colspan="2">Week 7 June 30 - July 6:</th></tr>
<tr>
<td>Read documentation of the APLpy package and experiment with it to understand how it works.</td>
</tr>
<tr><th colspan="2">Week 8 and 9 July 7 -  July 20 (2 weeks):</th></tr>
<tr>
<td>Start writing code that will integrate APLpy with WCSAxes.</td>
</tr>
<tr><th colspan="2">Week 10 July 21 - July 27:</th></tr>
<tr>
<td>Test the new code and see if sample old APLpy scripts still work on this version of WCSAxes.</td>
</tr>
<tr><th colspan="2">Week 11 July 28 - August 3:</th></tr>
<tr>
<td>Finish up with testing/fix bugs and write documentation.</td>
</tr>
<tr><th colspan="2">Week 12 August 4 - August 10:</th></tr>
<tr>
<td>Buffer week in case other tasks take longer than anticipated. If there is time, work on adding more features, clean up code and enhance user experience.</td>
</tr>
<tr><th colspan="2">August 11:</th></tr>
<tr>
<td>Suggested pencil down date. Make sure everything looks good and work on cleaning up code and fixing documentation throughout the week!</td>
</tr>
<tr><th colspan="2">August 18:</th></tr>
<tr>
<td>Firm pencil down date. Upload the code!</td>
</tr>

</tbody>
</table>
</center>

###Patch/Code Sample:
I worked on issue #2029 and refactored some repeated code. The link for the pull request is:
https://github.com/astropy/astropy/pull/2219
