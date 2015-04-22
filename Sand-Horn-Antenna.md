Sand Horn Antenna (4/21)
---

Changes include:

* Frequency to 300MHz
* Permittivity to 5
* Found [this documentation](https://smartech.gatech.edu/bitstream/handle/1853/34414/PG_TR_040813_YL.pdf)

*Wavelength*

lambda=c/f or 1/(f*sqrt(u*e))

300MHz in Free Space = **1m**

100MHz with Er=5: **0.4469m**

*Equations*

From Document

*Results*

a=22.35cm, b = 11.17cm (From Rectangular Waveguide section below)

Doc states A=2a, B=2b: **A=44.7cm, B=22.34cm**

Gain @ 300MHz in Er=5, Aperture Efficiency=0.51 (standard?), AB dimensions: **3.204 dBi**

Bandwidth: **169.4%** according to this [website] (http://www.antenna-theory.com/basics/bandwidth.php)


Composition of Soils in Texas
---

**Permittivity of Soils**
* Dry sand	3-5

**Proposed Dielectric Constant:** 5

Rectangular Waveguide using dielectric constant = 5 @ 300MHz
---

Excel sheet used for measurements in RF folder and used calculated using cutoff frequency of TE10 mode

a = 1/(f*2*sqrt(ue))

Dimensions are ~ **22.3 cm long x 11.2 cm high**

Actual: a= 22.35cm, b= 11.17cm

