## Getting Started with Orthopaedic 3D Printing

The cost of equipment varies a lot from a few hundred dollars to a few hundred thousand dollars to get started.  Your local engineering department may be able to help you with simple prints.  

Recent interest has caused a boom in low cost technology allowing easy access to your own equipment.  However, this will require maintenance and repair knowledge which can take more time than expected.

We have found it is possible to have models ready in around a 24 hour turnaround time provided the user have the experience necessary, and there are no catastrophic failures as it prints overnight!

## The Equipment

The basic equipment needed includes:

1. 3D Printer
2. Some printing material
3. Software to modify and prepare data
4. DICOM files for the scans you want to prepare

## Hardware

We are using:

* [Ultimaker 2](https://ultimaker.com) which is a[fused deposition style printer](https://en.wikipedia.org/wiki/Fused_deposition_modeling) with PLA material
* [Form 1](http://formlabs.com/), a desktop [stereolithographic printer](https://en.wikipedia.org/wiki/Stereolithography) and the proprietary print medium they sell

## Software

This can be done in any number of ways.  Our development system is a Mac running OS 10.9  The tools currently used are:

1. [3D Slicer](https://www.slicer.org/)
2. [MeshLab](http://meshlab.sourceforge.net/)
3. [Cura](https://ultimaker.com/en/products/cura-software) for the Ultimaker *or* [PreForm](http://formlabs.com/products/preform/) for the form-1

Go download those!

Other things you may find useful:

* [OsiriX](http://www.osirix-viewer.com/) is a Mac OS X viewer.  You can generate simple models with this as well that may be suitable for quick prints.
* [Autodesk MeshMixer](http://www.meshmixer.com/) is free(ish) software from one of the bigger CAD companies.  Useful for adding connections to hole parts connected once the supports have been removed.

 
## Preparing to Print

Before going any further you should spend some time getting familiar with whatever printer you will be using.  Try making a test print.  Read the manuals for the printer and instructions for the software.  All the tools will have slight variations.  We found the defaults settings for both of our printers quite usable for basic prints.

## Step-by-step Printing

1. Obtain DICOM data
  * Our medical imaging department can provide anonymized DICOM data on CD or a USB stick if you can provide one.  Take care to obtain consent where appropriate and store the data in a secure location.  If the staff are available this take 5-10 minutes.
2. Format the data
  1. [[Segment]] the data
    * This involves using 3D Slicer, or something similar, to define what needs printing
  2. Export it as a temporary STL file
  3. Further process with MeshLab
    * Smooth the surface (Laplacian filter) and apply the quadric edge collapse decimation filter to decrease the number of polygons in the shape and make things more manageable in the printer's software.
  3. Export it AGAIN as the final STL file
3. Prep the model for printing on your printer software (Cura, PreForm, etc)
  * The software allows you to import the STL file and manipulate print quality settings and position to optimize the print time
4. Print the model 
  * larger models take a significant amount of time
5. Clean the model
  * Remove the support structures
  * Some people sand the models down or steam them in acetone to smooth the surface
