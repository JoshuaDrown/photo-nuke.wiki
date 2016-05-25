# Welcome to the photo-nuke wiki!  
Photo-nuke is my attempt to manage my photo library, and my first real excursion into Python. 
## The Problem  
My photo library was a real mess with a few issues:  
##### 1. No standard directory structure. 
 Some directories used event names while others used a 'yyyymmdd' and still others used 'yyyy-mm-dd'. The main directory contained well over 100 subdirectories and rendered finding a photo from a specific day very difficult.  
##### 2. No standard file name convention.  
The photo collection spans multiple years, multiple cameras, and multiple data types. File names were a mixture of DSC, IMG, and other prefixes; one up iterations; and .jpg, .nef, .raw, .tif suffixes. All in mixed case of course.  
##### 3. Duplicates everywhere.  
My wife imports photos to her macbook which is getting old, tired, and relatively unreliable; so I periodically transfer those photos to my desktop (referred to as the 'mintbox'). Since I've made some attempts to organize the photo collection in the past, none of the photos from the macbook are in one specific location, so each time I initiated a transfer, I wound up with duplicates of the previous transfer. This was the initial impetus for the project, but issues 1 and 2 quickly became apparent and gained priority.  
## The Solution (sort of)  
Modern digital media files all contain a header with useful (and not-so-useful) information such as the date/time the photo was taken, the make/model of the camera, and file format to name a few. Most cameras use the Exchangeable image file format (Exif) to record this metadata. I decided to use this metadata, specifically the original date/time stamp, to generate a new directory structure, rename the files, and check for duplicates.  
## The Future...  
Photo-nuke is currently ***very*** user specific. It was written to solve ***my*** problem, and only works from the command line rendering it completely useless to my wife. Also, the duplication check is done ***after*** files are transferred from the macbook, so each time photos are transferred from the macbook ***all*** of the files must be transferred.  
Thoughts for the future include:  
#####* * Duplicate checking to decrease transfer time/volume from macbook  
(This will cut down on Read/Write cycles on the mintbox drive as well)  
#####* * A web interface hosted on mintbox for the wife's ease of use.  
#####* * Make the code more flexible, generic, and shareable.
