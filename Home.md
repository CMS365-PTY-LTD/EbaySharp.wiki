# Installation

EbaySharp is [available on NuGet](https://www.nuget.org/packages/CMS365.EbaySharp/). Use the package manager
console in Visual Studio to install it:

```pwsh
Install-Package CMS365.EbaySharp
```

# API support

| EbaySharp version | eBay REST API version |
| ----------------- | --------------------- |
| 1.0.X             | Taxonomy API v1.0.1 
|                   | Metadata API v1.7.1   |

EbaySharp currently supports the following Ebay REST APIs:

- Access and Security
  - [Getting the application access token](#access-and-security)
- Using the EbaySharp
  - [Using the EbaySharp](#using-the-EbaySharp)
  - [Taxonomy](#taxonomy)
    - [Get default category tree id](#get-default-category-tree-id)
    - [Get category suggestions](#get-category-suggestions)
    - [Get category tree](#get-category-tree)
  - [Metadata](#metadata)
    - [Get return policies](#get-return-policies)