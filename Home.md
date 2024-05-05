# Creature Exporter for MasterPlan

An AddIn for Masterplan for those still using it to DM D&D 4th Edition that will export all the creatures in an encounter into json format to allow them to be easily imported into Roll20

# Installation

1. Goto the latest release: https://github.com/draconas1/masterplan-json-export/releases/
2. Download the binary zip file that should be called something like `masterplan-json-export.vX.Y.Z.zip` **(NOT ones marked `Source Code`)**
3. Unzip to Masterplan\Addins **(you only need to unzip the loose files here, no additional directory)**  You may need to create the AddIns directory yourself.

Creature Exporter will now show up under Tools -> Addins when you next start masterplan.

# Masterplan V12
There is currently a bug in Masterplan V12, if you are using V12 you need to also unzip the **loose files** into the main Masterplan root directory as well as Masterplan\Addins

## AddIn doesn't appear in the Menu?
See the Fix at the bottom of this page

# For use with Roll 20
Instructions for use with [[Roll20]]

# For use with Foundry
Instructions for use with [[Foundry]]

# Did it go horribly wrong?
When raising an issue I need:

1. The creature you are exporting that caused it to fail
1. The output you got in the masterplan output dialog (especially if its a stack trace)
1. What you were expecting the imported creature to look like / what's wrong 


## Fixing the addin not appearing in the menu:
Firstly, if you are using Masterplan V12, make sure the **loose files** are in both the root and the AddIns directory.  

Secondly go looking in `Masterplan/Log directory` and have a look at the logs

If you have something like this:
```
An attempt was made to load an assembly from a network location which would have caused the assembly to be sandboxed in previous versions of the .NET Framework. This release of the .NET Framework does not enable CAS policy by default, so this load may be dangerous. If this load is not intended to sandbox the assembly, please enable the loadFromRemoteSources switch. See http://go.microsoft.com/fwlink/?LinkId=155569 for more information.
3/3/2022 10:46:22 AM       at System.Reflection.RuntimeAssembly.nLoadFile(String path, Evidence evidence)
   at System.Reflection.Assembly.LoadFile(String path)
   at Masterplan.Extensibility.ExtensibilityManager.Load(String path)
   at Masterplan.Extensibility.ExtensibilityManager.Load(String path)
   at Masterplan.UI.MainForm..ctor()
3/3/2022 10:46:22 AM    Object reference not set to an instance of an object.
3/3/2022 10:46:22 AM       at Masterplan.UI.MainForm.update_reference()
   at Masterplan.UI.MainForm.UpdateView()
```
Then your .Net framework is unhappy because it has detected that the exporter library came from the internet.

The easiest way to fix this is to enable internet based libraries for Masterplan:

Open `Masterplan.exe.config` in the text editor of your choice (it is in the root Masterplan directory).
Put a new line under `<configuration>` and into that paste:
```
<runtime>
      <loadFromRemoteSources enabled="true"/>
</runtime>
```

So you should have a file that looks like:
```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
   <runtime>
      <loadFromRemoteSources enabled="true"/>
   </runtime>
   ...
   some other stuff
   ...
</configuration>
```
Save and rerun Masterplan, it should now load
