# Adding or Removing CG Albums

For the purposes of this tutorial, these examples will show how to add a character named Bob to the program.

First, go to [gallery.rpy](https://github.com/shawna-p/mysterious-messenger/blob/master/game/gallery.rpy "gallery.rpy"). Here, you can define two images for Bob's album. The first is the background for the label under the album icon. Under the heading **CGs** you will see several image definitions that look like `cg_label_ja` and `cg_label_common`. If you want a custom label for Bob's album, define an image here e.g.

```renpy
image cg_label_b = "CGs/label_bg_b.png"
```

Next, a little further down, there are image definitions for the album covers such as `ja_album_cover` and `common_album_cover`. In-game these images are 157x138 pixels and are typically a picture of the character. Define an image here for Bob's album e.g.

```renpy
image b_album_cover = "CGs/b_album_cover.png"
```

Then under the heading **Album Declarations** you will see a list of definitions that begin with `default persistent.` and a list of identical definitions without the `persistent.` prefix. In order to make the albums expandable, you need to define one of each for a new album.

To define albums for Bob, add the lines

```renpy
default persistent.b_album = []
```

under the persistent definitions, and then add

```renpy
default b_album = []
```

under the regular definitions. The name of this album should be the ChatCharacters's file_id + "_album", so for Bob it is `b_album`.

Next, in the definition for `all_albums`, add a line for Bob e.g.

```renpy
default all_albums = [  
    [persistent.ju_album, ju_album],
    [persistent.z_album, z_album],
    [persistent.s_album, s_album],
    [persistent.y_album, y_album],
    [persistent.ja_album, ja_album],
    [persistent.v_album, v_album],
    [persistent.u_album, u_album],
    [persistent.r_album, r_album],
    [persistent.common_album, common_album],
    [persistent.b_album, b_album]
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

where `cg_label_b` is the album label background defined earlier, `"Bob"` is the name of the album, `persistent.b_album` is his persistent album, and `b_album_cover` is the cover image for Bob's album.

Bob should now have a working album when you click the Album button from the chat home screen. See [[Showing CGs]] for more information on adding CGs to the album and showing them in-game.
