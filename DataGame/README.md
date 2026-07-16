Place your Addressables build output here.

Expected layout (matches Unity's "Build Path" for Remote):

  DataGame/
    Android/
      catalog_2024.01.01.00.00.01.hash
      catalog_2024.01.01.00.00.01.json
      defaultlocalgroup_assets_all.bundle
      ...
    iOS/
      ...
    StandaloneWindows64/
      ...
    settings.json
    AddressablesLink.xml

These files are served as-is by GitHub Pages at:
  https://<user>.github.io/<repo>/DataGame/<file>

Configure Unity Addressables Profile:
  RemoteLoadPath: https://<user>.github.io/<repo>/DataGame/[BuildTarget]