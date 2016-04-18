---
title: Talk:FAQ
permalink: /Talk:FAQ/
---

just linking?
-------------

Wouldn't it be better to simply link to <http://http://www.phpmyadmin.net/documentation/#faq> instead of having to keep this in sync with the current Documentation.html? [Ibennetch](/User:Ibennetch "wikilink") 16:56, 11 August 2006 (CEST)


Wouldn't it be much more easy just copy the html-output into documantation.html before releasing new version? This page makes it much more easy to contribute. If we do not use this Wiki for documentation than what is this good for? --[Cybot](/User:Cybot "wikilink") 17:05, 11 August 2006 (CEST)

<!-- -->



Good suggestion and point well taken! [Ibennetch](/User:Ibennetch "wikilink") 17:07, 11 August 2006 (CEST)

split up
--------

Won't it be better to split FAQ on separate pages for each major topic (Server/Configuration/...)? [Nijel](/User:Nijel "wikilink") 17:58, 11 August 2006 (CEST)


yes --[Sebastian Mendel](/User:Cybot "wikilink") 19:50, 11 August 2006 (CEST)

Linking to FAQ Items
--------------------

is somewhat difficult now ... redirects doesn't work here, you cannot redirect to '\#', a rewrite like for RFC would be nice ... FAQ 1.16 should be rewritten to FAQ/1\#1.16 now we can place a redirect on FAQ/1 to FAQ/Server which will lead to FAQ/Server\#1.16 ... but this needs also rewriting FAQ headings to:

`== `**`1.16`**` ==`
**`long` `question` `text` `...`**
`answer text ...`

or:

`== `**<span id="#1.16"></span>`1.16` `long` `question` `text`**` ==`
`answer text ...`

another solution would be place every FAQ item on a single page /FAQ/1.16, benefits:

-   you can easy categorize this FAQ articles \[\[/Category:FAQ|Long question text\]\]

any other ideas? --[Sebastian Mendel](/User:Cybot "wikilink") 09:38, 15 August 2006 (CEST)


using /FAQ/1.16 seems as best idea to me -- [Nijel](/User:Nijel "wikilink") 10:40, 15 August 2006 (CEST)

<!-- -->



single article for every FAQ point? --[Sebastian Mendel](/User:Cybot "wikilink") 10:53, 15 August 2006 (CEST)

<!-- -->



yes, at least for linking and we can use categories to list all/per category FAQ -- [Nijel](/User:Nijel "wikilink") 18:13, 15 August 2006 (CEST)

--[Bikkies](/User:Bikkies "wikilink") 14:24, 24 September 2006 (CEST) 22:51 down under
definitely should be able to link easily from any website/mail:to link!
are we making it more user friendly or not???
as to the layout of the pages, I believe a simple a-z category of all FAQ's with one page per topic makes it easier for all.
just my thoughts, after being involved in the game for 25+ years & hearing feedback from many personal/cyber friends.

Transclusion
------------

We could probably save a little work and avoid duplicated effort by using transclusion to include here the contents of the specific FAQ pages. For a transclusion example, see [Help:Sandbox\#Transclusion_Example](/Help:Sandbox#Transclusion_Example "wikilink") and the source. I propose that this page become:

    ==FAQ 1: Server==
    {{:FAQ_1._Server}}
    ==FAQ 2: Configuration==
    {{:FAQ_2._Configuration}}
    ...and so on...

and so on. The look would change slightly; each individual FAQ entry would become a bullet point rather than a part of a numbered list. Any objections or comments? -- [Ibennetch](/User:Ibennetch "wikilink") 17:20, 19 September 2006 (CEST)


"Any objections or comments?" no! "save work?" and change it? yes! --[Sebastian Mendel](/User:Cybot "wikilink") 17:34, 19 September 2006 (CEST)


I also agree! --[Nijel](/User:Nijel "wikilink") 13:02, 20 September 2006 (CEST)

Requests
--------

Which page should one go to if requesting information such as -

What code would you use to mirror your phpMyAdmin settings, etc, as well as your actual PHP & SQL? I am working on the solution at the moment. OS-Debian, using wget to retrieve files for mirroring on another server in case one fails.