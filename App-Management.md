##App management

So your app is deployed? Great! Now you can sit back and relax until the time comes when further action is needed. As a developer it's up to you to keep your customers happy and that means taking care of updates and managing support.

###Updating
If you follow our recommendations and use recipes and jsc updating your user's instances should be a breeze:

1. Update your recipe, if needed.
2. Connect to the app's assembly.
3. Run _clean_ / _clean --state_.
4. Deploy your recipe.

More info can be found [here](Creating-your-first-App-on-Jumpstarter#clean-and-deploy)

When the assembly is updated and you're happy with the result you need to create a new snapshot of the assembly so that you can test your new app version. 

1. Create a new snapshot of the assembly and wait for it to appear in the list.
2. Select the checkbox for the new snapshot.
3. Create new test instances using the selected snapshot.

You now have test instances using your snapshot that you can test out. When you feel confident that your update works as expected you can choose to set the snapshot as `default`. When this is done all instances that use the current default snapshot will be restarted using the new default snapshot.

###Support

You as the developer have the sole responsibility of providing support for your app since Jumpstarter doesn't do any form of application support. Platform problems are still our domain though. To be able to provide support you should register an email for support questions on the developer profile page. It's also a good idea to register a website where more information can be found about contacting you in case of support.

###Deleting the app

If you want to delete your app you first need to mark it as non published by updating the app details and un-checking `Allow purchase`. When this is done it might be possible to delete the app by navigating to `Delete` and following the instructions. However the case might be that there still are instances of your app running. If so, the users won't be able to continue their subscription and eventually the instances will disappear. This might take a while depending when your customers started their subscription.

When the instance list doesn't show any more running commercial instances it's safe to delete the app without anyone loosing data.
