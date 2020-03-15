This page gives a little more explanation on how to test snaps and what to look for.
## Functionality

- [ ] **Runs without crashing**
  
  When you create a bug report it's useful to run the snap from the terminal using `snap run SNAPNAME`. This might show some error messages.
- [ ] **All functionality works**
  
  Often, users complain about broken functionality in the software store. Make sure to check any complaints you see there. It's also useful to check the bugtracker for the application, to see if users are reporting snap-specific problems.
- [ ] **Works on Wayland**
  
  On Ubuntu desktop, you can switch to Wayland at the login screen. Click the gear and choose "Ubuntu on Wayland".
- [ ] **Is up-to-date**


## Ease of Use

- [ ] **Starts quickly**
- [ ] **Installed Size comparable to regular package**
  
  Please include the size difference in your test report. You can see the size of an apt package using `snap info SNAPNAME`. This is the _installed_ size of the snap. When you download `.deb` packages or installers, they are often compressed and the installed size is larger than the size of the package.

  - You can see the installed size of a package from the Ubuntu/Debian archive using `apt show NAME | grep Installed-Size`.
  - You can see the installed size of a `.deb` package you download by running `apt show ./FILE-NAME.deb | grep Installed-Size` in the directory where the downloaded package is.

## Metadata

- [ ] **Title, summary, description and license are correct**
- [ ] **Website and contact url are correct**
- [ ] **Has screenshots**
- [ ] **Store Icon is correct**

## Look and Feel

- [ ] **Has a working desktop launcher with Icon**
- [ ] **Uses system themes**

  (not applicable to most games)
  
  - Also check if the open/save file dialog correctly shows links to your favorite folders and Documents/Images/..
  - Check if the mouse pointer doesn't become pixelated when you hover over the application window.