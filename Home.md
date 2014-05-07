Welcome to the ogs5-trunk wiki!

### Reviving a git-svn clone [(original post)](http://rip747.wordpress.com/2009/06/17/reviving-a-git-svn-clone/)
```
$ mkdir sources
$ cd sources
$ git clone git@github.com:envinf/ogs5-trunk.git
$ git svn init https://svn.ufz.de/svn/ogs/trunk/sources 
$ git config svn.authorsfile ../authors.txt
$ git update-ref refs/remotes/git-svn refs/remotes/origin/master
$ git svn rebase
```

