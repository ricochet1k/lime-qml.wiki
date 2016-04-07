1. Download and install MSYS2 following the instructions here: http://msys2.github.io/ You MUST update MSYS2 following the instructions on that web page. At the time of this writing, this involves running `update-core` closing the window, and then running `pacman -Su`

2. Open a mingw32 shell. This can be done with either the start menu entry named "MinGW-w64 Win32 Shell", or the mingw32_shell.bat file wherever you installed MSYS2.

3. You should see a shell looking something like this:

    ```
    IEUser@IE9Win7 MINGW32 ~
    $
    ```

4. Install necessary packages. This uses some fun bash magic: `prefix-{a,b,c}-suffix` turns into `prefix-a-suffix prefix-b-suffix prefix-c-suffix`  
NOTE: Qt5 is **huge**. Running this command might take a few minutes and approximately 4 GB.  
NOTE: Right now there is something wrong with the oniguruma package download.
    ```
    pacman -Sy --noconfirm  git unzip wget mingw-w64-i686-{gcc,python3,oniguruma,pkg-config,qt5}
    ```

5. Download Go 1.5.3. Go 1.6 does not yet work with go-qml, and the build that comes with MSYS2 is broken. So lets just download it manually!

    ```
    wget https://storage.googleapis.com/golang/go1.5.3.windows-386.zip
    unzip -xq go1.5.3.windows-386.zip
    cp -r go gobootstrap
    mkdir gopath
    ```

6. Put these lines at the end of `~/.bash_profile`. You can run `cygpath -aw ~/.bash_profile` to get the full windows path of this file to use in your favorite text editor, or use `vim` if you are cool.

    ```
    export GO_BOOTSTRAP=$HOME/gobootstrap
    export GOROOT=$HOME/go
    export GOPATH=$HOME/gopath
    
    export PATH="$GOPATH/bin:$GOROOT/bin:$PATH"
    ```

7. Run this command to load the new environment variables. Alternatively, you could close and reopen the mingw32 shell.

    ```
    source ~/.bash_profile
    ```

8. You should now be able to run `go version` and get `go version go1.5.3 windows/386`. If you do not see this, something went wrong.

9. At this point you should be able to follow the instructions listed in https://github.com/limetext/lime/wiki/Building#get-the-backend

# Fixing build problems
There are several problems that crop up when running this, and the solutions below should get you up and running. They should be fixed permanently in their relevant packages. This is something great for you to do.

#### When installing the backend, if you get this:
```
# github.com/limetext/gopy/lib
src\github.com\limetext\gopy\lib\utils.c: In function 'cinit':
src\github.com\limetext\gopy\lib\utils.c:503:11: error: 'sigaltstack' undeclared (first use in this function)
     stub(&sigaltstack);
           ^
src\github.com\limetext\gopy\lib\utils.c:503:11: note: each undeclared identifier is reported only once for each function it appears in
src\github.com\limetext\gopy\lib\utils.c:504:11: error: 'signal' undeclared (first use in this function)
     stub(&signal);
           ^
src\github.com\limetext\gopy\lib\utils.c:505:11: error: 'sigaction' undeclared (first use in this function)
     stub(&sigaction);
           ^
```
Open up `$GOPATH/src/github.com/limetext/gopy/lib/utils.c` and down at the bottom, comment out the three stub lines it is complaining about. Run the install command again and it should work.

#### Multiple definition of 'some symbol'
I'm not sure why there are multiple symbols popping up everywhere, but the fix is to build the relevant package like this:
```
go build -v -i -ldflags "-extldflags '-Wl,--allow-multiple-definition'"
```
So with lime-qml you would `cd $GOPATH/src/github.com/limetext/lime-qml/main` and then run that command.


#### PYTHONHOME
When running lime-qml with `./main.exe` you might get this:
```
Could not find platform independent libraries <prefix>
Could not find platform dependent libraries <exec_prefix>
Consider setting $PYTHONHOME to <prefix>[:<exec_prefix>]
Fatal Python error: Py_Initialize: unable to load the file system codec
ImportError: No module named 'encodings'

Current thread 0x00000ebc (most recent call first):

This application has requested the Runtime to terminate it in an unusual way.
Please contact the application's support team for more information.
```
There is something wrong with Msys2's python configuration, it doesn't have its prefix set right. This is probably just a configure flag in the PKGBUILD file, but I haven't looked into it yet.

As the error message suggests, a simple fix is to run with PYTHONHOME set: `PYTHONHOME=/mingw32 ./main.exe`