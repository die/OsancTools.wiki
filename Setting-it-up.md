## Downloading OsancTools
You can get the program from [here](https://github.com/die/OsancTools/releases)
## Installing optional programs
This program relies on two **optional** programs:
* [Latest JDK](https://download.oracle.com/java/19/latest/jdk-19_windows-x64_bin.exe)
    > If you get `This application requires a Java Runtime Environment` when running the executable, and you don't want to download 130 mb for the Bundled Version, get this.
* [Tor Browser](https://www.torproject.org/download/)
    > If you want to make sure you can't get IP banned (extremely unlikely, but Realmeye has not made a statement about this so it is better to be safe than sorry) then have this downloaded. If the button to connect does not show up, keep opening the program. Once connected, it will automatically connect on launch. You don't need to do anything besides have it connected.

## Obtaining your token 
1. Head over to [the WebApp](https://osanc.net/)
2. Inspect the webpage and click on **Console**
    * [Google Chrome](https://developer.chrome.com/docs/devtools/open/)
    * [Firefox](https://firefox-source-docs.mozilla.org/devtools-user/page_inspector/how_to/open_the_inspector/index.html)
    * [Microsoft Edge](https://learn.microsoft.com/en-us/microsoft-edge/devtools-guide-chromium/overview)
3. Type in the following command `localStorage.getItem('at')`
4. Copy the string without the single quotation marks

An illustration is shown below:

![token](https://user-images.githubusercontent.com/58831335/199703419-4092239a-a1d6-4099-aca2-fa7f78db6f3e.png)

> Do **NOT** share your token, it has a hidden text field for a reason!

## Setting your token
1. Open OsancTools and head to the **Options** tab
2. Paste the token in the field below **WebApp Token**
3. Click **Set Token** and click **Yes** to confirm

> Important: your token is not hidden during this process.