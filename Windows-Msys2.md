# MSys2 Environment

https://www.msys2.org/

> pacman -Syu
>
> pacman -Su

## MSys2 Packages


https://www.msys2.org/docs/package-management

## Packages need for development

```
> pacman -S tar make openssh git 
> pacman -S mingw-w64-x86_64-toolchain 
> pacman -S mingw-w64-x86_64-indent
> pacman -S mingw-w64-x86_64-arm-none-eabi-toolchain
> pacman -S mingw-w64-x86_64-python3 mingw-w64-x86_64-python3-yaml
```

## Documentation

```
> pacman -S mingw-w64-x86_64-perl mingw-w64-x86_64-imagemagick mingw-w64-x86_64-graphviz
> pacman -S mingw-w64-x86_64-python3-sphinx  mingw-w64-x86_64-python3-sphinx_rtd_theme
> pacman -S mingw-w64-x86_64-python3-pip
> python3 -m pip install fspath
```

## Nice to have

```
> pacman -S mingw-w64-x86_64-python3-pyserial mingw-w64-x86_64-python3-crcmod
> pacman -S vim

```