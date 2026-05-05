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
    
           --ocr TEXT
                  Perform OCR via OCRmyPDF rather than trying to convert the text layer. If this  pa‐
                  rameter  has  a  value,  it  should be a JSON dictionary of options to be passed to
                  OCRmyPDF.
    
           --dpi INTEGER RANGE
                  Override DPI values encoded in the DjVu file for individual pages.  [x>=1]
    
           -m, --mode [infer|bitonal|grayscale|rgb]
                  Override the image modes encoded in the DjVu file for individual  pages.  It  some‐
                  times makes sense to force bitonal images since they compress well.
    
           -q, --quality INTEGER RANGE
                  Quality of images in output. Used only for JPEG compression, i.e. RGB and Grayscale
                  images. Passed directly to Pillow and to OCRmyPDF's optimizer.  [0<=x<=100]
    
           -p, --pool-size INTEGER RANGE
                  Size of MultiProcessing pool for handling page-by-page operations.  [x>=0]
    
           -O3    Use the aggressive lossy PDF image optimization from OCRmyPDF.
    
           -O2    Use the PDF image optimization from OCRmyPDF.
    
           -O1    Use the lossless PDF image optimization from OCRmyPDF (without performing OCR).
    
           -t, --no-text
                  Disable the generation of text layers. Implied by --ocr.
    
           -v, --verbose
                  Display debug messages.
    
           -o, --overwrite
                  Overwrite destination file.
    
           -w, --preserve-working
                  Preserve the working directory after script termination.
    
           -d, --delete-working
                  Delete any existing files in the working directory prior to writing to it.
    
    EXAMPLES
           Produce `file.pdf` in the current directory:
    
                  dpsprep /wherever/file.djvu
    
           Produce `output.pdf` with reduced image quality and aggressive PDF image optimizations:
    
                  dpsprep --quality=30 -O3 input.djvu output.pdf
    
           Produce an output file using a large pool of workers:
    
                  dpsprep --pool=16 input.djvu
    
           Force bitonal images:
    
                  dpsprep --mode bitonal input.djvu
    
           Produce an output file by disregarding the text layer and running OCRmyPDF instead:
    
                  dpsprep --ocr '{"language": ["rus", "eng"]}' input.djvu
    
           Simply disregard the text layer without OCR:
    
                  dpsprep --no-text input.djvu
    
    v2.5.4-6-g5bd2df0                           2026-05-05                                 DPSPREP(1)
