References:

- [Running FFMPEG with WASM in a Web Worker](https://paul.kinlan.me/running-ffmpeg-with-wasm-in-a-web-worker/)
- [Build instructions](https://github.com/PaulKinlan/ffmpeg.js/tree/wasm#build-instructions)

Build environment:

xubuntu 18.04

Output:
```
  51593 Aug 29 16:44 ffmpeg-mp4.js
5882699 Aug 29 16:44 ffmpeg-mp4.wasm
  53614 Aug 29 16:44 ffmpeg-webm.js
7073132 Aug 29 16:44 ffmpeg-webm.wasm
```

Command history:

```
wget https://s3.amazonaws.com/mozilla-games/emscripten/releases/emsdk-portable.tar.gz
tar xzvf emsdk-portable.tar.gz
cd emsdk-portable
./emsdk update
./emsdk install latest
./emsdk activate latest
source ./emsdk_env.sh
```

```
cd wasm-ffmpeg.js
git submodule init
git submodule update --recursive

make all
```




