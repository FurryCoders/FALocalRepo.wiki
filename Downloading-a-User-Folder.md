Here you will find instructions on how to download a user's gallery.

If you haven't [initialised the database](First-Time-Setup), do so now.

With the database ready and the cookies checked, it's time to stat downloading!

## Download a User's Folder

To download a user's gallery, use the `download users` command.

```shell
# substitute $DL_USER with the username you want to download the gallery of
falocalrepo download users -u '$DL_USER' -f gallery
```

```
$ falocalrepo download users -u rukis -f gallery
Downloading: rukis/gallery
1/01 0045117586 Himuro/Haida                                       [#######][#]
1/02 0045060490 Young Grayson                                      [#######][#]
1/03 0044633660 Canals - Kindred: South Cover                      [#######][#]
1/04 0044118863 Riposte                                            [#######][#]
1/05 0043977794 Pucksom Kiss                                       [#######][#]
1/06 0043430565 Buckle Your Swashes                                [#######][#]
1/07 0043321796 Green (SFW)                                        [#######][#]
1/08 0043067984 Tomato Rainbow                                     [#######][#]
1/09 0041957223 Illicit Alliance Booty Bag Swag                    [#######][#]
1/10 0041957162 Fully Loaded                                       [#######][#]
1/11 0041859412 Behind the Scenes of Red Lantern                   [#######][#]
# ...
12/06 0001743772 Arctic Fox hunting                                [#######][#]
Added users      : 1
Added submissions: 534
```

## Downloading Multiple Users and/or Folders

To download multiple users, simply use multiple `-u USER` arguments. To download multiple folders, use
multiple `-f FOLDER` arguments.

```shell
# substitute $DL_USER with the username you want to download the gallery of
falocalrepo download users -u '$DL_USER' -f gallery -f scraps -f journals
```

```
$ falocalrepo download users -u rukis -f gallery -f scraps -f journals
Downloading: rukis/gallery
1/01 0045117586 Himuro/Haida                                       [#######][#]
1/02 0045060490 Young Grayson                                      [#######][#]
1/03 0044633660 Canals - Kindred: South Cover                      [#######][#]
# ...
12/06 0001743772 Arctic Fox hunting                                [#######][#]
Downloading: rukis/scraps
1/01 0043974747 Jolly Roger Wolf Skull Bandanas                    [#######][#]
1/02 0043816340 Bookmarks Clearance                                [#######][#]
1/03 0043105390 'Riposte' WIP                                      [#######][#]
# ...
18/42 0001745792 Liram                                             [#######][#]
Downloading: rukis/journals                                                    
1/01 0010092917 Get in on MENAGERIE 2022 While you Can!            [#######][#]
1/02 0010073183 Menagerie 2022 KS NOW LIVE!                        [#######][#]
1/03 0010072289 Menagerie 2022 KS Launching TOMORROW - Commission  [#######][#]
# ...
1/25 0009680238 Gumroad Art Packs                                  [#######][#]
Added users      : 1
Added submissions: 1392
Added journals   : 25
```