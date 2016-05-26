# Segmenting Bone in 3D Slicer

There are multiple ways to do this.  OsiriX has some built in tools, but it was difficult to get a usable STL file out of it.  3D Slicer is slightly less intuitive but offers a much more powerful suite of tools for segmenting and editing the DICOM data.

This is a complex process.  A good overview of how this applies to bone data can be found here:

[Tutorial: Preparing Data for 3D Printing Using 3D Slicer
](https://www.youtube.com/watch?v=MKLWzD0PiIc)

Take your time and go through the whole process with your own data.  Should basically get you to the point of loading an STL file in to your printer's software.

A major problem with automating the segmentation of bone, particularly in fractures near joint surfaces is that metaphyseal bone becomes quite thin near the join surface.  Software has a difficult time distinguishing this from surrounding soft tissue.  The lines are further blurred when there isn't a healthy layer of cartilage between opposing joint surfaces.

I found the solution to generating better prints was to use the windowing feature in slicer to select roughly the density of bone, then go through each slice of the CT by hand and "paint" the areas near the joint surface as needed to separate the bone and fragments.

Higher quality CT scans may offer better resolution.  Discussion with your local radiologist or CT technician may help you in implementing a better scanning technique if you know you will be interested in printing the model.
