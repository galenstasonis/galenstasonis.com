---
layout: post
title: "The best way to sideload on your iDevice"
date: 2026-12-28 15:00:00 -0500
categories: apple
---

ok so this is literally a breakthrough
so normally with sideloading you need sidestore, deal with certificates, max 3 apps or buy a sketchy certificate for more apps.
that is what i was previously doing, until i had this stroke of genius.
first, this is what you need, and unfortunately its kinda expensive:
any macOS device that supports apple configurator (maybe you can run a VM and passthrough the USB cable to the phone)
an iPhone
a USB cable to connect it to the macOS computer
a burner apple account
[ipatool](https://github.com/majd/ipatool) (available for all 3 OS's)

so first, plug in your phone to your mac computer and open apple configurator. in the menu bar, sign into your burner apple account
(your phone can be on your normal apple account)
once you have signed in, double click on your phone from this screen
![screenshot of apple configurator with your phone on it](configurator1.png)

now you should be brought to a screen that looks like this

![screenshot of apple configurator phone details](configurator2.png)

now, click the plus button on the top of the window, and click the apps button from the dropdown.
this is where ipatool comes into play, but first you can also install .ipa files from here as well. im not sure about their JIT capabilites, etc. just click "Choose from my Mac...",
and select a .ipa file in the file picker.

Now, what if you want something from the app store? this is where we need ipa tool (only if the app is not available for mac, if it is available for mac, sign into the app
store with your burner id and purchase it)
ipatool is a command line tool that allows your apple account to purchase a app store app even if you arent on a phone/ipad. First, install it following the instructions on the website/github.
next, we move onto purchasing the apps. open up a terminal, and type, "ipatool auth login -e yourburner@email.com", obviously replacing your email with the actual email for your burner ID. 
it will ask for your password, and will probably send a 2FA code as well. once that is done, ipatool is signed into your apple account. 
next step is to actually purchase the app. for this we need the bundle ID. how do we get this? it is not hard simply go [here](https://betadrop.app/app-store/) and search your app name. 
or another website, im sure there is plenty. it will spit something out that looks like this "com.burbn.instagram". Now we can use this to purchase the app with ipatool
simply run in a terminal, ipatool purchase -b com.burbn.instagram (or whatever your actual bundle ID is). In this case, we have just used ipatool to add Instagram to our apple account.
now reopen apple configurator (if it was already open, relaunch it so it can refresh your purchased apps) and go back to your add apps screen and it should look a little like this:
![picture of a filled out apps list on apple configurator](configurator3.png)
just click on the app you want to install, and click add; it will take a minute or so to install and then its done!

but we are not done yet. if you try to open it on your phone, it will complain it was installed with a different apple id. don't worry, just let it guide you through the process of signing in.
this will not sign you out of your other apple id, nor will it notify anybody. then after you are signed in, the app should just work!

this is significantly better for me than normal sideloading because notifications, icloud, password saving, some other things work perfectly. Also you can get the latest version from the app store
I believe it also updates (not sure) like a normal app. just like sideloaded apps, they appear in screentime so be careful.

this is very complicated but i believe well worth it. especially if some apps spend tons of money to block sideloading (looking at you, snapchat)

anyways goodbye.
