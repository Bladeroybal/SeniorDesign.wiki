#  Data Handling 
After the talk with TTI, it was clear that data being stored onto the Nuc and transferred to the server would be file type (.DZT). This is significantly different than before, where the software side was designed to pull the contents of a text file off the server.  These DZT files may only be opened using the GPR proprietary software.  Therefore, the files must be downloaded from the server onto the local computer to be opened using software such as Radan.  

I decided to alter the Python code that is designated to pull the data from the server into use on the local computer.  The new purpose is to constantly check the server for any updated files while the RC vehicle is finishing up collecting data.  Once the RC vehicle has reached a Wifi where the Nuc can offload the data, the Python code will show an update in the URLs on the server.  At this point, the while loop will be halted and the new file will be downloaded for use on the local computer.  

__  Technical Specifics of Code


#  Discussion with Texas A&M Transportation Institute 
On Monday, April 4th, I met with Tom Scullion and other members of TTI to discuss GPR data.  I was hoping to obtain a data set from a previous job in order to understand what kind of data we will be dealing with. Unfortunately, the only data that Lee could give me was in the GSSI format and requires their software to open.  Therefore, in order to use this data at all or in the future when we purchase a GSSI radar unit (Tom recommended the GSSI unit for our project specifications), we will have to use the data processing software and my unit will not have too much coding.  This poses a great problem for my section because according to TTI, the processing software is too difficult to create by myself given the collected data from a GPR unit that is commercially bought. 

Another concern that Tom and the crew had for our project, was that the clay that is typical in college station would be too wet to obtain accurate reading of roots.  He said that because the roots are thin and they collect water (dielectric of 81) the readings will be thrown off as it loses intensity through the damp soil.  I told him about the idea to construct a box of soil with PVC in the middle to take sample data of, and he said that this would also be troublesome because of the reflected signals from the side of the box that will bounce around and corrupt the collection of signals.  There needs to be discussion with professors and students to determine what the best course of action is.  



# Collecting Data from the Server

Initially, I began trying to write code in Python to request data from the server that Matthan created.  Unfortunately using a socket to connect to the server caused problems.  I was having great success connecting to the server using a socket, but it would not read the data from separate files. Theoretically, the socket creates a connection from the server and the inserted url address.  The great thing about using a socket, is that if there is an error when trying to connect or obtain data, the socket coding can be written to handle the error push back and break the code.  

I found the best method of obtaining data from the server would be to use a new module in Python called Requests.  It is a very simplified server request module, that connects to a URL, which can be set to any file on the server website.  This read the data perfectly, but I am worried that in the end there will be problems to constantly update the coding and making the code continually update when data is pushed to the server. 


#  Basics of GPR Image Processing

GPR uses generated electromagnetic RF pulses of 10-1000 MHz.  These pulses are reflected off of subsurface features.  The pulses reflect back and are collected by the antenna digitally.  The general process for processing GPR data from a unit receiver is as follows:

Raw data is collected and then altered for the effects of signal saturation using the GPR unit software. It is goes through deconvolution and put through a bandpass filter. The velocity analysis must be conducted and the elevation must be corrected given the static airwave and groundwave readings.  

So many signals are being received by the antenna to collect data, including the airwave, ground wave, reflected signal and bouncing signals.  The antenna eventually becomes saturated by signals and begins to operate incorrectly.  This makes it hard to distinguish the difference in the signals and also decays the higher frequency traces (reflected signals) on collection.  This needs to be corrected by a DC offset shift in amplitude towards zero.  The optimal filter is a low pass filter.  

As the GPR transmits pulses, the deeper penetrating signals arrive later with a lower amplitude than quickly reflected signals.  This difference must be accounted for, and a time-variant reflection signal equalization function such as Automatic Gain Control (AGC) is used. 

Before using a bandpass signal, the resolution is increased for better results. This is where the spiking wavelet deconvolution comes in.  Then a bandpass filter is applied to each reflected signal.  To determine the signal frequency bands, amplitude of each trace is recorded and summed together.  GPR systems are said to have bandwidths that are the same as the center frequency. 

 Velocity analysis is used to determine the materials that the RF pulses are being sent through, and to zero out the system.  Using an airwave, that travels at the speed of light above ground to the antenna, and the groundwave, which arrives second to the antenna and is right underground directly to the antenna, calculations can be done to measure the velocity of the pulses underground and to determine the dielectrics that will be dealt with. 

Elevation correction is used to account for changes in the surface near the antenna.  If not accounted for, the layers will be offset if the antenna passes over a mound of dirt.  The airwave is used to account for the changes in subsurface realistically.  The elevation correction is accounted for for a change in time for the attenuation of a signal, given by elevation divided by the velocity of the signal.

Static corrections can be made to account for a significantly different dielectric at the surface.  If the surface velocity is that much different than subsurface velocity (airwave vs groundwave), then this must be accounted for through another time shift in signal attenuation.  This would be used specifically in our case when the ground is water saturated (clay) compared to a dry surface and top region of subsurface. Then the time difference in arrival of the groundwave and the water table reflection depends on the first layer velocity, second layer velocity, and a few other factors.

Finally, migration relocates the reflections to their initially generation point based on the velocity spectrum to generate a map of the subsurface region.  

   
#  Notes on Matlab Radar Processing


Most Recent Notes on Imitating GPR Data

*  http://www.mathworks.com/help/phased/gs/end-to-end-radar-system.html
*  http://docs.scipy.org/doc/scipy-0.14.0/reference/generated/scipy.signal.square.html
*  http://math.stackexchange.com/questions/972828/sin-wave-sampling-and-plotting-python


Server Request Notes

*  http://docs.python-requests.org/en/latest/user/quickstart/
