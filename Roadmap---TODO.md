# Roadmap to Pragha 1.2 (draft)

## Those are the only current plans.
1. Still depends on GTK+-2 and glib+-2.28 [1]
2. Some reorganization and cleanup of the code. Some progrees here.

[1] We'll move definitely to GTK+-3 on pragha 1.4. Meanwhile, works perfectly with GTK+-3 (Compile with ./autogen.sh --with-gtk3 & make &), although using some old API. Discussed here: https://github.com/matiasdelellis/pragha/issues/32

## TODO:
* Add a mutext to current tags stuct, to prevent the change while a thread are reading it. This would be many mutex. Any other option?

## Ideas:
* Exists a branch called devices, which aims to manage the devices as usb mass storage or MTP. Now only mount mass storage and adds the audio CD automatically when is inserted into the device. The plan is analyze the devices and generate a playlist like $home/.cache/pragha/[ID_DEV].pls, and then add it directly. Nothing more for now. Ideas?.
* Generate an API to add panels to the sidebar. For example to add a panel with the lyrcis of current song. Some ideas here: http://git.gnome.org/browse/evince/tree/shell/ev-sidebar.c . Was progress on it but lost all. :(
* etc.. ¿?