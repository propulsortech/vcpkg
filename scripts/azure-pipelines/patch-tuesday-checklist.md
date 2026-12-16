## First time machine setup:
* On your Dev machine:
      * [ ] Install Azure PowerShell: https://docs.microsoft.com/en-us/powershell/azure/install-az-ps
      * [ ] Install WSLC
      * [ ] A blank Windows Server 2025 VM
            * [ ] Big ~2T disk
            * [ ] (Optional) Uninstall Windows Defender
            * [ ] Nested Virtualization turned on Set‑VMProcessor -ExposeVirtualizationExtensions $true
            * [ ] Enable the WSL optional features without installing WSL yet: run `Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux,VirtualMachinePlatform` in PowerShell as Administrator, then restart the VM before taking the checkpoint.
            * [ ] On Billy's machine he had to do `Disable-NetAdapterLso -Name 'Ethernet'` but this may be a hardware issue on his machine
            * [ ] (Optional) Disable "Display Shutdown Event Tracker"
            * [ ] (Optional) Disable the mode that locks down the browser
            * [ ] (Optional) Change screen resolution to something reasonable
            * [ ] A checkpoint made with this blank state
      * [ ] Have a small .vhdx "vcpkg-setup.vhdx" formatted NTFS
      * [ ] (Optional) A large ~2T .vhdx "vcpkg-work.vhdx", formatted ReFS
* On your SAW:
      * [ ] Install Azure PowerShell; the procedure for SAWs changes every 10 minutes but as of this writing, `Save-Module -Name Az -Path C:\Users\<your name>\SAWPSModulePath -Force`

## Each Patch Tuesday:
* [ ] Optional: Checkpoint your current Windows Server VM so you can revert if you change your mind
      * If you are using a vcpkg-work disk, you may wish to detach it first to exclude it from checkpointing
* [ ] Reset your Windows Server 2025 VM to a blank snapshot, and run Windows Updates.
* [ ] Shut down the VM and Checkpoint, e.g. Blank 2026-12-15
* [ ] Check for depends:vm-update PRs and make relevant changes if possible.
* [ ] Check for Service 360 alerts (possibly at https://aka.ms/s360 ?) against the service named
      "C++ VCPKG Validation" for anything that requires changes.
* [ ] Mount vcpkg-setup.vhdx on your host. For the rest of this document, it's at D:\
* [ ] Ask a capable model to update all installed software scripts\azure-pipelines and keep the downloaded bits for submission to the imaging storage account, e.g.:
    > Update the software installed by @scripts/vcpkg-tools.json, the deployment scripts in @scripts/azure-pipelines , but not @scripts/azure-pipelines/osx ; you can look at #55001 for a previous example. If the Linux software in any of the 3 containers there has meaningfully changed, bump the date version. When downloading installers, copy anything that needs to be added to vcpkgimageminting.blob.core.windows.net to (pick a location like C:\Users\bion\Downloads\for-upload), change D:\ to have a copy of the Windows deployment scripts and installers such that .\provision-entire-image.ps1 will set up the VM.
* [ ] (Optional) Ask it to sanity test with wslc as well
* [ ] Use the Azure Portal to upload the "for-upload" objects above to https://vcpkgimageminting.blob.core.windows.net/assets -- you may need to jump through a bunch of hoops to allow your dev machine network access to that account temporarily.
* [ ] Commit and push to *github.com/microsoft/vcpkg* -- it must be the microsoft repo for the container update, ask the agent to make the shiny table of what got updated for you.
* [ ] Run "Update Containers" https://dev.azure.com/vcpkg/public/_build?definitionId=39
* [ ] Unmount vcpkg-setup. Attach it to your lab VM. Boot the VM and mark the disk online in disk management.
* [ ] Boot your VM, run "provision-entire-image.ps1" and confirm that everything works.
* [ ] Shut down the VM, detach vcpkg-setup, and checkpoint the VM. I usually put the date and SHA in the name.
* [ ] From SAW: PIM elevate your SC-ALT account to get control over our Azure subscription
* [ ] From SAW: Run `Connect-AzAccount -Subscription CPP_GITHUB`, login with SC-ALT account
* [ ] From SAW: Run windows/create-image.ps1
* [ ] Submit PR with those changes and merge it.
* [ ] After Windows Updates and any required restarts are complete, run `wsl.exe --install` in PowerShell as Administrator, then restart the VM.
* [ ] In the Azure portal, mark the newly created image as the 'latest' one.
* [ ] Mint a new macOS base box.  (See instructions in `scripts/azure-pipelines/osx/README.md`)
* [ ] Deploy the new base box to all hosts.
