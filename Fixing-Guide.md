This page gives a little more explanation on how to fix common issues in desktop snaps. This is mostly a list of links to the relevant documentation. If there are issues with the documentation, please comment on the fur

## Functionality

- [ ] **Runs without crashing**
  
  When you run the snap from the terminal using `snap run SNAPNAME`. This might show some more error messages. You can try to install the app using the `--devmode` flag. If the app works in that case, then the app doesn't have the correct plugs.
- [ ] **All functionality works**
  
  A common issue is that not all dependencies of the app are bundled in the snap. For example, a bunch of applications require ffmpeg, but don't actually bundle it in the snap. Adding it to `stage-packages` might do the trick.
- [ ] **Works on Wayland**
    
  Many applications simply do not support Wayland. If that is the case, you can force the `desktop-launch` script to fallback to XWaylang by setting the environment variable `DISABLE_WAYLAND: 1`

- [ ] **Is up-to-date**

## Ease of Use

- [ ] **Starts quickly**
- [ ] **Installed Size comparable to regular package**
  
  These two often have similar solutions. Bigger snap tend to start a lot less quickly. An easy solution for GTK 3 applications and games is to [use the gnome-3-28 snapcraft extension](https://snapcraft.io/docs/gnome-3-28-extension). This extension connects the snap to the gnome platform snap which provides libraries for desktop, gpu/OpenGL, GTK and GLib support. Since those libraries are available from the platform snap, you can remove them from the application snap. You do this by removing GTK3 and GLib dependencies from `stage-packages`.

  You can also use [the `cleanup` part]( https://snapcraft-utils-library.readthedocs.io/en/latest/lib/cleanup.html#manually-adding-to-snapcraft-yaml) to reduce the snap size. It automatically removes any files from the snap, if they already exist in one of the content snaps.

   See [Reducing the size of desktop snaps](https://forum.snapcraft.io/t/reducing-the-size-of-desktop-snaps/17280) for more tips.

## Metadata

- [ ] **Title, summary, description and license are correct**
- [ ] **Store Icon is correct**
- [ ] **Website and contact url are correct**

  Title, summary, description, license and store Icons can be specified in the `snapcraft.yaml` file. That is the best place to update them. However, some snaps override this metadata from the snapcraft store website. In that case, one of the publishers will need to update the metadata manually.

  > Note: some desktop applications already specify their metadata in AppStream files (`appdata.xml` or `metainfo.xml`). If that is the case, read [using AppStream metadata in snaps](https://snapcraft.io/docs/using-external-metadata#heading--appstream) on how you can get Snapcraft to get the Metadata from AppStream files. This method is preferred because then publishers only need to update the metadata once for all the packaging methods.


- [ ] **Has screenshots**

  Screenshots can only be updated in the snapcraft store website, so you will need to contact the publishers to do that for you.

## Look and Feel

- [ ] **Has a working desktop launcher with Icon**

  See [Desktop files for menu integration](https://snapcraft.io/docs/desktop-menu-icon-support) for more information on how to create desktop launchers and icons.

- [ ] **Uses system themes**

  Often, the easiest way to fix this is to get the snap to [use the gnome-3-28 snapcraft extension](https://snapcraft.io/docs/gnome-3-28-extension). However, if the application uses Qt, see [Qt5 App Support](https://forum.snapcraft.io/t/desktop-app-support-qt5/11703). If the application uses GTK+2, see [GTK+2 applications](https://snapcraft.io/docs/gtk2-applications).