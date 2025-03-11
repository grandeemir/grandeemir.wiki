## 3.1.1 Download .ISO

**Link** - https://shop.netgate.com/cart

_Go to the link I provided above and complete the purchase by saying chechout (don't worry, it's free), then create an account, you will receive an e-mail from Netgate to the e-mail address of the account you created, click on the download link in that e-mail to start the download and proceed to the next step._

## 3.1.2 Installation pfsense on VMmanager

**Firstly, I am using arch linux as my operating system, and the processes I am about to show you are specific to linux. If you are using Windows, you can switch to step 3.1.3.**

Before switching to VMmanager, we need to create _green_ and _DMZ_ networks, so set up your own network configuration using the codes I gave below.

1. Create a new network .XML file
    
`sudo nano /tmp/green-network.xml`

2. Add and Save the Following Structure (Ctrl+X, Y, Enter)



