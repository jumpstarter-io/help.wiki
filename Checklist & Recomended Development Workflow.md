To help you find a good process when developing apps we've written down the steps you can take to get from a brand new assembly to a submitted app.

1. `Wiki` [Read our introduction](Introduction To Jumpstarter Apps).
2. `Jumpstarter` Create an assembly - this will be your factory floor where all development takes place. Many apps can use the same assembly (E.g. Wordpress is an assembly that can have many Theme apps).
3. `Terminal` SSH into your assembly by using your Terminal or [PuTTy](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html) if you are on Windows.
4. `Terminal` Run the [jumpstart command](jumpstart) to install your technology stack.
5. `Terminal` Create an [init script](Introduction To Jumpstarter Apps#init) or use the one provided in [Trail](https://github.com/jumpstarter-io/trail).
6. `Terminal/FTP client` Upload your code to [/app/code/src](Introduction To Jumpstarter Apps#code). Use Git or (S)FTP.
7. `Source code` Make sure your state (i.e. database) and user uploaded content will be stored in [/app/state](Introduction To Jumpstarter Apps#state). Configure your application to use these paths or create symlinks.
8. `Jumpstarter` Make sure your Assembly is running.
9. `Terminal` Run your technology stack by typing [/app/code/init](Introduction To Jumpstarter Apps#init). This starts the server and your technology stack. Use Ctrl+C to stop it. Remember: Unlike instances the init in your assembly needs to be started and stopped manually.
10. `Jumpstarter` Visit the assembly to see that everything runs. You are now ready to create apps and start test instances.
11. `Jumpstarter` Take a snapshot of your assembly. This will make it possible for you to continue to develop your assembly, without having changes affect your future apps and test instances. Keep in mind that every time you make a new snapshot your test instances will be updated.
12. `Jumpstarter` Create an app.
13. `Jumpstarter` Define [app settings](App Settings), [portals](App Portals) and [extra environment](App Extra Environment).
14. `Jumpstarter` Create a test instance to see how your app will run when a user installs your app.
15. `Browser & Terminal` Do extensive testing. Go back to step 9 if you need to make changes.
16. `Browser & Terminal` Visit an instance page for one of your test instances to simulate how users will experience your app (Portals, settings and domains).
17. `Jumpstarter` Enter your Marketplace Details according to our guidelines, upload screenshots, an app icon and select a price. [Read our guidelines](Submit an app to Jumpstarter).
18. `Jumpstarter` Submit your app for review.
19. `Jumpstarter` Congratulations! Your app is under review.