# m2/

Maven's local repository for the Docker build. Empty in git: CI fills it from
the Actions cache and the deploy syncs it to the VM, so a build only downloads
what changed. Empty also works, Maven then downloads everything.
