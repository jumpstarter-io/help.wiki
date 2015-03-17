So you just [signed up to Jumpstarter](https://jumpstarter.io/welcome) and registered to Become a Developer? Congratulations! This is how you get started with your first app.

*Note*: this document contains detailed developer information. If you're just interested in trying the platform out, why not follow the [Getting started with WordPress](https://github.com/jumpstarter-io/help/wiki/Getting-Started:-PHP-&-Wordpress-With-Jumpstarter-Console) guide?

##Development
<a href="https://github.com/jumpstarter-io/help/wiki/images/create-app.gif" target="blank">
<img src="https://github.com/jumpstarter-io/help/wiki/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a>

Go ahead and create your first app inside Jumpstarter by navigating to `Your Company Name → Manage Apps → Create New`

You are then asked to add details of your app, but we can leave it for now and get right into uploading your app to Jumpstarter and adapting it to the platform. Important note: Jumpstarter is not a developer tool. This means that it’s probably more effective to develop the application locally or at a general hosting service before you go through the process of adapting it to Jumpstarter. Let's start by making sure our [Assembly](Introduction-to-Jumpstarter-Apps#assembly) is running, go to `Your Company Name → Manage Apps → Your App → Containers`. You will se a container named App Assembly and a green play button if it's running. The Assembly is actually a virtual machine that you have SSH and HTTP access to. Here you install your technology stack and upload, write and maintain your code.

###Recipes

The recommended approach to deploy your app to Jumpstarter is to use recipes. A recipe is a file with instructions that tell Jumpstarter what technology stack to install, what code base to download and what configurations to make. It's a very powerful tool and you can do everything from checking out Git repos, svn exports, copying files, creating symlinks, parsing files and replacing texts inside them. This approach has many advantages over installing everything manually, it's fast and deterministic. If you would install everything manually you would easily forget all the steps you took, while with a recipe everything is explicit and easy to understand. Recipes are also sharable within the community, for example we have a couple of official recipes that you can use as a base. Have a look at the content of our [WordPress recipe](https://github.com/jumpstarter-io/recipe-sample-wordpress/blob/master/Jumpstart-Recipe) to get a better understanding of its content.

When you start your first app we recommend you to use one existing recipe and build upon it.

###Developer Console

To upload your recipes we built a Command Line Interface called `jsc` (Jumpstarter Developer Console) that you install locally on your computer. By using a terminal or a command line you can then connect and deploy recipes to your container.

This is how it works. First, go ahead and install jsc on your computer.

####Install on OS X

1. Install Xcode
2. Check if pip is installed by running `pip --version`
3. If not run `sudo easy_install pip`
4. Run `pip install jsc`

####Install on Linux

Installation on Linux differs depending on what distribution you're using. Here we've outlined the process on three common distros: Arch, Ubuntu and Fedora. The installation steps assume a fresh install of the operating system.

Arch:

```bash
# pacman -Sy base-devel python2 pip2
# pip install jsc
```

Ubuntu:

```bash
# apt-get install python-dev python-pip
# pip install jsc
```

Fedora:

```bash
# yum install -y gcc python-devel python-pip
# pip install jsc
```

####Install on Windows

1. Install the [Microsoft Visual C++ Compiler for Python 2.7](http://www.microsoft.com/en-us/download/details.aspx?id=44266)
2. Install [Python 2.7x for Windows](https://www.python.org/downloads/) (make sure that you choose to both install pip and place python in PATH)
3. Open Command (cmd)
4. Run `pip install jsc`

####Connecting
<a href="https://github.com/jumpstarter-io/help/wiki/images/jsc.gif" target="blank">
<img src="https://github.com/jumpstarter-io/help/wiki/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a> To connect to your assembly, login to Jumpstarter and navigate to `Your Company Name → Manage Apps → Your App → Containers` and on the line for you App Assembly click the `Start` button and then the `Info` button. A new window will open and show you the JSC Command. Open a Terminal (Linux/Unix, OS X) or Command (Windows) and type the command to connect to your assembly.

<a name="clean-and-deploy"></a>
###Cleaning your Assembly, Deploying a Recipe and running your code

You connect to your assembly with the command `jsc YOUR-CONTAINER-ID`

Once you are connected to your assembly you will be greeted with *"Welcome to jsc!"*. First you need to make sure the assembly is empty with the command `clean`. This will prevent you from keeping files you are no longer using. Make it into a habit to clean your assembly before you run your recipe.

Deploying a recipe can be done in two ways. Either you store the recipe and associated files locally, or you run it from a github repository. In jsc you simply use the `deploy` command to initiate the recipe, if the recipe is local jsc will upload all the files associated to the container for you, if it's external it will download the files automatically. Once it is deployed successfully you can run the init script (which tells Jumpstarter what processes to start, such as the web server of your choice specified in the recipe) so you can visit your assembly in a browser. Use the command `run` in jsc to start the init script. Visit your app assembly in a browser by either clicking the `HTTP` button inside Jumpstarter or simply just visiting [http://YOUR-CONTAINER-ID.jump.st](http://YOUR-CONTAINER-ID.jump.st). You can turn off the init script via jsc at any time by clicking CTRL+C on your keyboard.

Locally  | Git repository
------------- | -------------
1. Open your Terminal and navigate to the folder that contains your recipe and associated files. <br/>2. Connect to your assembly `jsc YOUR-CONTAINER-ID`<br/>3. Run `clean`<br/>4. Run `deploy .` or `deploy /path/to/your/recipe` (Jumpstarter will then either upload or download the required files)<br/>5. Run the command `run`<br/>6. Visit your assembly in a browser.  | 1. Open your Terminal.<br/>2. Connect to your assembly `jsc YOUR-CONTAINER-ID`<br/>3. Run `clean`<br/>4. Run `deploy http(s)://url-to.repository`<br/>5. Run the command `run`<br/>7. Visit your assembly in a browser.

E.g: Try our WordPress recipe by using the following command after you've connected and cleaned your assembly: `deploy https://github.com/jumpstarter-io/recipe-sample-wordpress.git`

###/app/code and /app state

Once your recipe is installed it will add files to the `/app/code` path in your assembly. This is where the technology stack and all code will be stored. The state will be stored in `/app/state` and it's up to you as a developer to adapt your application accordingly. You should store the database and user uploaded files etc in `/app/state`. When a new test instance or a commercial instance is started, it will clone the *Default Snapshot* of your assembly and run the same /app/code (in read only mode) but a new individual /app/state (with permission to write) will be initiated for that instance. This means that you can run and test your assembly as if it was a test instance or a commerical instance without being afraid of the /app/state to be cloned. You can change everything in your assembly without affecting running test instances and commercial instances. The only difference between an assembly and other instances is that you have write access in /app/code and that you need to start and stop the init script manually

###Creating a snapshot

<a href="https://github.com/jumpstarter-io/help/wiki/images/snapshot.gif" target="blank">
<img src="https://github.com/jumpstarter-io/help/wiki/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a> Once you feel like your app is working as intended you can create your first snapshot. Instances uses snapshots to run different versions of your code from your app assembly. You as a developer has full control over what snapshot each instance is running. You have the freedom to select a specific snapshot for a particular instance or change the snapshot for a large number of instances at the same time. To create a snapshot you simply navigate to `Your Company Name → Manage Apps → Your App → Containers` and click the `New Snapshot` button. Once you have a snapshot you can publish your app to the world. But we should probably do some testing first.

**FYI:** Every commercial instance will use the snapshot that is marked "Default Snapshot" when they are created. You can at any time mark any snapshot as the Default Snapshot.


##Testing

<a href="https://github.com/jumpstarter-io/help/wiki/images/trial.gif" target="blank">
<img src="https://github.com/jumpstarter-io/help/wiki/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a> To test your app from an end user perspective the easiest way is to create a test instance. Test instances simulate what the user will experience when trialling or subscribing to your app. The only difference is that test instances have a limited run time of 6 hours. To create a test instance of your app, simply navigate to `Your Company Name → Manage Apps → Your App → Containers` and select the snapshot you want to test in the dropdown and click the `New Test Instance` button. 

You can at any time mark the test instance of your choice and change its snapshot to try out a different snapshot. This is great to test changes to your code base i.e. before a new release. However, it's recommended to do most of the testing during development in the assembly instead to avoid the need of creating a new snapshot everytime you want to try some changes.

In the same manner you can also mark any commercial instance to change its snapshot to i.e. test a snapshot on just one instance before pushing the update to the rest. But we will dive into that later.

When you are done testing it's time to publish the app to the world.

##Setup your Developer Profile

<a href="https://github.com/jumpstarter-io/help/wiki/images/publicprofile.gif" target="blank">
<img src="https://github.com/jumpstarter-io/help/wiki/images/play.jpg"
 alt="See it in action" title="See it in action" align="right" /></a> 

As a developer you have a public Developer Profile where users can see what apps you have published and basic information about you. For this profile you are able to choose your profile link, description of you, contact email and website url. The link you choose determines the url at which your profile is available. If you choose the link `i-am-developer` your profile will found at `https://jumpstarter.io/i-am-developer`.

You can also set a logo for your company. Any png image is ok, but we recommend you to use one that's no more than 1070px wide.

##Add App Details, Price
Go to `Your Company Name → Manage Apps → Your App → Details` to add information about your App. This is public information that your future users will face when they signup for a trial or buy your app here on Jumpstarter. Select a tag line that describes your app and use the description field to give more details.

###Link

The link is what decides how the app's Jumpstarter URL will look like. This is where your customers can read more about your app and signup to Jumpstarter to buy or trial your app. The link is used in combination with your developer profile link so if your developer profile link is `i-am-developer` and your app link is `my-app`, the full Jumpstarter URL would be `https://jumpstarter.io/i-am-developer/my-app`.

###Trial
You can choose if your app should be available for a free trial or not, and you can select a number of days between 1-7. Our data shows that Apps that has a free trial converts better. Every Jumpstarter user can try your app once, if their trial runs out they have to buy your app to continue to use it (provided that your app is for sale).

###Price
Make sure the app is available for sale by checking the box "Allow purchase". You are free to choose a monthly price (excluding VAT) between \$10 - \$999 / month and you will get 70% as a developer after a small hosting cost has been deducted. Your customers will add their credit card once when they buy your app and we will charge them every month automatically.

###Logo

Don't forget to upload an icon, use a PNG file with the dimensions of 200x200 pixels. A transparent png is preferred.


##Publish the app

When you are satisfied with the information provided under `Your Company Name → Manage Apps → Your App → Details` you can publish your app by checking the box `Published` at the bottom of the form before you Save the details. You can unpublish your app att any time to prevent new users trialing and buying your app. However, this will not effect the users that already have bought your app while it was published.

Once you publish your app it's available to the world! Anyone can now trial and buy your app while you sit back and relax. Please ping us when you do and we can help you spread the word.

##Promoting the app

As we said earlier we would be happy to help you to spread the word about your app, however that task is primarily up to you. Promotion we can help with is for example tweeting and featuring your app on our home page and blog posts. Send us a message when you publish your app and we'll see what we can do. Also we are currently working on promotional packages for your apps that will help you to further expose your Jumpstarter integration on your own web pages.
