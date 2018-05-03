## Mac-OSX

The 'sips' utility comes already installed on mac osx.  Try running:

    sips -s format png infercnv.pdf --out infercnv.png

and then open the infercnv.png image file.  

## Linux

On linux, you can use imagemagick as described [here](http://www.ihaveapc.com/2014/10/quickly-convert-pdf-documents-to-images-in-linux-mint/)

    convert infercnv.pdf infercnv.jpg 

and alter resolution with additional parameters, ie.

    convert -density 200 -quality 90 infercnv.pdf infercnv.jpg 

