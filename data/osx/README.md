# Compiling Kitties for macOS
1. Install Brew
You need to have brew installed to compile Kitties for macOS. We will be using it to fetch all the build deps.
2. Install Dependencies
Open your prefered Terminal emulator, and run `brew install meson ninja vala gtk4 libadwaita libsoup json-glib glib glib-networking gdk-pixbuf hicolor-icon-theme adwaita-icon-theme blueprint-compiler dylibbundler`
3. Get Kitties source code
If you haven't done so already, you can run `git clone https://github.com/Micro856/KittiesGtk.git` (if you have git installed) to get newest code from repository, or download source code package from releases.
4. Build Kitties
Open your prefered Terminal emulator and head to the directory containing Kitties source code by running `cd $code`, where you repalce $code with the path to the folder.
Now to build stable executable run:
`meson build -Dprefix=$code/output`
for Devel run:
`meson build -Dprefix=$code/output -Dprofile=devel`
Remember to repalce $code with the path to the folder with source code.
Now go to the build folder by running `cd build` and run `ninja install`
5. Fix dependencies:
## General dependencies
Now run this command to fix dependency linking in the binary, and copy over libraries to the output directory (once again remember to repalce $code):
`dylibbundler -x $code/output/bin/kittiesgtk -d $code/output/lib -p @executable_path/../lib/ -b -od -cd`
Now we need to copy over some files from your homebrew installation:
## glib-networking
Run these commands:
`ls /opt/homebrew/Cellar/glib-networking`
The visible number is the version number,
now run with replacing $ver with the visible version number, and $code with the path to the folder:
`cp -r /opt/homebrew/Cellar/glib-networking/$ver/lib/gio $code/output/lib`
Now fix the dependency linking (once again remember to replace %{code}):
`dylibbundler -x $code/output/lib/gio/modules/libgiognutls.so -d $code/output/lib -p @executable_path/../lib/ -b -cd -of`
## gdk-pixbuf
`ls /opt/homebrew/Cellar/gdk-pixbuf`
The visible number is the version number,
now run with replacing $ver with the visible version number, and $code with the path to the folder:
`cp /opt/homebrew/Cellar/gdk-pixbuf/$ver/bin/gdk-pixbuf-query-loaders $code/output/bin`
And again fix dependencies:
`dylibbundler -x $code/output/bin/gdk-pixbuf-query-loaders  -d $code/output/lib -p @executable_path/../lib/ -b -cd -of`
## Icon themes
Run these commands:
`ls /opt/homebrew/Cellar/hicolor-icon-theme`
The visible number is the version number,
now run with replacing $ver with the visible version number, and $code with the path to the folder:
`cp /opt/homebrew/Cellar/hicolor-icon-theme/$ver/share/icons/hicolor/index.theme $code/output/share/icons/hicolor`

`ls /opt/homebrew/Cellar/adwaita-icon-theme`
The visible number is the version number,
now run with replacing $ver with the visible version number, and $code with the path to the folder:
`cp -r /opt/homebrew/Cellar/adwaita-icon-theme/$ver/share/icons/Adwaita $code/output/share/icons`
6. Install gtk-mac-bundler
Get the code for gtk-mac-builder, you can do it with `git clone https://gitlab.gnome.org/GNOME/gtk-mac-bundler` (if you have git installed). Now open your prefered Terminal emulator and head to the directory containing gtk-mac-builder source code by running `cd $bundler`, where you repalce $bundler with the path to the folder.
7. Build application bundle
Finally you can build the application bundle.
Open your prefered Terminal emulator, and run `gtk-mac-bundler $code/data/osx/Kitties.bundle`, ignore the Library not loaded error, when the command finishes a fresh .app bundle will appear on your Desktop