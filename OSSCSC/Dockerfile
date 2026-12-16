# RST-8968: upgrade to patched Windows Server 2025 container base image (CVE-2026-105519 - Microsoft has not republished a patched ltsc2019 image)
# RST-cve-2026-142748: force rebuild to pull patched mcr.microsoft.com/dotnet/framework/aspnet:4.8-windowsservercore-ltsc2019 base image (fixes .NET Framework RCE, CVSS 9.8)
#Depending on the operating system of the host machines(s) that will build or run the containers, the image specified in the FROM statement may need to be changed.
#For more information, please see https://aka.ms/containercompat 

FROM mcr.microsoft.com/dotnet/framework/aspnet:4.8.1-windowsservercore-ltsc2025
ARG source
WORKDIR /inetpub/wwwroot

COPY ${source:-PublishedWebSite/_PublishedWebsites/OSSCSC} .
