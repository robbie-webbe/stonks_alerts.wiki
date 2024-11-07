## Classification Overview ##

Following the detection of variable sources a classification of the source type is desirable. This is in order to fully understand the nature of the underlying variability, and how it might fit within the population of other such variable sources of that class. As such, we aim to provide classifications for as many of the STONKS alert sources from this Galactic Plane survey. X-ray information alone is, however, unlikely to be able to fully distinguish between different classes of sources, and so consultation of multi-wavelength information may be needed. Such an approach has several pitfalls, and so any classifications made herein should be treated with appropriate caution as the most likely classification with all current information as of the date of the classification. This issue is further compounded by the nature of the observing region in question for this survey. Observations of sources in the Galactic Plane are likely to be heavily affected by extinction and absorption along the line of sight. This absorption will affect the quality of spectral fitting as well as the ability to determine multi-wavelength counterparts to our X-ray sources.

The mechanism we follow for the classification of sources is then as follows:
1. Verification of identified SIMBAD source counterparts.
2. Identification of Optical and Infrared counterparts through examination of GAIA, 2MASS and AllWISE catalogues.
3. Examination of lightcurves for features of interest, including potential periodicity.
4. Spectral fitting to absorbed models of - bbody, powerlaw, bremss, apec, raymond.
5. For sources previously detected by XMM and/or Chandra, lookup of source classification in CLAXBOI and/or MUWCLASS if available.

6. At this stage we may make a provisional classification for new sources, using the following additional steps, as:

* Star
  - Verify that GAIA catalogue has source identified as star.
  - Use ARIADNE to determine stellar class and luminosity.
  - Verify that plasma models are appropriate to the X-ray spectra.
  - Verify that the X-ray to optical flux ratio and X-ray to bolometric luminosity ratio are within expected stellar ranges. i.e. log(Fx/Fopt) < 0, and log(Lx/Lbol) < -2.

* Young Stellar Object
  - Identify near-IR excess, in accordance with [Zeidler et. al. 2014](https://www.aanda.org/articles/aa/full_html/2016/01/aa24376-14/aa24376-14.html).
  - Cross-match source location with that of known star-forming regions.
  - Verify that the X-ray spectrum is equally well fit by an absorbed "raymond" model with abundance set to 30%.

* Cataclysmic Variable
  - Identification of periodicity in lightcurves.
  - Confirm that the X-ray to optical flux ratio and X-ray to bolometric luminosity ratio are within expected ranges.
  - Verify that the X-ray spectrum is well fit by an optically thin plasma model (mkcflow).

* X-Ray Binary
  - Lack of clear optical and IR counterpart.
  - Spectrum best fit by blackbody and/or power law components with parameters matching those expected for XRBs.


There are several sources even following this process which still remain unclassified, and these are classed as Unclassed. For these sources we provide provisional classifications, although these should be treated with the utmost of caution, which are determined as follows:




### Class Populations ###
The total numbers of sources within each class as determined by our classification methodology are below. For each class we note the number of sources which were not previously known (so are first detections in this analysis) in the bracketed number.

Total Sources (Previously known X-ray source): 70 (45)

[Star](https://github.com/robbie-webbe/stonks_alerts/wiki/Galactic-Plane-MYHP-%E2%80%90-Classification#star): 21 ()  
[Young Stellar Object](https://github.com/robbie-webbe/stonks_alerts/wiki/Galactic-Plane-MYHP-%E2%80%90-Classification#young-stellar-object): 7 ()  
[Cataclysmic Variable](https://github.com/robbie-webbe/stonks_alerts/wiki/Galactic-Plane-MYHP-%E2%80%90-Classification#cataclysmic-variable): 2 ()  
[Low-Mass X-ray Binary](https://github.com/robbie-webbe/stonks_alerts/wiki/Galactic-Plane-MYHP-%E2%80%90-Classification#low-mass-x-ray-binary): 1 ()  
[High-Mass X-ray Binary](https://github.com/robbie-webbe/stonks_alerts/wiki/Galactic-Plane-MYHP-%E2%80%90-Classification#high-mass-x-ray-binary): 1 ()  
[RS CVn Variable](https://github.com/robbie-webbe/stonks_alerts/wiki/Galactic-Plane-MYHP-%E2%80%90-Classification#rs-cvn-variable-1): 1 ()  
[$\gamma$-Cas Star](https://github.com/robbie-webbe/stonks_alerts/wiki/Galactic-Plane-MYHP-%E2%80%90-Classification#gamma-cas-star-1): 1 ()  
[Magnetar](https://github.com/robbie-webbe/stonks_alerts/wiki/Galactic-Plane-MYHP-%E2%80%90-Classification#magnetar-1): 1 ()  

[Undetermined](https://github.com/robbie-webbe/stonks_alerts/wiki/Galactic-Plane-MYHP-%E2%80%90-Classification#undetermined): 




## Class Listings ##

We here list the specific sources which comprise each class. Those objects which are considered "new" x-ray sources (i.e. they were not previously catalogued by XMM-Newton, Chandra, Swift etc) are listed in **bold**. The classes are listed in reverse order by their populations, with those classes with fewest sources listed first. For each source we list the observation causing the alert, the alert type, and give a source flux and **estimated** X-ray luminosity for a specified distance. Those sources which have continued to resist a firm classification are listed in the final class as Undetermined.

### Magnetar ###

[Source 45 - 4XMM J175136.9-275858](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-41-%E2%80%90-50#source-45---4xmm-j1751369-275858). High Flux. Spectral. $3.72 \times 10^{-12}$ erg s $^{-1}$ cm $^{-2}$. $L_X = 2.8\times 10^{34}$ erg s $^{-1}$ at 8kpc.

### $\gamma$-Cas Star ###

[Source 38 - 4XMM J175328.4-244627](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-31-%E2%80%90-40#source-38---4xmm-j1753284-244627). High Flux. $9.70 \times 10^{-12}$ erg s $^{-1}$ cm $^{-2}$. $L_X = 3.3\times 10^{33}$ erg s $^{-1}$ at 1.8kpc.

### RS CVn Variable ###

[Source 51 - 4XMM J173030.7-343220](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-51-%E2%80%90-60#source-51---4xmm-j1730307-343220). Low Flux. Spectral. $\sim2 \times 10^{-12}$ erg s $^{-1}$ cm $^{-2}$. $L_X \sim3\times 10^{31}$ erg s $^{-1}$ at 0.4kpc.

### High-Mass X-ray Binary ###

[Source 48 - 4XMM J173527.5-325554](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-41-%E2%80%90-50#source-48---4xmm-j1735275-325554). Past Variability. Spectral. $2.4 \times 10^{-12}$ erg s $^{-1}$ cm $^{-2}$. $L_X 1.5\times 10^{35}$ erg s $^{-1}$ at 28kpc.

### Low-Mass X-ray Binary ###

[Source 54 - 4XMM J173009.3-343643](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-51-%E2%80%90-60#source-54---4xmm-j1730093-343643). High Flux. Spectral. $2.8 \times 10^{-12}$ erg s $^{-1}$ cm $^{-2}$. $L_X 1.6\times 10^{34}$ erg s $^{-1}$ at 8kpc. 

### Cataclysmic Variable ###

[Source 1 - 4XMM J173828.0-292842](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-1-%E2%80%90-10#source-1---4xmm-j1738280-292842). First Det. Spectral. $2.6 \times 10^{-13}$ erg s $^{-1}$ cm $^{-2}$. $L_X 1.1\times 10^{33}$ erg s $^{-1}$ at 8kpc. **Candidate CV**.

[Source 20 - 4XMM J172558.5-353231](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-11-%E2%80%90-20#source-20---4xmm-j1725585-353231). Past Var/Low Flux. $4-13 \times 10^{-14}$ erg s $^{-1}$ cm $^{-2}$. $L_X 2-4\times 10^{30}$ erg s $^{-1}$ at 0.87kpc. 

### Young Stellar Object ###

[Source 18 - 4XMM J172600.8-341423](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-11-%E2%80%90-20#source-18---4xmm-j1726008-341423). Past Var. $7.1 \times 10^{-14}$ erg s $^{-1}$ cm $^{-2}$. $L_X 4.9\times 10^{30}$ erg s $^{-1}$ at 0.55kpc. 

[Source 21 - 4XMM J172107.8-355012](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-21-%E2%80%90-30#source-21---4xmm-j1721078-355012). High flux. $1.4 \times 10^{-13}$ erg s $^{-1}$ cm $^{-2}$. $L_X 2.3\times 10^{32}$ erg s $^{-1}$ at 3.5kpc. 

[Source 25 - 4XMM J172111.1-355507](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-21-%E2%80%90-30#source-25---4xmm-j1721111-355507). High Flux. $\sim 3 \times 10^{-13}$ erg s $^{-1}$ cm $^{-2}$. $L_X \sim 3\times 10^{31}$ erg s $^{-1}$ at 1.0kpc. 

[Source 27 - 4XMM J171932.1-360939](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-21-%E2%80%90-30#source-27---4xmm-j1719321-360939). High Flux. Spectral. $2.0 \times 10^{-13}$ erg s $^{-1}$ cm $^{-2}$. $L_X 7.5\times 10^{31}$ erg s $^{-1}$ at 2kpc.

[Source 28 - 4XMM J171940.2-360728](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-21-%E2%80%90-30#source-28---4xmm-j1719402-360728). High Flux. Spectral. $1.5 \times 10^{-13}$ erg s $^{-1}$ cm $^{-2}$. $L_X 5 \times 10^{31}$ erg s $^{-1}$ at 2kpc.

[Source 37 - 4XMM J180032.6-240238](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-31-%E2%80%90-40#source-37---4xmm-j1800326-240238). First Det. Spectral. $1.7 \times 10^{-13}$ erg s $^{-1}$ cm $^{-2}$. $L_X 4.5\times 10^{32}$ erg s $^{-1}$ at 4kpc.

[Source 67 - No 4XMM name](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-61-%E2%80%90-70#source-67---no-4xmm-name). First Det. Spectral. $8.2 \times 10^{-13}$ erg s $^{-1}$ cm $^{-2}$. $L_X 1\times 10^{32}$ erg s $^{-1}$ at 1.2kpc.

### Star ###

[Source 7 - 4XMM J173959.5-303847](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-1-%E2%80%90-10#source-7---4xmm-j1739595-303847). Low Flux. $2.8 \times 10^{-14}$ erg s $^{-1}$ cm $^{-2}$. $L_X 9.4\times 10^{27}$ erg s $^{-1}$ at 0.05kpc.

[Source 11 - 4XMM J172553.8-341654](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-11-%E2%80%90-20#source-11---4xmm-j1725538-341654). High Flux. Spectral. $2.2 \times 10^{-13}$ erg s $^{-1}$ cm $^{-2}$. $L_X 6.6\times 10^{31}$ erg s $^{-1}$ at 1.7kpc.

[Source 12 - 4XMM J172601.2-341621](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-11-%E2%80%90-20#source-12---4xmm-j1726012-341621). Low Flux. $4.3 \times 10^{-14}$ erg s $^{-1}$ cm $^{-2}$. $L_X 5.4\times 10^{31}$ erg s $^{-1}$ at 1.6kpc.

[Source 13 - 4XMM J172442.0-341936](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-11-%E2%80%90-20#source-13---4xmm-j1724420-341936). High Flux. $2.6 \times 10^{-13}$ erg s $^{-1}$ cm $^{-2}$. $L_X 2.1\times 10^{31}$ erg s $^{-1}$ at 1.0kpc.

[Source 14 - 4XMM J172441.7-341127](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-11-%E2%80%90-20#source-14---4xmm-j1724417-341127). Past Var. $1.2 \times 10^{-13}$ erg s $^{-1}$ cm $^{-2}$. $L_X 3.9\times 10^{31}$ erg s $^{-1}$ at 1.9kpc.

[Source 17 - 4XMM J172555.8-341231](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-11-%E2%80%90-20#source-17---4xmm-j1725558-341231). Past Var. $8.3 \times 10^{-14}$ erg s $^{-1}$ cm $^{-2}$. $L_X 1.1\times 10^{31}$ erg s $^{-1}$ at 1.4kpc.

[Source 24 - 4XMM J172452.6-361420](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-21-%E2%80%90-30#source-24---4xmm-j1724526-361420). Low Flux. Spectral. $5.1 \times 10^{-15}$ erg s $^{-1}$ cm $^{-2}$. $L_X 6.5\times 10^{29}$ erg s $^{-1}$ at 0.42kpc.

[Source 29 - 4XMM J172406.7-372757](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-21-%E2%80%90-30#source-29---4xmm-j1724067-372757). Low Flux. Spectral. $9.8 \times 10^{-14}$ erg s $^{-1}$ cm $^{-2}$. $L_X 7.3\times 10^{27}$ erg s $^{-1}$ at 0.03kpc.

[Source 30 - 4XMM J172337.4-373443](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-21-%E2%80%90-30#source-30---4xmm-j1723374-373443). Low Flux. $1.8 \times 10^{-14}$ erg s $^{-1}$ cm $^{-2}$. $L_X 7.3\times 10^{27}$ erg s $^{-1}$ at 0.03kpc.

[Source 32 - 4XMM J175440.8-271954](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-31-%E2%80%90-40#source-32---4xmm-j1754408-271954). Low Flux. Spectral. $5.9 \times 10^{-14}$ erg s $^{-1}$ cm $^{-2}$. $L_X 4.7\times 10^{30}$ erg s $^{-1}$ at 0.84kpc.

[Source 33 - 4XMM J175448.0-262523](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-31-%E2%80%90-40#source-33---4xmm-j1754480-262523). Past Var. $1.9 \times 10^{-14}$ erg s $^{-1}$ cm $^{-2}$. $L_X 3.3\times 10^{31}$ erg s $^{-1}$ at 2.2kpc.

[Source 35 - 4XMM J175428.7-261603](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-31-%E2%80%90-40#source-35---4xmm-j1754287-261603). High Flux. $9.4 \times 10^{-14}$ erg s $^{-1}$ cm $^{-2}$. $L_X 6.5\times 10^{31}$ erg s $^{-1}$ at 2.5kpc.

[Source 41 - 4XMM J180043.2-240149](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-41-%E2%80%90-50#source-41---4xmm-j1800432-240149). High flux. $7.2 \times 10^{-13}$ erg s $^{-1}$ cm $^{-2}$. $L_X 9.9\times 10^{31}$ erg s $^{-1}$ at 1.5kpc.

[Source 47 - 4XMM J173819.1-302355](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-41-%E2%80%90-50#source-47---4xmm-j1738191-302355). Past Var. Spectral. $5.0 \times 10^{-14}$ erg s $^{-1}$ cm $^{-2}$. $L_X 6.1\times 10^{29}$ erg s $^{-1}$ at 0.36kpc.

[Source 53 - 4XMM J173110.1-344043](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-51-%E2%80%90-60#source-53---4xmm-j1731101-344043). High Flux. $2.4 \times 10^{-13}$ erg s $^{-1}$ cm $^{-2}$. $L_X 2.5\times 10^{31}$ erg s $^{-1}$ at 1.0kpc.

[Source 56 - 4XMM J175208.6-271028](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-51-%E2%80%90-60#source-56---4xmm-j1752086-271028). Low Flux. Spectral. $1.4 \times 10^{-13}$ erg s $^{-1}$ cm $^{-2}$. $L_X 1.7\times 10^{30}$ erg s $^{-1}$ at 0.25kpc.

[Source 58 - 4XMM J175316.7-265249](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-51-%E2%80%90-60#source-58---4xmm-j1753167-265249). Low Flux. $4.1 \times 10^{-13}$ erg s $^{-1}$ cm $^{-2}$. $L_X 1.9\times 10^{31}$ erg s $^{-1}$ at 0.85kpc.

[Source 63 - 4XMM J173057.6-333048](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-61-%E2%80%90-70#source-63---4xmm-j1730576-333048). Low Flux. $1.3 \times 10^{-13}$ erg s $^{-1}$ cm $^{-2}$. $L_X 1.2\times 10^{31}$ erg s $^{-1}$ at 0.77kpc.

[Source 64 - ?4XMM J174223.3-311610?](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-61-%E2%80%90-70#source-64---4xmm-j1742233-311610). First Det. $3.8 \times 10^{-13}$ erg s $^{-1}$ cm $^{-2}$. $L_X 4.3\times 10^{31}$ erg s $^{-1}$ at 1.4kpc. 

[Source 65 - ?4XMM J173941.1-292939?](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-61-%E2%80%90-70#source-65---4xmm-j1739411-292939). First Det. $2.0 \times 10^{-13}$ erg s $^{-1}$ cm $^{-2}$. $L_X 6.2\times 10^{32}$ erg s $^{-1}$ at 5.8kpc. 

[Source 66 - 4XMM J173923.9-293301](https://github.com/robbie-webbe/stonks_alerts/wiki/GP-MYHP-Sources-61-%E2%80%90-70#source-66---4xmm-j1739239-293301). Past Var. Spectral. $4.2 \times 10^{-13}$ erg s $^{-1}$ cm $^{-2}$. $L_X 1.9\times 10^{32}$ erg s $^{-1}$ at 6.0kpc. 

### Undetermined ###


