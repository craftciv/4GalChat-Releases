# 4GalChat Windows Client and Releases



This repository contains only the Electron desktop client source archive and the Windows update workflow. It does not contain the web application backend, database, or user data.



The source and update instructions are in `desktop-source.zip`. The GitHub Actions workflow builds the Windows NSIS installer on a Windows runner. Manual runs only test the build; a Git tag starting with `desktop-v` is required to publish a GitHub Release.
