# Getting Started with the Blazor Barcode and QR Code Generator

## Project Overview
This sample demonstrates how to add the Syncfusion [Blazor Barcode Generator](https://www.syncfusion.com/blazor-components/blazor-barcode) components to a Blazor WebAssembly application. The page renders a Code 39 barcode, a QR code, and a Data Matrix code, and lets you export the barcode as an image.

## Features
- Uses the Syncfusion Blazor `SfBarcodeGenerator` component to generate a Code 39 barcode.
- Uses the `SfQRCodeGenerator` component to generate a QR code.
- Uses the `SfDataMatrixGenerator` component to generate a Data Matrix code.
- Customizes the `Height`, `Width`, and `ForeColor` of each generator.
- Displays text below the barcode and QR code through `BarcodeGeneratorDisplayText` and `QRCodeGeneratorDisplayText`.
- Exports the barcode as a JPG image through the `Export` method when the `SfButton` is clicked.
- Registers the Syncfusion services with `AddSyncfusionBlazor` in `Program.cs`.

## Prerequisites
Ensure the following requirements are met before running this project:
- Visual Studio 2022 or Visual Studio Code
- .NET 10 SDK

## Installation

### Clone the Repository
Clone the repository and navigate to the project directory:
```bash
git clone https://github.com/SyncfusionExamples/getting-started-with-blazor-barcode-and-qrcode-generator.git
```
### Run the Application
**Visual Studio 2022**

1. Open the cloned repository folder.
2. Open the project file:

   `GettingStarted.csproj`

3. Restore the NuGet packages by rebuilding the project.
4. Build the project.
5. Run the application using `Ctrl+F5`.
6. Open the application URL displayed by Visual Studio after launch.
7. Verify that the barcode, QR code, and Data Matrix code are displayed.

**Visual Studio Code**

1. Open the cloned repository folder in Visual Studio Code.
2. Open the integrated terminal.
3. Navigate to the project directory:

```bash
cd getting-started-with-blazor-barcode-and-qrcode-generator
```

4. Restore the NuGet packages:

```bash
dotnet restore
```

5. Run the project:

```bash
dotnet run
```

6. Open the local URL displayed in the terminal after the application starts.
7. Verify that the barcode, QR code, and Data Matrix code are displayed.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Official documentation: [Blazor Barcode Generator documentation](https://blazor.syncfusion.com/documentation/barcode/getting-started)
- Online demo: [Blazor Barcode Generator demo](https://blazor.syncfusion.com/demos/barcodes/default-functionalities)

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
