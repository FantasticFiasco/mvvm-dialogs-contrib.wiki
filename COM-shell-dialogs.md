# COM shell dialogs

These dialogs are an alternative to the default WinForms framework dialogs. They are more contemporary and have a visual style that aligns well with later versions of Windows.

## Usage

The feature is enabled by providing an instance of `ComShellDialogFactory` to `DialogService`.

```csharp
var dialogService = new DialogService(frameworkDialogFactory: new ComShellDialogFactory()
```

## Samples

The repository contains the following samples.

* [Folder browser dialog](https://github.com/FantasticFiasco/mvvm-dialogs-contrib/tree/master/samples/net/ComShellDialogs/ComShellFolderBrowserDialog)
* [Open file dialog](https://github.com/FantasticFiasco/mvvm-dialogs-contrib/tree/master/samples/net/ComShellDialogs/ComShellOpenFileDialog)
* [Save file dialog](https://github.com/FantasticFiasco/mvvm-dialogs-contrib/tree/master/samples/net/ComShellDialogs/ComShellSaveFileDialog)

## Visual comparison

Here is a visual comparison between the default WinForms framework dialogs and the ones used when this feature is enabled.

### Folder browser dialog

#### Default

![Default folder browser dialog](./resources/ComShellDialogs/default-folder-browser-dialog.jpg)

#### COM shell dialog

![COM shell folder browser dialog](./resources/ComShellDialogs/folder-browser-dialog.jpg)

### Open file dialog

#### Default

![Default open file dialog](./resources/ComShellDialogs/default-open-file-dialog.jpg)

#### COM shell dialog

![COM shell open file dialog](./resources/ComShellDialogs/open-file-dialog.jpg)

### Save file dialog

#### Default

![Default save file dialog](./resources/ComShellDialogs/default-save-file-dialog.jpg)

#### COM shell dialog

![COM shell save file dialog](./resources/ComShellDialogs/save-file-dialog.jpg)
