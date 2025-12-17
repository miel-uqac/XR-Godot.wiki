## Meta Quest Link
### Error OVR88948175
1. Fully uninstall **Meta Horizon**, **Meta Quest Link** or **Oculus**. (Remove everything at `%AppData%\Oculus`, `%LocalAppData%\Oculus`, `%LocalAppData%\Meta`)
1. Re-install Meta Quest Link

### SteamVR/OpenXR
Run the following in `PowerShell` as **Administrator**

```PowerShell
New-ItemProperty -Path "HKLM:\SOFTWARE\Khronos\OpenXR\1" -Name "ActiveRuntime" -Value "C:\Program Files\Oculus\Support\oculus-runtime\oculus_openxr_64.json" -PropertyType String -Force
```