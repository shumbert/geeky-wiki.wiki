# Bash profile
By default lightdm do not read your bash .profile when opening a new session. Any configuration from .profile (such as adding $HOME/.local/bin/ to $PATH) is not added. Create the file $HOME/.xsessionrc to address this:
```
if [ -r $HOME/.profile ]; then
    . $HOME/.profile
fi
```
