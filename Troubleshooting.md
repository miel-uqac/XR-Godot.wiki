## Meta Quest Link

### SteamVR/OpenXR
Run the following in `PowerShell` as **Administrator**

```PowerShell
New-ItemProperty -Path "HKLM:\SOFTWARE\Khronos\OpenXR\1" -Name "ActiveRuntime" -Value "C:\Program Files\Oculus\Support\oculus-runtime\oculus_openxr_64.json" -PropertyType String -Force
```