The installation requires first running an installer and then setting some values in the the DentalSystem Control Panel.

### Installer

Download and run the installer (ExpressToolsSetup.msi). By default, the installation will be into the directory "c:\3Shape Configuration\DentalSystem\Dental System Control Panel" (assuming your DentalSystem is installed on the "c:\" drive, otherwise replace the drive name). 

If you are a developer and have a C# development environment such as Visual Studio, you can also build everything yourself from the files in this repository.

### DentalSystem Control Panel

1. Open the DentalSystem Control Panel. In the section "DentalManager", click on "3rd party applications". On the page, click "Add". 

2. Fill in the details for this plugin:

    **ID**: This is assigned by DentalSystem. Leave unchanged.

    **Name**: Set to "Express" or anything else you prefer.

    **Tooltip**: Set to "Link to FC Express" or anything else you prefer.

    **Application type**: Choose "Executable file"

    **Executable file name**: Click "Browse", then select the ExpressDentalManagerPlugin.exe file in the directory you chose to install in (by default, "c:\3Shape Configuration\DentalSystem\Dental System Control Panel").

    **Executable parameter**: Choose "Order folder"

    **Icon**: You can download the icon [FCExpressLogo.png](https://github.com/the-toothfairy/ExpressTools/blob/master/FCExpressLogo.png). Then follow the instructions on the ControlPanel page and browse to the download location. You can also choose another icon. Note: You must choose some icon for the plugin to show in DentalManager. 

3. Save and exit Control Panel.

 