# Porting Guidelines

### Use http://

Always prefer `http://` over `https://` links.  
This is to not require `LibreSSL` as a hard build dependency for otherwise small programs.

### Use mirrors

The main download sites for software get the most traffic and are often down.  
With that said, make sure you use an official, trusted mirror.

### Do not use git in official ports

If you want to use `git` to get "bleeding edge" updates of your programs -- that's fine.  
However use tarballs for official ports. This is to not require `git` be in the core-system as a depedency.

Can't find a hosted tarball? Have no fear! GitHub can generate you one from any commit hash.

**<sub>Example:**</sub>

```bash
info='an awesome package'
version=6340629c52b16392fe2e0b4522860b832e7fae75
source=http://github.com/foobar/$name/archive/$version.tar.gz
```

### Do not overwrite build functions if unnecessary

If your port doesn't require anything special, don't redundantly define the build functions.

Example:

<sub>**DO:**</sub>

```bash
info='an awesome package'
version=6340629c52b16392fe2e0b4522860b832e7fae75
source=http://github.com/foobar/$name/archive/$version.tar.gz
```

<sub>**DON'T:**</sub>

```bash
info='an awesome package'
version=6340629c52b16392fe2e0b4522860b832e7fae75
source=http://github.com/foobar/$name/archive/$version.tar.gz
prebuild() { bonsai_patch ; }
build() { bonsai_make ; bonsai_make install ; }
postbuild { : ; }
```

### List dependencies

Triple check to make sure you have all of the dependencies listed.  
It's wise to test your port in a new chroot with only `core-system` installed to make sure that it compiles.

### Do not list sub-dependencies

Only list the top-most dependencies of a port.

<sub>**Example: bash**</sub>

`bash` requires both `libedit` and `netbsd-curses`,  
however `netbsd-curses` is required by `libedit`

The tree looks like this:
```
bash 
  └──libedit
        └──netbsd-curses
```
Therefore `bash`'s dependencies should look like:
```
deps=libedit
```

### Shellcheck

Make sure your port clears `shellcheck`, with any SC code ignores explained with sound reasoning.