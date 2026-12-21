## PortableShop - MAUI
### ReleaseNotes 2.3.0

#### Summary
Working MAUI application.

#### What's new
* Switched to YAML for building and releasing on Azure DevOps.
* Targeted .NET 11.0.

#### Fixed
* Restored background-image in About.
* Improved application-icon.

#### Known issues
* **Android-installation** does not succeed with published APK from Visual Studio. 
* Discrepancy between **launching** and **publishing**. See issue: [MAUI debugging blocked](https://developercommunity.visualstudio.com/t/project/11168911).
* Note how to solve **building-problems** as described in RCS.PortableShop.csproj.
* No splash screen on Windows.
* Some unsatisfactory theme-colours.