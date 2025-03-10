# Windows 11 24H2에서 자동 로그인 및 화면 잠금

## 자동 로그인

[참고: Learn.Microsoft](https://learn.microsoft.com/en-us/troubleshoot/windows-server/user-profiles-and-logon/turn-on-automatic-logon#use-sysinternals-tool-autologon-to-configure-autoadminlogon)

[참고 : SysInternals AutoLogon](https://learn.microsoft.com/en-us/sysinternals/downloads/autologon/)

## 화면 잠금 명령

아래 명령으로 화면 잠금

```powershell
PS > Rundll32.exe user32.dll,LockWorkStation
```