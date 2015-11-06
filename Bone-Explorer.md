###A System to Browse and Download CT Scans of Specimens

####Background

The museum has approximately 10 TeraBytes of X-ray CT scans ("cat scans") of fossils. They need an easy and useful application that will allow them to search an archive of images and information about the images.

There are several tasks in this challenge that can be addressed by multiple teams. User Experience can be greatly improved, especially where [search interfaces](http://digimorph.org/advancedsearch.phtml) are concerned.

**Data Requirements:**
* Show the quality of scan for a taxon (species)
* Be able to download that file
* Display additional information about the species, metadata about the file, including:

>     1) When was scan taken
>     2) What was voltage and current when CT was taken
>     3) Who scanned it

####Solutions

* The front end of a Content Management System for maintaining existing scans of data, including their metadata
* A search interface that better serves the needs of the paleontologists
* A back end API that can recall the metadata for images in the archive
* Unifying multiple datasets to improve the quality and synthesis of metadata

####Resources

* [**Digimorph**](http://digimorph.org/index.phtml) - a National Science Foundation dynamic archive of information on digital morphology and high-resolution X-ray computed tomography of biological specimens at the University of Texas in Austin.
* Image stacks of TIFF files
* .pca files with metadata - need translation of file format / parameters
