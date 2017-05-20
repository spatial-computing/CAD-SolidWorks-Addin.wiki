Welcome to the CAD-SolidWorks-Addin wiki!

Creating a Solidworks Addin from scratch.
Without the use of Solidworks SDK
* Create C# Library Project
* Configure properties
  * Assembly Information
    * Activate Make Assembly-Com Visible 
[[Images/Make_Com_Visible.png]]
  * Enable Register for COM Interop
[[Images/Register_COM_Interlop.png]]
* Build project
* Register generated DLL using RegASM.exe in .NETFramework folder
[[Images/CMD_Command.png]]
* Change Debug to point Solidworks installation
[[Images/Build_Settings.png]]

