Follow these steps to configure Excel for the interactive data viewer:

### One Time Installation
The following one-time setup configures your Excel application:
1. [Install the XLWings Library](https://www.xlwings.org/)
2. Clone the github repository to a local drive<BR>
3. After installing the XLWings library, an additional xlwings tab should be available in Excel. Click on this tab and configure the following:<BR>
    <img width="850" height="109" alt="xlwings_config" src="https://github.com/user-attachments/assets/767a0c28-0504-496d-acfa-1f1e35847ad7" />
   -  Interpreter: Full path to your Python executable (include Python.exe at the end)
   -  PYTHONPATH: Path to the src directory of the cloned repository on the local drive
   -  UDF Modules: interactive_data_vierwer_udf
4. Enable **Trust access to the VBA object model** and **VBA Macros**:<BR>
   File ->  Options -> Trust Center -> Trust Center Settings -> Macro Settings:<BR>
   <img width="400" height="165" alt="MacroSettingsExcel" src="https://github.com/user-attachments/assets/2ce45b62-e013-4d52-83d7-16699736bef3" />

       

### Setting up Excel Workbook
The easiest way to create a new interactive data viewer enabled workbook is to copy an existing one. To create one from scratch, do the following:
1. Open a blank workbook in Excel
2. Save as Excel Macro-Enabled Workbook (*.xlsm)
3. Add xlwings as a VBA library: Alt-F11 -> Tools -> References, check xlwings.

