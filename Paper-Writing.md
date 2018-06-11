MSSL papers will be kept as .TeX documents.

## Lyx 

MSSL prefers [Lyx](https://www.lyx.org/Home), a sort of Word for Latex. [Why Lyx](http://minnie.tuhs.org/Seminars/Bond/LyX_Thesis/bondlyxtalk.pdf)?

[Lyx tips](http://pages.cs.wisc.edu/~aanjneya/courses/cs412-s15/lyx_guide/lyx_tips.pdf)

If the default LyX installers for Windows, use the [mirror](http://ftp.ntua.gr/pub/X11/LyX/bin/) they link to.

[Updating Lyx on Ubuntu](https://wiki.lyx.org/LyX/LyXOnUbuntu#toc3)

### Import .tex
To open a .tex file in Lyx, use File -> Import -> Latex(Plain)

### Track Changes
To enable track changes in Lyx, use Document -> Change Tracking -> Track Changes

### Write pdf
the View button will show you a pdf of your document, but it will not save it. To save a pdf you must go file -> export -> pdf().

If you will be using Lyx alot, you may want to add a button to save the pdf to your toolbar. To do that, you must change the stdtoolbars.inc file as described [here](http://blog.liyunchen.com/add-shortcut-for-export-pdfpdflatex-on-lyxs-toolbar/). You may have to [give yourself file permission](https://stackoverflow.com/questions/23251963/how-do-i-change-file-permissions-in-ubuntu) first to edit the document. In Ubuntu this can be done from the command line as:
```{r eval=false} 
sudo chmod -R o+rw /usr/share/lyx2.3pre/ui/stdtoolbars.inc 
```

### To consider:
Overleaf, Sharelatex, Authorea, or GoogleDoc options:

* https://www.overleaf.com/
* https://www.sharelatex.com/
* https://www.sharelatex.com/blog/2017/07/20/sharelatex-joins-overleaf.html
* https://yelkhatib.wordpress.com/2017/01/21/collaborative-latex-editors/
* https://www.authorea.com/
* https://www.authorea.com/users/3/articles/108532-how-is-authorea-different-from-sharelatex-and-overleaf
* https://www.slant.co/topics/8032/~online-latex-editors
* https://www.slant.co/versus/20527/20529/~overleaf_vs_authorea
* https://simplystatistics.org/2016/04/21/writing/
* http://guides.lib.berkeley.edu/write-cite
* https://library.ucr.edu/about/events/web-based-collaborative-authoring-tools-google-docs-sharelatex-authorea-overleaf