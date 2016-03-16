## GITHUB BUILD

### Dependencies:

```
sudo apt-get install scons libsdl1.2-dev libsdl1.2debian git libgtk2.0-dev build-essential
```

```
git clone https://github.com/HerbFargus/FCE3D.git
```

```
cd FCE3D
```

```
sudo apt-get install liblua5.1
```

```
sudo scons
```

```
sudo scons GTK=1 install
```

### FIX AUDIO

```
export SDL_AUDIODRIVER=driver
```

#### RUN

```
fceux
```

## Raspberry Pi GLES build

https://www.raspberrypi.org/forums/viewtopic.php?f=78&t=39624


## Latest Source Code

### Dependencies:

```
sudo apt-get install scons libsdl1.2-dev libsdl1.2debian subversion libgtk2.0-dev
```

### INSTALL

```
svn checkout svn://svn.code.sf.net/p/fceultra/code/fceu fceultra
```

```
cd fceultra/trunk
```

```
sudo apt-get install liblua5.1
```

```
sudo scons GTK=1 install
```