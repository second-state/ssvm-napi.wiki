- build
- copy `ssvm.node` into a new directory `ssvm`
- strip shared library
- create tarball
- upload tarball to github release
- command:

```
mkdir ssvm
cp build/Release/ssvm.node ssvm
strip ssvm/ssvm.node
tar zcvf ssvm-linux-x64.tar.gz ssvm
```