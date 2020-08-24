Our understanding of how to distribute the extension is a work in progress and will, hopefully, be solved by the eventual inclusion of the extension into the Windows store.

Until then, it appears that the extension will need to be [distributed as a Line-of-Business app](https://docs.microsoft.com/en-us/windows/uwp/publish/distribute-lob-apps-to-enterprises) or [a sideloaded LOB app](https://docs.microsoft.com/en-us/windows/application-management/sideload-apps-in-windows-10).

To do this, we're using [ManifoldJS](https://github.com/pwa-builder/ManifoldJS) to do the heavy lifting.

You'll also need to install [nvm](https://github.com/nvm-sh/nvm) to ensure we use the correct version of nodejs.

The steps to get a package are:

1. Clone the repo and `cd` into it e.g. `git clone https://github.com/talis/rl-bookmarking-extension.git && cd rl-bookmarking-extension`
1. `nvm use`
1. `npm install`
1. `$(npm bin)/grunt dist-manifold`
1. `cd dist`, from here you can change the icons in in the `images/` directory and any different text in the `_locales` files if you want to add your own branding.  Also you can change `js/allTenants.js` to either your specific institution's information, or you can download https://talis-public.s3-eu-west-1.amazonaws.com/talis.com/customers.json and rename as `allTenants.js`, or just leave as is, if you're testing (you can add your institution manually in the options screen).
1. `$(npm bin)/manifoldjs -m manifest.json -p edgeextension -f edgeextension -l debug -d <Some directory outside of source root to build extension to>` - it's important that this destination directory is **outside** of the source file tree!  You'll get endless recursion and woe be unto you.  See https://github.com/pwa-builder/ManifoldJS/issues/280
1. `cd <whatever directory was specified above>`
1. You'll have a directory with a name like `MSGExtensionName` - this is because the extension's name is translatable and this is what manifold does with it.
1. Edit MSGExtensionName\edgeextension\manifest\appxmanifest.xml

At this point, it's worth pausing to note that from here the understanding the process, especially as it pertains specific institutions, is far less clear, so the following might change quite a bit as we gain clarity.

11. In MSGExtensionName\edgeextension\manifest\appxmanifest.xml, change the `Identity[Name]` and `Identity[Publisher]` attributes, as well as the `Properties\PublisherDisplayName` value to the appropriate values as supplied by your enterprise Windows app store, or... possibly via ActiveDirectory values?  See: https://github.com/pwa-builder/manifoldjs-edgeextension#validate-appxmanifestxml-and-assets
1. Build the AppX package with `$(npm bin)/manifoldjs -l debug -p edgeextension package .\MSGextensionName\edgeextension\manifest\`
1. If you are able to submit applications to your enterprise Windows store, that *may* be all you need to do.  Otherwise, you'll need to sign the package.
1. If you have a certificate you can sign the request with, use that, otherwise (for testing purposes) you'll need to [use a self-signed certificate](https://docs.microsoft.com/en-us/windows/uwp/packaging/create-certificate-package-signing).
1. You will then need to [export the certificate for signing](https://docs.microsoft.com/en-us/windows/uwp/packaging/create-certificate-package-signing), this will need to be done as an administrator.
1. If you're using a self-signed certificate, you'll need to add it (right mouse click on the cert and install it) as a trusted root certificate.
1. Use SignTool (available in the Windows 10 SDK) to [sign the package](https://docs.microsoft.com/en-us/windows/uwp/packaging/sign-app-package-using-signtool) with the exported certificate, the command will look something like `'C:\Program Files (x86)\Windows Kits\10\App Certification Kit\signtool.exe' sign /fd SHA256 /a /f C:\{Path\to\exported\cert}.pfx /p {certificate password} C:\{Path\to\extension}\MSGextensionName\edgeextension\package\edgeExtension.appx`
1. If the package was successfully signed, you should then be able to install it either by double clicking on the `edgeExtension.appx` icon or selecting open from the right mouse context menu.  That should bring up an installation wizard.
