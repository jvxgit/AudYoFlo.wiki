The AudYoFlo system can be built also for Webassembly to run in a webbrowser. This requires the Emspcripten SDk to be installed at first:

# Installation of the EMSDK

For the installation, you need to obtain the SDk from here:

```
https://github.com/emscripten-core/emsdk.git
```

At first, we need to populate an SDK folder,

![grafik](https://user-images.githubusercontent.com/90890203/216995026-4a0ced40-90a0-4921-9dcf-f31909a33067.png)

git clone https://github.com/emscripten-core/emsdk.git

Then, we can check if the emsdk is ready to be used:

![grafik](https://user-images.githubusercontent.com/90890203/216995782-14804e4d-e97d-4bdc-b72c-70ec16218fbd.png)

Finally, we try to run an update of emsdk and finally end up with a gut pull:

![grafik](https://user-images.githubusercontent.com/90890203/216996375-63beb354-eb25-4284-82d5-984757c8ae90.png)

Now, we install and activate the emsdk tools by 

```
emsdk install latest
emsdk activate latest
```






