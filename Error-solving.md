# Common errors

Please make sure you have the appropriate QT version: [https://download.qt.io/archive/qt/5.3/5.3.2/](https://download.qt.io/archive/qt/5.3/5.3.2/)

## OSX
> Project ERROR: Xcode not set up properly. You may need to confirm the license agreement by running /usr/bin/xcodebuild

Try this: `sed -i bak 's/find xcrun/find xcodebuild/' $(find ~/Qt5.3.2/ -name "default_pre.prf"|grep "/mac/")`

Source: [http://stackoverflow.com/questions/33728905/qt-creator-project-error-xcode-not-set-up-properly-you-may-need-to-confirm-t](http://stackoverflow.com/questions/33728905/qt-creator-project-error-xcode-not-set-up-properly-you-may-need-to-confirm-t)

> Project ERROR: Could not resolve SDK path for 'macosx10.8'

Try this:
`sed -i '' 's/10.8//' ~/Qt5.3.2/5.3/clang_64/mkspecs/qdevice.pri`

Source: [http://stackoverflow.com/questions/26320677/error-could-not-resolve-sdk-path-for-macosx10-8](http://stackoverflow.com/questions/26320677/error-could-not-resolve-sdk-path-for-macosx10-8)

> Project ERROR: Unknown module(s) in QT: webkitwidgets webkit

Install the correct QT version (5.3, link at the top of this page)

> r_core development package not found

If you installed radare2 and still encounter this error, could be your `PATH` environment variable is set improperly (doesn't contain `/usr/local/bin`). That can be, for example, due to `Qt Creator.app` being copied over to `/Applications`.
To fix this, append:

> :/usr/local/bin

to the `PATH` variable within the *Build Environment* section in Qt Creator. See the screenshot below should you encounter any problems.

![PATH variable settings](https://d0vine.github.io/images/iaito_settings.png)

## Windows

See [Compiling on Windows](https://github.com/hteso/iaito/wiki/Compiling-on-Windows).