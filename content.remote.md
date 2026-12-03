<!--
  This file is your story, written in Markdown. Plain paragraphs, headings
  (## Heading), *italics*, **bold**, links and lists work as usual. Photos,
  charts, videos and other media go inside code blocks (three backticks on a
  line, the embed, three backticks on a line). README.md explains every option.
  This note is a hidden comment and never appears on the website.
-->

&nbsp;

Start inputting the writing of the story here.

Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

Curabitur pretium tincidunt lacus. Nulla gravida orci a odio. Nullam varius, turpis et commodo pharetra, est eros bibendum elit, nec luctus magna felis sollicitudin mauris. Integer in mauris eu nibh euismod gravida. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

Curabitur pretium tincidunt lacus. Nulla gravida orci a odio. Nullam varius, turpis et commodo pharetra, est eros bibendum elit, nec luctus magna felis sollicitudin mauris. Integer in mauris eu nibh euismod gravida.

&nbsp;

&nbsp;

**Before/After Template**

```
embed: juxtapose
left: maya-mam-test.jpg
right: maya-mam-test.jpg
left_label: Before
right_label: After
start: 40
caption: Drag the handle to compare. Lorem ipsum dolor sit amet, consectetur adipiscing elit.
credit: Photos by Firstname Lastname
```

&nbsp;

&nbsp;

```
embed: pullquote
cite: Someone you interviewed

A memorable sentence from your reporting, pulled out of the story so it stands on its own.
```

A code block like the one above is how you place a pull quote, photo, chart, video, timeline, map or pop-up in the story. Text before it and after it flows around the media, so write your paragraphs, drop in a code block wherever an embed belongs, and keep writing. The README lists every kind of embed and its options, and the demo story shows them all in action.

&nbsp;

**Adding Maps Template**

```
caption: Example of a Google Map embed
size: large
lock_scroll: true
caption: Scrolling over this map scrolls the page; click the map to zoom and pan it.
<iframe src="https://www.google.com/maps/d/embed?mid=138qwdERnKXEhwrWuROuhVQ9wc9jvRYs&ehbc=2E312F" width="640" height="480"></iframe>
```

&nbsp;

**Embedding image into text template**

```
embed: image
source: maya-mam-test.jpg
alt: A train interior with empty seats
caption: Firstname Lastname, lorem ipsum consultant. A floated picture, with text wrapping around it.
credit: Photo by Firstname Lastname
float: right
size: text
```

Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

Curabitur pretium tincidunt lacus. Nulla gravida orci a odio. Nullam varius, turpis et commodo pharetra, est eros bibendum elit, nec luctus magna felis sollicitudin mauris. Integer in mauris eu nibh euismod gravida. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

Curabitur pretium tincidunt lacus. Nulla gravida orci a odio. Nullam varius, turpis et commodo pharetra, est eros bibendum elit, nec luctus magna felis sollicitudin mauris. Integer in mauris eu nibh euismod gravida.

**Data Chart Template**

```
caption: Lorem ipsum dolor sit amet, consectetur adipiscing elit.
credit: Chart: Datawrapper
size: large
<iframe title="Example chart" aria-label="Interactive chart" id="datawrapper-chart-t4fiQ" src="https://datawrapper.dwcdn.net/t4fiQ/3/" scrolling="no" frameborder="0" style="width: 0; min-width: 100% !important; border: none;" height="400" data-external="1"></iframe><script type="text/javascript">!function(){"use strict";window.addEventListener("message",(function(a){if(void 0!==a.data["datawrapper-height"]){var e=document.querySelectorAll("iframe");for(var t in a.data["datawrapper-height"])for(var r=0;r<e.length;r++)if(e[r].contentWindow===a.source){var i=a.data["datawrapper-height"][t]+"px";e[r].style.height=i}}}))}();</script>
```

&nbsp;

Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, sed quia consequuntur magni dolores eos qui ratione voluptatem sequi nesciunt. Neque porro quisquam est, qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora incidunt ut labore et dolore magnam aliquam quaerat voluptatem.

Ut enim ad minima veniam, quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur? Quis autem vel eum iure reprehenderit qui in ea voluptate velit esse quam nihil molestiae consequatur, vel illum qui dolorem eum fugiat quo voluptas nulla pariatur?

**Scrolly Template**

```
embed: scrolly
position: right

---
background: maya-mam-test.jpg
alt: A train on an elevated track at dusk

**Lorem ipsum dolor sit amet.** Consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Scroll on to change the picture.

---
background: maya-mam-test.jpg

Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. This step uses a short, silent video as its background.

---
background: maya-mam-test.jpg
alt: Passengers boarding a train
position: left

Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. This card sits on the left.

---
background: maya-mam-test.jpg
alt: A station seen from above

Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum. After this last card the picture scrolls away.

```

&nbsp;

**Adding Photos Template**

```
embed: image
source: maya-mam-test.jpg
alt: A silver train on an elevated track at dusk
caption: The first train of the day leaves the yard.
credit: Photo by Jane Doe
```

&nbsp;

Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

Curabitur pretium tincidunt lacus. Nulla gravida orci a odio. Nullam varius, turpis et commodo pharetra, est eros bibendum elit, nec luctus magna felis sollicitudin mauris. Integer in mauris eu nibh euismod gravida. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.&nbsp;

&nbsp;

**Audio Template**

```
embed: audio
source: interview.mp3
title: Jane Doe on the morning of the breakaway
caption: Recorded at Lake Merritt station.
credit: Audio by Jane Doe

```

&nbsp;

```
embed: audio
source: interview.mp3
title: Jane Doe on the morning of the breakaway
caption: Recorded at Lake Merritt station.
credit: Audio by Jane Doe


```

&nbsp;

```
embed: audio
source: interview.mp3
title: Jane Doe on the morning of the breakaway
caption: Recorded at Lake Merritt station.
credit: Audio by Jane Doe


```

&nbsp;

&nbsp;

```
embed: pullquote
cite: Someone you interviewed

A memorable sentence from your reporting, pulled out of the story so it stands on its own.
```

&nbsp;

&nbsp;

Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

Curabitur pretium tincidunt lacus. Nulla gravida orci a odio. Nullam varius, turpis et commodo pharetra, est eros bibendum elit, nec luctus magna felis sollicitudin mauris. Integer in mauris eu nibh euismod gravida.

&nbsp;

&nbsp;

**Adding Embed Codes (Video Example)**

```
size: text
alt: YouTube video from the UC Berkekley School of Journalism
<iframe width="560" height="315" src="<iframe width="560" height="315" src=<iframe width="560" height="315" src="<iframe width="560" height="315" src="https://www.youtube.com/embed/GSrfpltiuts?si=nTg9S25UuP9x1waw" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
```

&nbsp;

Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

Curabitur pretium tincidunt lacus. Nulla gravida orci a odio. Nullam varius, turpis et commodo pharetra, est eros bibendum elit, nec luctus magna felis sollicitudin mauris. Integer in mauris eu nibh euismod gravida. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

Curabitur pretium tincidunt lacus. Nulla gravida orci a odio. Nullam varius, turpis et commodo pharetra, est eros bibendum elit, nec luctus magna felis sollicitudin mauris. Integer in mauris eu nibh euismod gravida.

**Hotspot Template**

```
embed: hotspots
source: maya-mam-test.jpg
alt: A desk seen from above with a laptop, coffee, notebook and tablet
caption: Hover over a marker (or tap it on a phone) for a quick note, then click for more. Made with the hotspots builder.
credit: Photo by Firstname Lastname
numbered: true
legend: true

---
x: 23
y: 36
title: Lorem ipsum coffee
text: Consectetur adipiscing elit, sed do eiusmod tempor.
thumbnail: scrolly/03.jpg
video: breakaway-clip.mp4
poster: scrolly/07.jpg

---
x: 54
y: 53
title: The notebook
text: Ut enim ad minim veniam, quis nostrud exercitation.
audio: breakaway-audio.mp3

---
x: 80
y: 62
title: The tablet
text: Duis aute irure dolor in reprehenderit.

Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum. This pop-up holds plain text, which can include *Markdown* and [links](https://example.com).

```

&nbsp;

&nbsp;

