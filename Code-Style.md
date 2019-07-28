# Style

### Use POSIX shell

I hoped this one would go without saying, but do not use "[bashisms](https://en.wiktionary.org/wiki/bashism)".

### Shellcheck

Every pull request must pass shellcheck to be accepted.

### Comments

Comment heavily. Our makefile strips comments from the executable so there is no excuse for being "lean".

For functions that aren't immediately obvious, use this heading format:

```bash
# downloads url and extracts to $work/$pkg
# params: none
# assumes: $name $version $source $pkgid $pkgfile in environment
get() {
...
}
```

### Safety

Any time a change to a user's folder or file is made, 
make sure that the variable is set.

<sub>**Example:**</sub>
```bash
rm -r "${dir:?}"
```

Here, `$dir` will expand to `?` if unset -- rendering the `rm` non-functional.

I have to state: **do not underestimate the importance of this**.

Imagine what what happen if both of these variables were unset here:  
`rm -rf "$bonsaihome"/"$tmp"`

### Clean up after yourself

Every function should `unset` any variable and `unset -f` any function it creates.

### If you can, prevent variables from being created (within reason)

Take this simple function for example:

```bash
# remove leading/trailing whitespace
trim() {
    set -- "${1#${1%%[! ]*}}"
    set -- "${1%${_##*[! ]}}"
    printf '%s\n' "$1"
}
```

Here, manipulating the `$1` variable in the argument array eliminates  
the need for us to create a variable and then unset it.

### Try to stay within 80 character line widths

This makes reading your code on a terminal much easier and is the standard convention.

For a line that shows this in vim use: `:set colorcolumn=80`

### Squash single-line ifs

Squash if statements if they can fit on one line, within the 80 char limit.

<sub>**DO:**</sub>
```bash
[ -f "$file" ] && echo 'File exists!'
```
<sub>**DON'T:**</sub>
```bash
if [ -f "$file" ] ; then
    echo 'File exists!'
fi
```

### Use single-quotes whenever possible

If you are not using a variable or subshell use single `'` quotes.  
This guarantees whatever it is will be interpreted as only a string and not any possible special characters.  
*Always* use this for URLs.

<sub>**DO:**</sub>
```bash
var='/bin/sh certainly^ won`t # hav$ a pr@blem (here)&'
```
<sub>**DON'T:**</sub>
```bash
var="/bin/sh certainly^ won`t hav$ a pr@blem (here)&"
# oh yes, it will --^
```