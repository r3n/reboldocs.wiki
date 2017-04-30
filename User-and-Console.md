The relevant source is found in src/os/host-start.r

## Windows

On start up rebol looks for a HOME environment setting.  Windows does not have this, and so it then falls back to look at HOMEPATH.  If you set a HOME environment setting, this will then over rule the HOMEPATH.

In my windows environment I have

    HOME c:\windows\Users\Graham\rebol3

If you then have a REBOL directory inside HOME, then 

    system/user/rebol will be a path eg. c:\windows\Users\Graham\rebol3\REBOL

If you now have a file named %console-skin.reb in your system/user/rebol directory, then that will be used for skinning the console.

### Examples

    >> get-env 'HOME
    == "c:\users\Graham\rebol3"
    
    >> get-env 'HOMEPATH
    == "\Users\Graham"
    
    >> system/user
    == make object! [
        [self: name email home rebol words]
        [
            name: _
            email: _
            home: %/c/users/Graham/rebol3/
            rebol: %/c/users/Graham/rebol3/REBOL/
            words: _
        ]
    ]
    
Read the [proposal](https://gist.github.com/draegtun/f37e0c15afbe1ba1c66527299510a020) and the [initial commit message](https://github.com/metaeducation/ren-c/pull/475) for more information and an example