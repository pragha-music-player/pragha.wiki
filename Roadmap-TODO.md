# Roadmap to Pragha 1.3.0/1.4.0
1. Depends on GTK+-3 >= 3.2 and glib+-2.28
2. The plugins are completely optional. For example, devices is EXPERIMENTAL! compile only for testing.
3. ...

## TODO to 1.3.0 (1.4.beta)
* Fix gtk deprectation warnings. (Mainly GtkUIManager)
* ...

# Roadmap to Pragha 1.2
## NOTE: Not found great interest, so jump efforts to 1.3.0/1.4.0 with gtk3 and gstreamer1.

## Those are the only current plans.
1. Still depends on GTK+-2 and glib+-2.28 [1]
2. Some reorganization and cleanup of the code. Some progrees here.

## Short term plans. (Updated 20/05/13)
* Porting the rest of preferences PraghaPreferences. [DONE: 20/07/12]
* Objectify pragha-playlist.c? (I would like, but it is unlikely) [DONE]
 - The major impediment is 'cwin->backend' and 'cwin->cdbase'. [20/05/13 - Almost fixed] [DONE: 24/10/13]
* Find alternatives to cwin->cstate->curr_mobj, cplaylist->curr_seq_ref, etc. [20/05/13 - Maybe Fixed][DONE: 24/10/13]
* Objectify PraghaRelatedInfo dialog , and try to update lyrics automatically.
* Complete PraghaSidebar API, to add new tabs.. ie PraghaRelatedInfo ¿?
* Fix regressions introduced on 1.1.2 before releasing any new version: [Added 20/05/13]
 - Stop importing playlists. [DONE: V1.1.2.1 ]
 - No highlighting search found in the playlist.
* ...
* Release Pragha 1.1.3

## Pragha 1.1.2 released.
* Merge branch gobjectivising2. [Done: 17/12/12]
* Change 'cwin' argument for a 'GtkWindow *parent' in all dialogs, and in the functions set/remove_watch_cursor(). The parent can be obtained with gtk_widget_get_toplevel() from any widget, avoiding 'cwin->mainwindow'. [Done: Pragha 1.1.2]
* Wish of a user on the wiki: Select the whole content (i.e. the present number) of the "Track No" and "Year" boxes in the "Edit tags" window after focusing or clicking into them. [Done: Pragha 1.1.2]
* Add a mutext to current tags stuct, to prevent the change while a thread are reading it. This would be many mutex. Any other option? [Added 17/12/12]
 - See branch https://github.com/matiasdelellis/pragha/tree/ThreadSafe
* Release Pragha 1.1.2.

[1] We'll move definitely to GTK+-3 on pragha 1.4. Meanwhile, works perfectly with GTK+-3 (Compile with ./autogen.sh --with-gtk3 & make &), although using some old API. Discussed here: https://github.com/matiasdelellis/pragha/issues/32

## Ideas:
* Exists a branch called devices, which aims to manage the devices as usb mass storage or MTP. Now only mount mass storage and adds the audio CD automatically when is inserted into the device. The plan is analyze the devices and generate a playlist like $home/.cache/pragha/[ID_DEV].pls, and then add it directly. Nothing more for now. Ideas?.
* Generate an API to add panels to the sidebar. For example to add a panel with the lyrcis of current song. Some ideas here: http://git.gnome.org/browse/evince/tree/shell/ev-sidebar.c . Was progress on it but lost all. :(
* etc.. ¿?