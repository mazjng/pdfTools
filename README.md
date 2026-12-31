# pdfTools
A collection of pdf tools written in Python

## Generating a table of contents
Use the open source [pdf.tocgen](https://github.com/Krasjet/pdf.tocgen) library which can be found at 

Steps are as follows:

1) Pull meta data of headings using

>> pdfxmeta --auto [int: level] --page [int: page] [path: pdf] [string: heading] >> recipe.toml

push the output into a recipe.toml file

2) Read the recipe into pdftocgen via

>> Get-Content recipe.toml | pdftocgen [path: pdf] > toc.txt

Then clean the toc.txt accordingly

3) Create a new pdf with the toc appended

>> Get-Content toc.txt | pdftocio -o [path: output pdf] [path: input pdf]
