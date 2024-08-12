# Oshi web app

## What, and why?
As much as you don't have to pay anything to install third-party apps on android, iOS users have to pay a yearly fee to install apps from sources other than the App Store, use half-assed solutions ~~like AltStore~~ or rely on the app developer to pay $100/year for a dev account with TestFlight support.

The web app mode is a solution to that problem, allowing you to install apps on your iOS device without the need for a Mac, a dev account, or a jailbreak. It's the same as the regular app, but it runs in a browser. No data is stored on the server, ~~as there is no server~~ the app is served directly from GitHub and only runs on your device.

Again, the site is static and everyting happens on your own device, no one's going to steal your passwords or look at your pathetic grades. (Or pity you for the 10th warning in a row for merely existing.)

## Initial setup


## App setup
Some sites the app's going to scape use [Lax Cookie headers](https://stackoverflow.com/a/59995877), which block us from interacting with them and their data. To overcome this, you'll need to set up a simple proxy server on [render.com](https://render.com) to bypass this restriction.

The whole setup won't take you longer than 5 minutes, no credit card or coding is required.

> [!NOTE]Render.com setup guide
> <details>
> 
> <summary>Collapsed to save space, click to expand!</summary>
> 
> ## Setup Instructions
> 
> To set up Dairi with render.com, follow these steps:
> 
> 1. Sign up for an account on [render.com](https://render.com) if you haven't already  
> 
> 2. Create a new web service on render.com and choose 'Public Git Repository'  
> ![Screenshot](https://github.com/user-attachments/assets/f0dbc2fa-bbb8-4b05-9565-0c88900d7463)
> 
> 3. Paste Dairi's link under the 'Public Git Repository' field  
> ![Screenshot](https://github.com/user-attachments/assets/0cb0d139-56a5-4b0a-b0bb-26efed91a13a)
> 
> 4. Set upp all properties as shown in the image below, and choose your own service name  
> ![Screenshot](https://github.com/user-attachments/assets/40d5b8e4-199d-4409-822a-32ce9cc3d71d)
> 
> 5. Select the 'Free' tier for 750h of uptime each month, which is just about enough for us (31.25 days)  
> ![Screenshot](https://github.com/user-attachments/assets/5b456ab7-7ea0-4322-8853-90557b8568f5)
> 
> 6. Click 'Deploy Web Service' and grab the URL of the service once it's deployed  
> ![Screenshot](https://github.com/user-attachments/assets/c39c9324-e476-4d0d-95c9-563de7eedae5)  
> ![Screenshot](https://github.com/user-attachments/assets/140ce7cf-8bfd-4fff-adbf-72a1d65ff41b)
> 
> 7. In the Oshi web app, paste the proxy endpoint address to use your new service
> ![image](https://github.com/user-attachments/assets/4808c6d3-57ae-4243-8c0d-b14f77612eed)
> 
> 8. Do some testing to ensure that you can now make cross-origin requests
> 
> </details>