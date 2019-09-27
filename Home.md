# Welcome to the TRION-SDK wiki!

## FAQ Frequently asked questions:

### Which operating systems do you support?

DEWETRON TRION supports following OS:
* Microsoft Windows 7,10 or better
* Ubuntu 16.04 LTS Linux
* Ubuntu 18.04 LTS
* CentOS 7 or better

### DEWETRON Explorer sees the TRIONET device, but my application does not. What am I doing wrong?

(a)The Windows Firewall may block your application. Try to set an exception for it. You have to enable all options at the exception to see the TRIONET device.

(b) Are yo sure you are using the dwpxi_netapi_x64.dll? The shared library dwpxi_api_x64.dll only supports TRION hardware at the local systems PCI, PXI bus.

 