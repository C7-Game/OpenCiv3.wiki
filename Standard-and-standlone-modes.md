OpenCiv3 comes in two flavors: the standard mode and the standalone mode.

The standard mode relies on the local installation of the Civilization III for art assets. You may set up the location of the Civilization III either through the project UI when first running it, or by setting up a `CIV3_HOME` environmental variable.

The standalone mode provides custom assets and allows to run the project without relying on external files. If you are using one of the release builds of OpenCiv3, the custom assets will come packaged with it, so you would be able to run the game right away. If you are developing the game, you'll need to download the assets first.

The assets come from the [repository](https://github.com/C7-Game/Assets) that is included in the main repository as a [submodule](https://git-scm.com/book/en/v2/Git-Tools-Submodules). To initialize it and fetch the assets  you need to run the following commands from the main repo root: 

```
git submodule init
git submodule update
```