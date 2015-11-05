Frequently Answered Questions
=============================

**Pragha does not play certain audio file.**

Pragha adds new audio formats on a par with taglib.
If compiled with taglib = 1.4, pragha support ogg, flac, mpeg, wav and all variants. If taglib = 1.6 add support to asf, wma and m4a. If taglib >= 1.7 also support ape files.
Then you need to install the gstreamer codecs needed to play them. In general installing gstreamer-plugins-bad and gstreamer-plugins-ugly you can play all files.

**Pragha not respect gnome 3 design lines.**

Pragha is not an official application of gnome and certainly is not an official application of Xfce or Mate but historically it was developed for use in the Xfce environment. Therefore there are many design decisions that are aimed at better integrate with Xfce.
You as user can apply a custom CSS to adapt to their needs, and in the same way packagers can force certain characteristics depending on the desktop environment used.