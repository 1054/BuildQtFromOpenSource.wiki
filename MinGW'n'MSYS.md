Recommended (for Win x86-32):

MSYS2 -- http://sourceforge.net/projects/msys2/files/Base/i686/


Backup (please ignore):

    Cygwin    -- https://cygwin.com/
    MinGW     -- http://sourceforge.net/projects/mingw/
    MSYS      -- http://sourceforge.net/projects/msys/
    MinGW-W64 -- http://sourceforge.net/projects/mingw-w64/
    MSYS2     -- http://sourceforge.net/projects/msys2/
    XMING     -- http://sourceforge.net/projects/xming/
    XPORTMGW  -- https://sites.google.com/site/xportmingw/


Installation, e.g. under Win32: 

    MSYS2 -- C:/Software/msys/


Begin with msys shell, 

    C:/Software/msys/msys2_shell.bat


Do some archlinux, in the msys shell, on win32 PC, 

    pacman -S vim tar wget make gcc mingw-w64-i686-gcc mingw-w64-i686-termcap mingw-w64-i686-ncurses mingw-w64-i686-poppler mingw-w64-i686-tcl mingw-w64-i686-headers-git


OK, the building environment is done. 