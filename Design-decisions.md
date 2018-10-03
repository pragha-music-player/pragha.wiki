One of the most frequent complaints is:

> Pragha not respect gnome 3 design lines.

Pragha is not an official application of Gnome and certainly is not an official application of XFCE or Mate but historically it was developed for use in the Xfce environment. Therefore there are many design decisions that are aimed at better integrate with XFCE. You as user can apply a custom CSS to adapt to their needs, and in the same way packagers can force certain characteristics depending on the desktop environment used.

> Pragha does not use symbolic icons.

This point is more controversial. It was decided to use generic icons, and leave the design problems, to the designers!. As a developer, I just want to show an icon that when clicked, must start the playback. "media-playback-start" sounds good. Do not?. Well, The GNOME developers recommend using "media-playback-start-symbolic". Why?. because the icon may not look good with dark themes.
Ok.. But this is my problem? No!. It's from the designers. They can make the icons look symbolic where they think convenient. You do not believe me? Add the following line to your favorite theme:

`.header-bar {
    -gtk-icon-style: symbolic;
}
/* If you use GTK >= 3.22 */`


`GtkHeaderBar {
    -gtk-icon-style: symbolic;
}
/* If you use GTK < 3.22 */`

In the same way you can force the symbolic icons in the icons of systemtray with this:

`GtkTrayIcon {
    -gtk-icon-style: symbolic;
}`

If you only want to change the style to Pragha you can do it by creating a file `~/.config/pragha/custom.css` with these contents. Or put theme to `/usr/share/pragha/custom/custom.css` if you package Pragha to some distro.
