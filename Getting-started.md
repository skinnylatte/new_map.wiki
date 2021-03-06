The following steps will help you install NodeJS, Yarn and other web tools in a manner that assumes you prefer graphical user interfaces over the command line, that you run Windows 10, and that you don't feel strongly about customizing your development environment, i.e. you want to get things set up so that you are able to run the code and follow along on this class.

## Installing everything using graphical installers

Install these in order.

### Install NodeJS

* Visit the [NodeJS downloads page](https://nodejs.org/en/download/)
* Click 64-bit installer to install the NodeJS installer for Windows

![Screenshot of NodeJS install instructions for windows](https://p72.p4.n0.cdn.getcloudapp.com/items/d5uwQnv2/c7e8e8d3-2d18-4c13-a663-853e45ec6512.jpeg?source=viewer&v=eac46bf0c707465f6c0db3e36915c146)

*How do you know whether you have a 32-bit or 64-bit computer? Press Windows key + R to bring up the Run prompt. Enter `control /name Microsoft.System` to find out.*

![Screenshot of Run prompt](https://p72.p4.n0.cdn.getcloudapp.com/items/Z4u6EDYn/498d3fcb-9a18-45c2-a834-137ac188dc3a.png?source=viewer&v=04dd22080e8879017543a0969ffba245)
Type `control /name Microsoft.System` into the Run prompt or into Command Prompt.

![Screenshot of Windows 64bit info](https://p72.p4.n0.cdn.getcloudapp.com/items/o0uE1X8o/e12495e2-a566-40e2-aa07-040aad414c1c.png?source=viewer&v=2b07f9c7a63d57ae2e99c694ffe8822b)
This screen will pop up, and will tell you if you've got a 32 bit or 64 bit computer.

Most people will do fine just clicking 64 bit, though.

Open PowerShell or Command Prompt and type: `node -v`. If you see something like v14.16.0, this means Node has been successfully installed.

### Install Yarn

After you have installed NodeJS, you may now install Yarn.

The best way to do this is to use the installer. Click [this link](https://classic.yarnpkg.com/latest.msi) to download the official Yarn Windows installer.