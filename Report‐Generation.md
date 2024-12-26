## Some information on most of the report generating functions available in the module.

A number of functions that have been included in the PSTechReports since it's creation are **information gathering** or **report-generating** functions, which target groups of remote computers and generate CSV/XLSX reports containing details including applications installed, users logged in, bios version/pc details, and more.

All functions **will** create CSV files, and **will attempt** to create XLSX files using the **ImportExcel** Powershell module.

> [!NOTE]
> See the **Report Generation** section for more info on csv/xlsx creation: [https://github.com/albddnbn/PSTechReports/wiki/Report-Generation](https://github.com/albddnbn/PSTechReports/wiki/Report-Generation)

## Get-AssetInformation

Retrieves basic information from computers include:
* Computer make/model
* BIOS Version/Release Date
* Asset Tag value (collected through Dell CCTK or using win32_bios CIM class)
* Serial number
* Any available monitor info (models, serial numbers)

**Examples**:
1. Check asset tag assigned to computer through BIOS (verify it matches inventory records)
2. Check whether monitors are registered as connected to computers (also verify connected monitor info for inventory records)

## Get-ComputerDetails

Collects basic information from remote computers including:
1. Computer make/model
2. Windows Build
3. BIOS Version/Release Date
4. Total RAM available
5. System Uptime
6. Last Boot time
7. Current/active user logged in (via get-process explorer.exe -includeusername)

**Examples**:
1. Checking for occupied computers
2. Verifying scheduled reboots are working correctly on machines (**check system uptime / last boot time**)
3. **Generate CSV/XLSX report** containing Windows Build information to ensure computers are up to organization standard/requirements

## Get-ConnectedPrinters

Outputs csv/xlsx or gridview containing users logged in to target computers as well as a listing of their **connected printers**.

**Examples**:
1. Verify end-user(s) connection (or lack of connection) to a printer
2. Verify groups of computers are automatically 'mapping' printers correctly based on physical or logical network location

## Get-CurrentUser

**This function may seem the same as Get-ComputerDetails...** but it does have a useful twist.

Get-CurrentUser will show the current user logged in to the system(s), as well as whether the **Microsoft Teams** and **Zoom** (videoconferencing) applications are currently being used on the system.

**Examples**:
1. Check for occupied computers
2. Check Teams / Zoom process status - **this can be important when updating the Teams or Zoom applications on the fly in response to issues/complaints from end-user**. Some of the update scripts contained in PSTechReports and elsewhere will force-close these applications before updating.

> [!TIP]
> Closing a running process could interrupt a meeting for the end-user.

## Get-InstalledDotNetVersions

Takes inventory of any Microsoft .NET installations on target system(s) using method found here:

[https://stackoverflow.com/questions/3487265/powershell-script-to-return-versions-of-net-framework-on-a-machine](https://stackoverflow.com/questions/3487265/powershell-script-to-return-versions-of-net-framework-on-a-machine)

**Examples**:
1. Verify existence (or nonexistence) of .NET Framework on computers requiring it as a dependency for software installation.

## Get-InventoryDetails

Creates report from inventory/asset related details of target system(s). Mostly tested with Dell systems.

Items collected include:
1. Computer/BIOS Asset Tag
2. Splits hostname at '-' and extracts the first element.

> [!NOTE]
> Depending on hostname 'scheme' of organization - might output relevant details like location.

3. Computer manufacturer/model
4. Computer serial number
5. Connected monitor info - models and serial numbers - **extracted monitor serial numbers can be a bit hit or miss**.

## Scan-ForApporFilePath

Scans target system(s) for **existence of a file or application** and outputs CSV/XLSX report showing whether the item is present or not present on computers.

**Examples**:
1. Quick software inventories to verify existence of single application.
2. Verify existence of log, configuration, executable, or shortcut files on target system(s).

## Scan-SoftwareInventory

Generate CSV/XLSX Software Inventory of target system(s).

A single CSV is created for **each target system**.

A single XLSX is created overall, with a **worksheet containing the software inventory of each target system**.

Extracts relevant details about each matching application:
1. Windows registry key path
2. Display Name
3. Uninstall String
4. Version
5. Publisher
6. Install Location
7. Product code (if exists)
8. Install date

### Targeted Software Inventory

> [!TIP]
> Get-SoftwareInventory also allows the option for a **Targeted Application Search**. You can provide a comma-separated list of strings when prompted for the ApplicationName parameter.

The function will separate the input by commas, then loop through the provided strings searching for any matching application DisplayNames on each target system.

## Test-ConnectivityQuick

Quickly test connectivity to group of target computer(s).

Outputs to terminal and GridView - no CSV/XLSX report for this one..

Used to quickly test whether groups of remote computers are responsive on the network.

***  
