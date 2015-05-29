
# Wiki


## Help, I don't have `beep`!

Don't worry, you can compile your own version:
(Please take a look at the source code before compiling it).
```bash
wget http://www.johnath.com/beep/beep.c
gcc -o beep beep.c
sudo cp beep /bin
```

## SUID

If you don't want to run beeper as root, you can set SUID for `/bin/beep`. Doing so could be risky in other ways (who knows), but beeping should be easy, right?

```bash
sudo chmod u+s /bin/beep
```