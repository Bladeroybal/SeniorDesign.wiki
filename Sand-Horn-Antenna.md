Sand Horn Antenna (4/21)
---

Changes include:

* Frequency to 300MHz
* Permittivity to 5
* Found [this documentation](https://smartech.gatech.edu/bitstream/handle/1853/34414/PG_TR_040813_YL.pdf)

*Wavelength*

lambda=c/f or 1/(f*sqrt(u*e))

100MHz in Free Space = **3m**

100MHz with Er=12: **0.8654m**

*Equations*

From Document

*Results*

a=43.282cm, b = 21.641cm (From Rectangular Waveguide section below)

Doc states A=2a, B=2b: **A=86.564cm, B=43.282cm**

Gain @ 100MHz in Er=12, Aperture Efficiency=0.51 (standard?), AB dimensions: **3.206 dBi**


Composition of Soils in Texas
---
 courtesy of [TAMU soildata for Brazos County](http://soildata.tamu.edu/county.htm#a-b)
* Fine, smectitic, thermic, clayey
* Claypan Area


**Permittivity of Soils**
* Dry sand	3-5

**Proposed Dielectric Constant:** 5

Resources
---

(1) Pictures from an UWB antenna book (in RF/pictures)

(2) [PDF notes of Horn Antenna Lecture](http://www.ece.mcmaster.ca/faculty/nikolova/antenna_dload/current_lectures/L18_Horns.pdf)

(3) [Ground Penetrating Radar 2nd Edition - David Daniels] (http://fivedots.coe.psu.ac.th/Software.coe/mit/Ground%20Penetrating%20Radar.pdf)

(4) Modern Antenna Design - Milligan

(5) Development of four novel UWB antennas assisted by FDTD method Design and Optimization - Kwan-ho Lee

(6) Solid Dielectric Horn Antennas - Carlos Salema, Carlos Fernandes, Rama Kant Jha

The three books not highlighted came from Evans Library.

Rectangular Waveguide using dielectric constant = 12 @ 100MHz
---

Excel sheet used for measurements in RF folder and used calculated using cutoff frequency of TE10 mode

a = 1/(f*2*sqrt(ue))

Dimensions are ~ **43.3 cm long x 21.6 cm high**

Actual: a= 43.282cm, b= 21.641cm

Horn Antenna
---

Using Figure 7-3 from (3) Page 182: E-plane universal pattern of a rectangular horn, TE10 mode.

Using H/(lambda)*sin(theta) = 1.5

S = 0.5

Relative Field Strength = 0.6

S = H^2/(8*lambda*R)

solved for R using desired S I want and plugged into H/(lambda)*sin(theta)=1.5

Sin(theta) = 7500/sqrt(R)

I attempted an angle of 30 degrees and got a huge number. Are my dimensions off, or did I mess up elsewhere?

Knowing the angle and the value of b from the waveguide I was going to do. sin(theta)=(0.5*b)/R2. Solving for R2, I could do R-R2 to find the actual length sticking out of the end of the waveguide.