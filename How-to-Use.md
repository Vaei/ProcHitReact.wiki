# <img align="right" width=128, height=128 src="https://github.com/Vaei/ProcHitReact/blob/main/Resources/Icon128.png">

# Installation

> [!TIP]
> After completing the installation use the [Third Person Template](https://github.com/Vaei/ProcHitReact/wiki/Setup-New-Project) guide for further instructions

## Pre-Compiled Binaries

> [!IMPORTANT]
> This is the easy method for new users but not the recommended method
> <br>These can be installed either to your project or the engine
> <br>These are available for Win64 only

> [!NOTE]
> Only the 2 most recent engine versions are included
> <br>Pre-Compiled binaries may be delayed, for the quickest access to latest release, use `git clone`

Download the version that corresponds to the engine version you are using.

[Download for 5.6](https://drive.google.com/file/d/1R2U-ZQxB5an21CBdlbtHZhU9Ewwp_6WR/view?usp=sharing) or 
[Download for 5.5](https://drive.google.com/file/d/1lkC3irTlJ5MD4phbIQhuniCTd9gJjDK2/view?usp=sharing)

Create a `Plugins` folder in your project directory, or you can create it in your Engine's `Plugins\Marketplace` folder if you would prefer to install to the engine instead. Extract the plugin from the zip file into this folder.

When you load your project, open the Plugins window ( `Edit` ➜ `Plugins` ), and enable `ProcHitReact` then restart the editor.

## Git Clone

> [!IMPORTANT]
> This is the recommended method
> <br>The plugin needs to be added to your project, and not the engine

> [!WARNING]
> Do not download as a zip, or you will not receive content

> [!CAUTION]
> Your project will need to be compiled, so it needs to be a code project

Create a Plugins folder in your project directory if it does not already exist.

Use `git clone https://github.com/Vaei/ProcHitReact.git` and clone it into this `Plugins` folder.

If you want Demo Content then Download Content from [Releases](https://github.com/Vaei/ProcHitReact/releases/tag/release) and unzip to the plugin's Content directory.

Right click your .uproject (not the .uplugin) and `Generate Visual Studio project files`.

If you attempt to open your project it will ask "The following modules are missing or built with a different engine version".

Click "Yes".

If you get the error "ProjectName could not be compiled. Try rebuilding from source manually.", then open your project in your IDE. This typically means double-clicking the .sln if using Visual Studio. Now compile the project from your IDE. If you get a compiler error then you can find out the reason why it could not compile.

Feel free to `@vaei` on [Unreal Source Discord](https://discord.com/invite/unrealsource) in the `#ue5-general` channel for help.

# Next Stages

Check the [Third Person Template](https://github.com/Vaei/ProcHitReact/wiki/Setup-New-Project) guide for further instructions

> [!NOTE]
> You probably want to delete the Demo content from the plugin's Content folder once you're done with it to avoid bloating your project