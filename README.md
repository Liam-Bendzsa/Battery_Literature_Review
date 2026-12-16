README
================
Liam Bendzsa
2026-12-16

## Welcome

The purpose of this repository is to port over my undergraduate thesis
to Git/Github using R Markdown. Now, I have only begun to do this. As of
December 16th 2026, I only have the literature review done. The rest may
not get done, and that’s okay. I did learn how to use Zotero to its
***fullest*** potential by connecting it directly to RStudio to input
citations and references. This is huge for me as
[macdown](https://github.com/paezha/macdown) simply generated the
references based in the citation labels. This was eye-opening because of
how simple it was when I had everything installed and up and running.
The final literature review output can be found under \_book in this
repository. It is in pdf file format.

## Key Installs (for Paezha)

If anyone wants to this themselves, they should install Zotero and an
XPI file called [better
bibTex](https://github.com/retorquere/zotero-better-bibtex/releases/tag/v9.0.81),
then in Zotero go to Tools \> Plugins \> Settings Wheel icon \> Install
from files, and click the XPI file you just installed. Zotero is now
ready. It will generate *citation keys* for every entry automatically.

On the RStudio end you will need the package,
[rbbt](https://github.com/paleolimbot/rbbt). It can be installed like
so:

``` r
remotes::install_github("paleolimbot/rbbt")
library(rbbt)
```

Probably also a good idea to restart RStudio to make sure everything is
refreshed. Then I great tip I found was to go to Tools \> Addins \>
Browse \> Keyboard shortcuts, then filter for Zotero (add citation). I
bound mine to CRTL + K (since links are added manually in markdown). You
are now free to press this button and it immediately takes you to
Zotero’s search interface where you can search for author names and
article titles. Have fun!
