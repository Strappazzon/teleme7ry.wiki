Teleme7ry will delete the following telemetry-related tasks:

### Application Experience (AitAgent, Microsoft Compatibility Appraiser and ProgramDataUpdater)

> This service checks a Microsoft maintained database for known problems with popular programs and automatically enables workarounds, either at first installation (using UAC) or at application launch.
>
> Older "non-Vista or Windows 7 compatible" programs may need this service running. Turning off this feature may increase over all application responsiveness at launch time (due to avoiding the database look up), however, it will not fix application installation issues.
>
> http://www.blackviper.com/windows-services/application-experience/

### Autochk\Proxy, Customer Experience Improvement Program (Consolidator, KernelCeipTask and UsbCeip), DiskDiagnostic

> The Customer Experience Improvement Program (CEIP) secretly collects and submits system information to Microsoft. The information collected includes hardware configuration and how you use the operating system and other products.
>
> https://www.ghacks.net/2016/10/26/turn-off-the-windows-customer-experience-program/
>
> https://www.windowscentral.com/how-opt-out-customer-experience-improvement-program-windows-10

### WinSAT

> The Windows System Assessment Tool (WinSAT) measures various performance characteristics and capabilities of the hardware it is running on and reports them as a Windows Experience Index (WEI) score.
>
> https://www.wikipedia.org/wiki/Windows_System_Assessment_Tool
>
> https://superuser.com/a/1209729

### Cloud Experience Host

> Allows your computer to join an organization (school or work place).
>
> https://www.neowin.net/forum/topic/1244396-another-unannounced-feature-discovery-cloud-experience-host/

### GatherNetworkInfo

> The script collects various networking information about the system and its configuration and dumps the information into C:\Windows\System32\Config
>
> https://www.verboon.info/2011/06/the-gathernetworkinfo-vbs-script/

### FamilySafetyMonitor, FamilySafetyRefresh

> Using Family Safety a parent can restrict what web sites a child visits, what applications they can use, and when they are allowed to use the computer. Family Safety will also send out daily and weekly reports to the parents that contain detailed information about a particular child's activity on the computer. You can also view these reports and change restrictions on a particular child's account via the https://familysafety.microsoft.com/ web site.
>
> https://www.bleepingcomputer.com/tutorials/monitor-childrens-activity-with-family-safety-in-windows-8/

### IME\SQM data sender

> Telemetry of unusual input methods (IME)
>
> https://superuser.com/a/1209729

### EOSNotify

> Microsoft integrated a new version of the End of Service notifier executable in the December 2019 Monthly Rollup for Windows 7. EOSnotify.exe, which is located under "%windir%\system32\" is used to display the full screen popup on Windows 7 devices when support ends.
>
> The executable file is run via the scheduled tasks EOSNotify and EOSNotify2 which administrators find under Microsoft > Winodws > Setup in the operating system's Task Scheduler. The first task launches the full screen message when a user logs into the operating system, the second daily at 12 PM.
>
> https://www.ghacks.net/2019/12/12/how-to-disable-the-your-windows-7-pc-is-out-of-support-full-screen-popop/