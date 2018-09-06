# StarBox: All the stars in a box
## Background
I created a homebrew science fiction setting for Dungeons and Dragons, including approximately a dozen playable alien races, a modular firearms system, and a multi-layer space travel system. My focus with all of this is to create a ["mostly-hard" setting](https://tvtropes.org/pmwiki/pmwiki.php/Main/MohsScaleOfScienceFictionHardness), with real science at real scales and relatively few "liberties".

I believe I have been *for the most part* successful at this, and at insulating my players from the ridiculous amounts of math that I do behind the scenes, but I very quickly tired of doing it all by hand, so I wrote [a shell script](https://github.com/Davarice/starbox/blob/master/spacetime) to manage many aspects for me. Over time I have added more and more features and this shell script now includes a rudimentary orbital mechanics simulator, as well as a crude method for plotting flight paths that avoid flying into stars.

**This is ridiculous.**

So now I am going to start rewriting it in Python. Whether it goes any better remains to be seen.