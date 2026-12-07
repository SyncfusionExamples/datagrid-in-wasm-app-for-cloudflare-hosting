# Deploy Syncfusion Blazor WASM Application to Cloudflare

## Overview

This repository demonstrates a Syncfusion Blazor WebAssembly (WASM) application configured for deployment to Cloudflare Pages. The sample is organized around a Blazor WebAssembly project and includes deployment workflow assets that help publish the application to Cloudflare-hosted infrastructure. The repository is intended as a reference for developers who want to host a Syncfusion Blazor application, including [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) functionality, in a Cloudflare Pages environment while using a GitHub-based deployment workflow.

## Key Features

- Demonstrates a Syncfusion Blazor WebAssembly application configured for Cloudflare Pages hosting.
- Includes GitHub workflow configuration located under `.github/workflows`.
- Provides a deployment-ready repository structure for publishing a Blazor WASM application.
- Contains a Syncfusion Blazor application associated with a DataGrid hosting scenario as indicated by the repository name.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## Run with Visual Studio

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`Cloudflare.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `Cloudflare.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For official Syncfusion Blazor DataGrid documentation, see: https://help.syncfusion.com/grid-sdk/blazor/data-grid/getting-started

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
