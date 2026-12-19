# Changelog

## 1.1.8

- Update `Microsoft.AspNetCore.OpenApi` to 10.0.16.
- Security: ASP.NET Core 10.0.16 fixes [CVE-2026-136568](https://github.com/advisories/GHSA-rqwp-67g9-2w53), a denial-of-service vulnerability in ASP.NET Core validation. NuGet audits for these projects do not report `Microsoft.Extensions.Validation` because it is not in the resolved package graph. Applications using the ASP.NET Core shared framework must also run on the patched 10.0.16 runtime; updating this library's package dependency alone does not update the host runtime.
