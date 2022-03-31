# building a local copy of the latest pandoc

The conversion needs a recent pandoc release.  I solved the problem by building pandoc in spack as below.

## Building pandoc

Note that spack v0.17 has pandoc 2.14.0, but a more recent release is needed.

```
git clone -c feature.manyFiles=true https://github.com/spack/spack.git
cd spack
git co releases/v0.17
cd ~/scratch/spack
source spack/share/spack/setup-env.sh
spack info pandoc
spack checksum pandoc
-- add 8 releases
spack edit pandoc
-- add the checksum lines just produced
spack install pandoc@2.17.0.1
builds /scratch/garren/spack/spack/opt/spack/linux-scientific7-haswell/gcc-4.8.5/pandoc-2.17.0.1-nlv7z5q2ttjw633b6mbg4lmpywvc4rfu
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
ln -s /scratch/garren/spack/spack/opt/spack/linux-scientific7-haswell/gcc-4.8.5/pandoc-2.17.0.1-nlv7z5q2ttjw633b6mbg4lmpywvc4rfu/bin/pandoc
```
It is still necessary to call `~/bin/pandoc` explicitly.


