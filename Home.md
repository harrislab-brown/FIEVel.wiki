# Build guide sections
This guide will describe the physical assembly and manufacturing steps involved in building FIEVel, instructions for programming and receiving data from the microcontroller, and techniques for spatial calibration.

See the Pages panel to the right to navigate the build guide, or select sections linked here:
* [1. BOM](https://github.com/harrislab-brown/FIEVel/wiki/1.-BOM)
* [2. Wiring](https://github.com/harrislab-brown/FIEVel/wiki/2.-Wiring)
* [3. Upload code](https://github.com/harrislab-brown/FIEVel/wiki/3.-Upload-code)
* [4. PCB modification](https://github.com/harrislab-brown/FIEVel/wiki/4.-PCB-modification)
* [5. CAD and 3D printing](https://github.com/harrislab-brown/FIEVel/wiki/5.-CAD-and-3D-printing)
* [6. Mechanical assembly](https://github.com/harrislab-brown/FIEVel/wiki/6.-Mechanical-assembly)
* [7. Calibration guide](https://github.com/harrislab-brown/FIEVel/wiki/7.-Calibration-guide)
* [8. Laser modification](https://github.com/harrislab-brown/FIEVel/wiki/8.-Laser-modification)

# Project overview
FIEVel is a Fast, InExpensive Velocimeter based on an optical mouse sensor. Optical mice use a low-resolution image sensor to capture pictures of your desk thousands of times per second. These images are cross-correlated to yield displacements which are sent back to your computer, subsequently moving your on-screen cursor.

FIEVel adapts an ADNS3080 mouse sensor to image tracer particles within the bulk of a fluid by applying basic principles of Particle Image Velocimetry (PIV), a standard technique in fluid velocity measurement. This includes the addition of a specialized lens system, a laser to illuminate the measurement region, and a dedicated microcontroller to receive displacement data and communicate with your computer. This system can be used for 2-component velocimetry measurements at up to 6-bit resolution and 6600Hz sample rate, allowing for applications ranging from basic flow measurement for education and industry to research-grade resolution of turbulence spectra.



