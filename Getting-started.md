The following steps will help you install NodeJS, Yarn and other web tools in a manner that assumes you prefer graphical user interfaces over the command line, that you run Windows 10, and that you don't feel strongly about customizing your development environment, i.e. you want to get things set up so that you are able to run the code and follow along on this class.

## Installing everything using graphical installers.

Install these in order.

### Install Git

Browse to [this webpage](https://git-scm.com/download/win) to install Git.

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


## Fork the GitHub repo.

1. Go to Rob's [Github repo](https://github.com/robgaston/new_map) for this class
2. Click Fork 
3. Click on your username
4. It should copy the same contents of Rob's repo but with your name on it

![Screenshot of fork repo](https://p72.p4.n0.cdn.getcloudapp.com/items/RBu4bZ9d/3cb58b88-58a6-4359-8646-872a1f2c8bd2.png?source=viewer&v=d81a03278c2297b23f44e8b72e6736a5)
*Click Fork to fork the repo*

![Screenshot of repo that has been forked](https://p72.p4.n0.cdn.getcloudapp.com/items/z8uP9Q42/c3580f6a-c789-4a2e-971f-471342c6f941.png?source=viewer&v=d6edac6bf48c81e7940c0b8de3a81c0a)
*This shows that you successfully forked the repo*

## Get a Mapbox API key.

Once you have created a Mapbox account (and verified your email) you should see a Default Access token. Click the clipboard icon to copy it.

![Screenshot of Mapbox public token](https://p72.p4.n0.cdn.getcloudapp.com/items/nOul4blL/6b82e477-c5e5-4fe6-833b-2dff1b814be4.jpeg?source=viewer&v=0bac0caae792859ad3a1cfe5ee95e968) 