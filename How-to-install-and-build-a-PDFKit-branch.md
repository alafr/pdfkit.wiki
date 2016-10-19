# How to install and build a PDFKit branch:
1. Install NodeJS from https://nodejs.org/en/download/
2. Open command line (Windows+R) and run the following (replace USERNAME and BRANCHNAME):

        npm install browserify coffeeify brfs https://github.com/USERNAME/pdfkit/tarball/BRANCHNAME
        node_modules\.bin\browserify --standalone PDFDocument --transform coffeeify --extension .coffee node_modules\pdfkit\lib\document.coffee > PdfKit.js

3. If you want to build the normal version of PDFKit you can run instead:

        npm install browserify coffeeify brfs pdfkit
        node_modules\.bin\browserify --standalone PDFDocument --transform coffeeify --extension .coffee node_modules\pdfkit\lib\document.coffee > PdfKit.js

4. Usually the compiled file can be found at C:\Users\user\PdfKit.js