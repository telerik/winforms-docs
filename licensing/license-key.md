---
title: Setting Up Your License Key
page_title: Setting Up Your Telerik UI for WinForms License Key
description: Learn how to download, install, and troubleshoot your Telerik UI for WinForms license key for local machines and Windows CI.
components: ["general"]
slug: license-key
tags: WinForms,components,license,activate,download,key,telerik,
position: 1
---

# Setting Up Your Telerik UI for WinForms License Key

Starting with Q1 2025, Progress® Telerik® UI for WinForms requires a trial or commercial license key for activation. Use the `Telerik.Licensing` NuGet package with a `telerik-license.txt` license key file for the recommended activation path. Use a script key when package-based activation is not possible, for example, because of a plug-in, add-in, or isolated class library constraint. A missing or invalid key causes [license activation errors and warnings]({%slug license-errors-warnings%}), and running applications may display watermarks or banners.

## Choosing the Right Activation Method

For local development on Windows, use the following steps:

1. [Download your license key](#installing-a-license-key-manually) or use an [automatic installation option](#installing-a-license-key-automatically).
1. Ensure that each project you build uses the `Telerik.Licensing` NuGet package.
1. Place `telerik-license.txt` in `%AppData%\Telerik` for the Windows account that builds the project. The automatic options place the file there.
1. Build the project and check the build output for [licensing warnings or errors]({%slug license-errors-warnings%}).

The license file contains your license information. The `Telerik.Licensing` package reads it during the build. For details, see [package-based activation](#activating-nuget-based-telerik-ui-for-winforms-projects).

Projects that reference Telerik assemblies directly can also use the package-based approach. If a project cannot use `Telerik.Licensing`, use the [script-key approach](#installing-a-license-key-in-projects-by-using-telerik-assembly-references-without-nuget-packages). For build pipelines, see [CI/CD license setup]({%slug add-license-to-ci-cd%}).

>note Update your license key whenever you [renew or purchase a new Telerik license](#updating-your-license-key).

## Downloading the License Key

To download a license key for Telerik UI for WinForms, you must have either a developer license or a trial license. If you are new to Telerik UI for WinForms, sign up for a [free trial](https://www.telerik.com/try/ui-for-WinForms) first, and then follow the steps below.

Depending on your development environment and preferences, you can install your license key in either of the following ways:

* [Automatic installation](#installing-a-license-key-automatically): Suitable for local Windows development with Telerik productivity tools such as the Visual Studio extensions and the Progress Control Panel.
* [Manual installation](#installing-a-license-key-manually): Suitable for build servers, locked-down environments, trial users, and teams that prefer to manage files directly.

After you download the license key, prefer the [NuGet-based activation path](#activating-nuget-based-telerik-ui-for-winforms-projects) unless your project explicitly cannot use it.

## Installing a License Key Automatically

To download and install your Telerik license key automatically, use one of the following Telerik tools or workflows. They store the license key in `%AppData%\Telerik` for the current Windows user account and make it available to NuGet-based Telerik UI for WinForms projects that build under that account.

These options include [Telerik UI for WinForms Visual Studio extensions](#installing-a-license-key-with-the-vs-extensions), [Progress Control Panel](#installing-a-license-key-with-the-progress-control-panel), and [Telerik CLI](#installing-a-license-key-with-telerik-cli).

### Installing a License Key with the VS Extensions

To install your license key by using the [Telerik UI for WinForms Visual Studio extensions]({%slug winforms-installation-deployment-and-distribution-visual-studio-extensions%}):

1. Open Visual Studio.
1. Go to **Extensions > Telerik > Licensing > Download Key**.

    ![Visual Studio menu path for downloading a Telerik license key](./images/install-license-key-VS-extensions.png)
1. You might need to enter your Telerik credentials to log in to your [Telerik account](https://www.telerik.com/account/).

The Visual Studio extension automatically downloads the license key file to `%AppData%\Telerik` for the current Windows user account. Projects that use `Telerik.Licensing` can use the file during the build.


### Installing a License Key with the Progress Control Panel

To install your Telerik license key by using the [Progress Control Panel](https://docs.telerik.com/controlpanel/introduction), start the application. It automatically downloads the license key file to `%AppData%\Telerik` for the current Windows user account. Projects that use `Telerik.Licensing` can use the file during the build.

### Installing a License Key with Telerik CLI

Use [Telerik CLI]({%slug telerik-cli%}#get-license-key) when you prefer a command-line workflow or want to download the license key without opening Visual Studio. The `telerik license get-key` command downloads the latest `telerik-license.txt` file to `%AppData%\Telerik` for the current user account.

## Installing a License Key Manually

Use manual installation when you need to control where the license file is stored, prepare a build agent, or work outside the Telerik productivity tools:

1. Go to the [License Keys](https://www.telerik.com/account/your-licenses/license-keys) page in your Telerik account.

1. Select the **Manual Setup** tab in the tabstrip with the installation options.

1. Click the **Set Up License Key** button.

1. Read the instructions in the dialog, then click the **Download License Key** button.

1. Copy the downloaded `telerik-license.txt` license key file to one of the following locations:

	* `%appdata%\Telerik\telerik-license.txt` to make it available for the current Windows user on the local machine.
	* The project root folder, next to the project file.

After you download `telerik-license.txt`, continue with the activation path that matches your project type.

In most cases, that means continuing with the [NuGet-based activation path](#activating-nuget-based-telerik-ui-for-winforms-projects). Use the script-key path only when your project cannot use `Telerik.Licensing`.

## Activating NuGet-Based Telerik UI for WinForms Projects

This is the recommended activation path for Telerik UI for WinForms projects. Use it whenever the project can install the `Telerik.Licensing` NuGet package:

1. Install or restore the `Telerik.Licensing` NuGet package from [NuGet.org](https://www.nuget.org/) in each Telerik UI for WinForms project that you build. It will add the `Telerik.Licensing.Runtime` assembly in your project, which is required to activate the WinForms controls.
1. Copy the [downloaded Telerik license key file](#downloading-the-license-key) `telerik-license.txt` file to one of the following locations:

    * For Windows: `%AppData%\Telerik\telerik-license.txt`
    * For Mac/Linux: `~/.telerik/telerik-license.txt`
    * Alternatively, copy the `telerik-license.txt` license key file to the root folder of your project. Do not commit the file to source control, as this is your personal license key.

1. Build the project.

When you build the project, the `Telerik.Licensing` NuGet package automatically locates the license file and uses it to activate the WinForms controls.

>important Prefer this package-based activation model for new and existing projects whenever possible, including projects that reference Telerik assemblies directly. Use the script-key approach when the project cannot use `Telerik.Licensing`.

>note If your project does not use NuGet packages, use the script-key approach described in [Installing a License Key in Projects by Using Telerik Assembly References (Without NuGet Packages)](#installing-a-license-key-in-projects-by-using-telerik-assembly-references-without-nuget-packages).

## Using a License Key on a Windows Build Server or CI Agent

For Windows continuous integration (CI), continue to use the package-based activation path. One option is to provide a license file to the build account:

1. Store the contents of `telerik-license.txt` as a secure file or pipeline secret.
1. Before the build, create `%AppData%\Telerik` for the build account and write `telerik-license.txt` to that folder. Alternatively, copy the file next to the `.csproj` file.
1. Restore NuGet packages and build the project or solution.

For secure environment variable and secure-file alternatives, see [license setup for CI/CD services]({%slug add-license-to-ci-cd%}).

>important If you use the user-profile location on a self-hosted agent or Windows service, copy `telerik-license.txt` to the `%AppData%` profile of the account that runs the build.

## Installing a License Key in Projects by Using Telerik Assembly References (Without NuGet Packages)

Use this approach when the project cannot use the `Telerik.Licensing` package, for example, because of a hosting or integration constraint. Without the package-based build step, a shared `telerik-license.txt` file in `%AppData%\Telerik` is not enough to activate the project. Each project must compile a script key into the assembly.

Typical examples include certain plug-ins or add-ins and other cases where the standard `Telerik.Licensing` package flow cannot be applied. Direct Telerik assembly references alone do not require a script key if the project can use `Telerik.Licensing`.

If your project cannot use `Telerik.Licensing`, add the license as a code snippet:

1. Go to the [License Keys page](https://www.telerik.com/account/your-licenses/license-keys) in your Telerik account.
1. Click the **View Script Keys** button.
1. In the dropdown menu, select **Progress® Telerik® UI for WinForms**.

    ![View Script Keys option for Progress Telerik UI for WinForms](./images/download-script-key.png)

1. In the Script Key window, copy the C# or VB.NET script license key. The code snippet contains the `EvidenceAttribute` assembly attribute that holds your license information.

    * For C#: Copy the C# code snippet into a new file, for example, `TelerikLicense.cs`.
    * For VB.NET: Copy the VB.NET code snippet into a new file, for example, `TelerikLicense.vb`.

1. Add the `TelerikLicense.cs` or `TelerikLicense.vb` file to each project that must compile the license.

>note If you build several internal projects without NuGet packages, you can keep one `TelerikLicense.cs` or `TelerikLicense.vb` file in a secure internal location and include it in each project as a linked file or as part of your build process. Do not publish that file in a public repository.

The following example shows a `TelerikLicense.cs` file that contains one script key:

```C#
[assembly: global::Telerik.Licensing.EvidenceAttribute("your-WINFORMS-script-key-here")]
```

If you use multiple Telerik products in the same application, such as WPF, Telerik Document Processing, or Telerik Reporting, add script keys for all products that you use.

The following example shows multiple script keys in the same file:

```C#
[assembly: global::Telerik.Licensing.EvidenceAttribute("your-WPF-script-key-here")]
[assembly: global::Telerik.Licensing.EvidenceAttribute("your-Document-Processing-script-key-here")]
[assembly: global::Telerik.Licensing.EvidenceAttribute("your-REPORTING-script-key-here")]
```

>warning Do not publish the license key code snippet in publicly accessible repositories. This is your personal license key.

## Troubleshooting Common License Key Problems

Use the following checks when a project still reports that no license key was found.

### Why does a file in the application directory not work?

For package-based activation, place `telerik-license.txt` in `%AppData%\Telerik` for the build account or next to the `.csproj` file. An installed application or output folder is not the project folder. Copying the file there does not by itself provide the key to the build.

### Why does the build work locally but fail on the build server?

In most cases, the build server runs under a different Windows account. Copy the license file to `%AppData%\Telerik` for that account or place it next to the `.csproj` file in the build workspace, then make sure the build restores the `Telerik.Licensing` package before compiling.

### Why does a shared user-profile license file not work for non-NuGet projects?

Direct Telerik assembly references can use file-based activation when the project also uses `Telerik.Licensing`. Without that package-based build step, a shared `%AppData%\Telerik\telerik-license.txt` file does not replace a script key compiled into the project.

When possible, move those projects to the `Telerik.Licensing` package model instead of maintaining the script-key flow.

### What should you verify first?

Verify the following items before you continue troubleshooting:

* The file name is exactly `telerik-license.txt`.
* The project restores or installs the `Telerik.Licensing` NuGet package when you use file-based activation.
* If you use a file without `TELERIK_LICENSE_PATH`, the file is in `%AppData%\Telerik` for the build account or next to the `.csproj` file.
* If you use a user-profile file, the build server uses the account and profile path where you copied it.
* The `TELERIK_LICENSE` and `TELERIK_LICENSE_PATH` environment variables are not selecting a different key. See the [license-key precedence FAQ]({%slug licensing-faq%}#what-happens-if-both-the-environment-variable-and-the-license-key-file-are-present) and [CI/CD setup]({%slug add-license-to-ci-cd%}).
* You downloaded a new license key after a license renewal or a new purchase.

## Updating Your License Key

Whenever you purchase a new Telerik UI for WinForms license or renew an existing one, always [download a new license key](#downloading-the-license-key), either automatically or manually. The new license key includes information about all previous license purchases. Once you have the new license key, use it to [activate NuGet-based Telerik UI for WinForms projects](#activating-nuget-based-telerik-ui-for-winforms-projects) or to update the script key that your non-NuGet projects compile.

## See Also

* [License Activation Errors and Warnings]({%slug license-errors-warnings%})
* [Adding the License Key to CI Services]({%slug add-license-to-ci-cd%})
* [Frequently Asked Questions about Your Telerik UI for WinForms License Key]({%slug licensing-faq%})
