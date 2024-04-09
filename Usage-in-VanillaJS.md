If you don't want to use typescript but still want to use plumejs? no problem it got you covered. You can refer [plumejs-esnext](https://github.com/KiranMantha/plumejs-esnext) and use any of below formats from `dist` folder:

```cmd
plume.es.js   26.11 KiB / gzip: 6.64 KiB
plume.umd.js   12.08 KiB / gzip: 4.85 KiB
plume.iife.js   11.89 KiB / gzip: 4.78 KiB
```

## Consuming PlumeJS with importmap

with the advent of importmaps in HTML, we no longer need package-manager or declaring global window variables to consume PlumeJS. [Here is an example of using PlumeJS with importmaps](https://github.com/KiranMantha/plumejs-importmaps-native-federation/blob/main/apps/host/src/index.html)

The apis are same and consume them as `PlumeJs.Component` / `PlumeJS.Service` etc..(albeit without decorators)

