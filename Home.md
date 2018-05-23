Welcome to the SegbotSTEP Mark3 Wiki

[git & VSC](https://code.visualstudio.com/docs/editor/versioncontrol)
[git documents](https://git-scm.com/doc)

# Config GIT on MAC
## Set up editor as VSC
``$ git config --global core.editor "/Applications/Visual\ Studio\ Code.app/Contents/Resources/app/bin/code"``
## Check config 
``$ git config --list``
``filter.lfs.process=git-lfs filter-process``
``filter.lfs.required=true``
``filter.lfs.clean=git-lfs clean -- %f``
``filter.lfs.smudge=git-lfs smudge -- %f``
``user.name=va3wam``
``user.email=va3wam@gmail.com``
``core.editor=/Applications/Visual\ Studio\ Code.app/Contents/Resources/app/bin/code``