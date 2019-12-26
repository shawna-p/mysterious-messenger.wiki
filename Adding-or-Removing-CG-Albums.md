# Adding or Removing CG Albums

First, go to [gallery.rpy](https://github.com/shawna-p/mysterious-messenger/blob/master/game/gallery.rpy "gallery.rpy"). Under the heading **Album Declarations** you will see a list of definitions that begin with `default persistent.` and a list of identical definitions without the `persistent.` prefix. In order to make the albums expandable, you need to define one of each for a new album.

For the purposes of this tutorial, these examples will show how to add a character named Bob to the program.

To define albums for Bob, add the lines

```renpy
default persistent.b_album = []
```

under the persistent definitions, and then add

```renpy
default b_album = []
```

under the regular definitions. The name of this album should be Bob's file_id + "_album".

Finally, in the definition for `all_albums`, add a line for Bob e.g.

```renpy
default all_albums = [  
    (persistent.ju_album, ju_album),
    (persistent.z_album, z_album),
    (persistent.s_album, s_album),
    (persistent.y_album, y_album),
    (persistent.ja_album, ja_album),
    (persistent.v_album, v_album),
    (persistent.u_album, u_album),
    (persistent.r_album, r_album),
    (persistent.common_album, common_album),
    (persistent.b_album, b_album)
]
```

This will ensure Bob's album stays up-to-date if you add images to it.

Further down in `gallery.rpy` is the screen `photo_album()`. You can see the other characters' albums added here with statements like

```renpy
use char_album('cg_label_s', '707', persistent.s_album, 's_album_cover')
```

You can add Bob's album in a new hbox beneath these definitions like so

```renpy
hbox:
    use char_album('cg_label_u', 'Unknown', 
                    persistent.u_album, 'u_album_cover')
    use char_album('cg_label_r', 'Ray', 
                    persistent.r_album, 'r_album_cover')
    use char_album('cg_label_common', 'Common', 
                    persistent.common_album, 'common_album_cover')
hbox:
    use char_album('cg_label_b', "Bob",
                    persistent.b_album, 'b_album_cover')
```

where `cg_label_b` is an image defined in [gallery.rpy](https://github.com/shawna-p/mysterious-messenger/blob/master/game/gallery.rpy "gallery.rpy") under the header **CGs** which is the background of the album name, `"Bob"` is the name of the album, `persistent.b_album` is his persistent album, and `b_album_cover` is also defined under the **CGs** header and is the cover image for Bob's album.

Bob should now have a working album when you click the Album button from the chat home screen. See [[Showing CGs]] for more information on adding CGs to the album and showing them in-game.

