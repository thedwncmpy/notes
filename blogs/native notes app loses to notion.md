# native ios notes app < notion

[TOC]

---

### tldr

apple first party notes software offers worse performance and feature set compared to competition.

### 1.1 overview

if you have ever fix a printer for anyone, you may have likely been asked “what computer should i get?”. the answer is mac unless you’re shackled to windows. given apple’s hardware reputation. i wondered. does their software have the same polish? i needed a place to organize my thoughts as i navigated my way depths of leetcode hell.

i started using apple notes, “its built in and will sync”. i thought. i, quickly, discovered a performance issue about 25 leetcode questions in (a very real unit of measurement). the note had a simple structure: headers and collapsable section for the rest of the text. with minor effort i was able to get notes to crash on my m5 ipad. on the bright side, the unusable performance is contained to that note. 

does apple know? am i the only one using apple notes? do they care or has the walled garden allowed for software mediocrity? 

determined to find a better solution. i tried notion. copied over the entire note, emulated the structure, and the performance was night and day. 

### 1.2 hypothesis

the apple note had ~50 collapsible sections about ~9000 words (50 kb file). at around the 25 question point the performance decline became noticeably worse. all performance penalties could be avoided if all sections were in their expanded state. this led me to believe that the issue was apple’s rendering of each section. i believe, although invisible, all of the elements were still being rendered. the problem worsened when scrolling causing numerous re-renders, i’d imagine it works similarly to a web page. if you have several animations or  heavy javascript bundles a page may feel unresponsive. i wonder if this is a known bug in some legacy codebase developers are too scared to touch. 

### 1.3 future update

i submitted my feedback to apple. if i get a response or the issue is addressed via an update i will make a note of it. it could be the case where internal metrics tell apple it’s not worth it.

### 1.4 evidence

**apple notes collapsed**


**notion**




**apple notes expanded**
