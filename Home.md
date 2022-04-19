# Welcome to the subskipper wiki!

The wiki is for documenting technical solutions and libraries used.


## 2022-04-19T21:17:52Z - Converting DDS (Direct Draw Surface) images to Base64

This was done using the DDS library from npedotnet:
https://github.com/npedotnet/DDSReader

Conversion to Base64 is made in the module shipDataReader, in the SubSkipper main class.

The DDS image is converted to .png encoded as Base64. The new ships file format will most likely be
a JSON file with all images encoded in base64 in a field.

The recognition manual parser and SubSkipper core will then reconvert from the JSON file to
lists of ship objects which will subsequently be made into the various recognition manuals probably in HTML only.
Initially the file format was XML since it was 2015 when I started working
on this and XML seemed a good idea at the time but JSON is more convenient and reusable now that I 
have worked with it (especially in Android).



