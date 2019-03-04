Git Setup

* Fork _OpenViX/enigma2_ in Github
* Now you have a new repository on your account called _yourusername/enigma2_
* Clone that to your development machine
* Set _OpenViX/enigma2_ as a remote on your local clone

Now you're ready to start making some changes
* Create a feature branch based on _Dev_
* Never commit any changes to the _Dev_ branch on your local clone

To keep your fork's Dev branch in sync with _OpenViX/enigma2/Dev_
```
git pull --rebase upstream Dev
```

**Always use `--rebase` to avoid merge commits appearing in the history**
