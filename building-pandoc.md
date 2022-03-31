# building a local copy of the latest pandoc

The conversion needs a recent pandoc release.  I solved the problem by building pandoc in spack as below.

## Building pandoc

```
  git clone -c feature.manyFiles=true https://github.com/spack/spack.git
  cd spack
  git co releases/v0.17
  cd bin
  ./spack instal pandoc
```

## Using pandoc

  These steps are for using pandoc from spack
```
  source spack/share/spack/setup-env.sh
  spack find pandoc
  spack load pandoc
```

  However, I added a symlink.
```
  cd $HOME/bin
  ln -s /scratch/garren/spack/spack/opt/spack/linux-scientific7-haswell/gcc-4.8.5/pandoc-2.14.0.3-ywxpn5lrrcjjl7uij4ycnuaowabpfnue/bin/pandoc
```
  It is still necessary to call `~/bin/pandoc` explicitly.


