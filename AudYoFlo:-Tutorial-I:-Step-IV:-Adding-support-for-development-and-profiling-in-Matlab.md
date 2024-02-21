In this part of this tutorial, we will modify our algorithm node to be run and profiled in Matlab. In case development is ongoing, a Matlab port is a useful way to analyse possible algorithm problems and to realize and verify C ports of algorithmic modifications.

Starting point for this part of the tutorial is the latest version of the code in step III. We will modify the code and finalize step IV of our tutorial.

# Running the algorithm within the Matlab host

Given a full release of the AudYoFlo platform compiled with options for Matlab support, in the runtime release folder, there will be a generic start script denoted as `start-jvx-mat.bat`,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/08a498f2-912b-45e3-a5c3-99c6e81bd7d2)

In order to procede, we can double-click on the start script to run Matlab,

![grafik](https://github.com/jvxgit/AudYoFlo/assets/90890203/26330f7a-6bcd-41a1-b088-9c6baad27070)

When doing so, additional Matlab paths are added which are required to start the graphical Matlab host. Also, two optional _first commands_ are shown.