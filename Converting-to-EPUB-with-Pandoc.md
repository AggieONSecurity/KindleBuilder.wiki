# General Syntax

```
pandoc -f markdown_github --epub-metadata=FILE.txt -o "/Path/TO/FILE.epub" file1.md file2.md file3.md
```
One of my personal favorite options of Pandoc is the ability to take these Github markdown (.md) documents and turn them into a ebook. Let's break down the above code:

* `pandoc` calls on the main appplication executable to perform the task (Pandoc)
* `-f` indicated we want to denote the input format
* `markdown_github` is the specific input format
* `--epub-metadata=FILE.txt` this option allows us to designate a predefined metadata file that we need for the ebook
* `-o` indicates the next string is the filename and location of where we want to output our ebook
* `"/Path/TO/FILE.epub"` is the location of the output directory and filename
* `file.md` are all of the markdown documents we want to combine.  Make sure these are in the sequential order you desire