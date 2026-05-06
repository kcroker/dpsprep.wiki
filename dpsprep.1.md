    DPSPREP(1)                                dpsprep Manual                               DPSPREP(1)
    
    NAME
           dpsprep - Convert DjVu files to PDF.
    
    SYNOPSIS
           dpsprep [OPTIONS] SRC [DEST]
    
    DESCRIPTION
           Convert DjVu files to PDF.
    
           The  name  comes  from Sony's Digital Paper System (DPS), for which the tool was initially
           developed.
    
    OPTIONS
           --version
                  Show the version and exit.
    
           -d, --delete-working
                  Delete any existing files in the working directory prior to writing to it.
    
           -w, --preserve-working
                  Preserve the working directory after script termination.
    
           -o, --overwrite
                  Overwrite destination file.
    
           -v, --verbose
                  Display debug messages.
    
           -t, --no-text
                  Disable the generation of text layers. Implied by --ocr.
    
           -O1    Use the lossless PDF image optimization from OCRmyPDF (without performing OCR).
    
           -O2    Use the PDF image optimization from OCRmyPDF.
    
           -O3    Use the aggressive lossy PDF image optimization from OCRmyPDF.
    
           -p, --pool-size INTEGER RANGE
                  Size of MultiProcessing pool for handling page-by-page operations.  [x>=0]
    
           -q, --quality INTEGER RANGE
                  Quality of images in output. Used only for JPEG compression, i.e. RGB and Grayscale
                  images. Passed directly to Pillow and to OCRmyPDF's optimizer.  [0<=x<=100]
    
           -m, --mode [infer|bitonal|grayscale|rgb]
                  Override the image modes encoded in the DjVu file for individual  pages.  It  some‐
                  times makes sense to force bitonal images since they compress well.
    
           --dpi INTEGER RANGE
                  Override DPI values encoded in the DjVu file for individual pages.  [x>=1]
    
           --ocr TEXT
                  Perform  OCR via OCRmyPDF rather than trying to convert the text layer. If this pa‐
                  rameter has a value, it should be a JSON dictionary of  options  to  be  passed  to
                  OCRmyPDF.
    
    EXAMPLES
           Produce "file.pdf" in the current directory:
    
                  dpsprep /wherever/file.djvu
    
           Produce "output.pdf" with reduced image quality and aggressive PDF image optimizations:
    
                  dpsprep --quality=30 -O3 input.djvu output.pdf
    
           Produce an output file using a large pool of workers:
    
                  dpsprep --pool=16 input.djvu
    
           Force bitonal images:
    
                  dpsprep --mode bitonal input.djvu
    
           Produce an output file by disregarding the text layer and running OCRmyPDF instead:
    
                  dpsprep --ocr '{"language": ["rus", "eng"]}' input.djvu
    
           Simply disregard the text layer without OCR:
    
                  dpsprep --no-text input.djvu
    
    v2.5.4-11-g6a66e20                          2026-05-06                                 DPSPREP(1)
