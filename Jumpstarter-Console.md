# Jumpstarter Console

We strongly believe that all system setups should be automated. This reduces risk when setting up new versions but most importantly gives you a definition of what the system is. That is why we built the Jumpstarter Console. 

With the Jumpstarter Console you get the power of [recipes](#recipes) to help you setup and deploy your app consistently and deterministically each time. No more trying to remember what you did to make your app work, it's all there in the recipe.  


# Installation

jsc is a project written in python and is available with the python package manager `pip`. However it does have some dependencies that must be resolved before usage. Here are guides on how to setup jsc on [OS X](#install-osx), [Linux](#install-linux) and [Windows](#install-windows).

<a name="install-osx"></a>
###OS X (Mavericks and newer)

1. Install Command line tools by opening a terminal and run: `xcode-select --install`
2. Check if pip is installed by running `pip --version`
3. If not run `sudo easy_install pip`
4. Run `pip install jsc`

<a name="install-linux"></a>
###Linux

Installation on Linux differs depending on what distribution you're using. Here we've outlined the process on three common distros: Arch, Ubuntu and Fedora. The installation steps assume a fresh install of the operating system and that you're logged in as the root user.

Arch:

```
	# pacman -Sy base-devel python2 pip2
	# pip2 install jsc
```

Ubuntu:

```
	# apt-get install python-dev python-pip
	# pip install jsc
```

Fedora:

```
	# yum install -y gcc python-devel python-pip
	# pip install jsc
```

<a name="install-windows"></a>
###Windows

1. Install the [Microsoft Visual C++ Compiler for Python 2.7](http://www.microsoft.com/en-us/download/details.aspx?id=44266)
2. Install [Python 2.7x for Windows](https://www.python.org/downloads/) (make sure that you choose to both install pip and place python in PATH)
3. Open Command (cmd)
4. Run `pip install jsc`

# Running

To run jsc in the normal interactive mode you need to have the ssh username of the assembly you want to work with. This can be obtained by navigating to `Your Company Name → Manage Apps → Your App → Containers` and clicking on the `INFO` button of the assembly, copying the `JSC Command` and running it in your console.

ex:

```
	jsc tmptbp
```

**A note about authentication:** When connecting to an assembly you need to prove that the assembly is yours. This can be done by either providing jsc with a password when asked or by using [ssh key](#ssh-keys) authentication. 

While running jsc you can query it for help by issuing `help`, i.e:

```
	tmptbp> help
	
	Documented commands (type help <topic>):
	========================================
	EOF     clean  deploy  exit  hist    run  status
	backup  clone  env     help  revert  ssh  sync

	Undocumented commands:
	======================
	quit
```

You can also get get usage of each documented command, i.e:
```
    tmptbp> help deploy

    Usage:
      deploy [--dev] <path>

    Deploys a recipe.

    Arguments:
      <path>        A path to the local recipe or a git repo which contains a recipe.

    Options:
      --dev         Uses git clone instead of git archive to keep .git.
                    This should NOT be done on an assembly that are going to be released.
```


In addition to executing each command manually, jsc can also be run in non-interactive mode. This basically means that you have an easy way to integrate running jsc [commands](#commands) as a part of other scripts. Here are some examples on running jsc with a set of commands:

```
    $ jsc $ssh_username -c "deploy MyRecipe"
    $ jsc $ssh_username -c "backup new"
    $ jsc $ssh_username -c "clean; clean --state; deploy .; run"
```

<a name="commands"></a>
# jsc commands

command | description
--------|------------
backup [ls] | list current backups
backup new | create new backup of /app/code and recipe
backup rm $id | delete a backup
backup du | prints disk usage of all backups
clean | remove "everything" in /app/code
clean --code | same as clean
clean --state | remove everything in /app/state
clean -all | both --state and --code
deploy $local-file | sync and run recipe file
deploy $local-dir | sync directory and run recipe called Jumpstart-Recipe in dir
deploy $git-url | checkout and run Jumpstart-Recipe in root of repo
deploy $github-repo-id | checkout and run Jumpstart-Recipe in root of repo
deploy --dev | deploys in "development mode", gd command does not remove .git directory in cloned repos
env | print env.json
revert $id | revert to backup $id
run | run /app/code/init
ssh | open a terminal with ssh to the assembly
sync | synchronize the software version lists with Jumpstarter
status | print assembly information
status -v | print information and software versions
exit | log out of `jsc`


<a name="recipes"></a>
# Recipes

Recipes makes deploying your app a breeze. Instead of keeping external records or notes of how you setup your app, the recipe is both the specification and implementation. This makes deployment rock! Take a look at this [WordPress Recipe](https://github.com/jumpstarter-io/recipe-sample-wordpress) to see a real live example.

## Recipe language

Recipes are implemented in a very simple imperative language without any control statements at all. Execution start with the first line and proceeds to the end, if a command fails, execution is stopped and the failed state is preserved so that you can examine what has gone wrong.

Working directory is the directory that the recipe is uploaded to.

command | description
--------|------------
name $name | names the recipe for later presentation and reference
package $pkg.. | installs multiple packages available in the jumpstart package manager
gd [--pkey $pkey] [--branch $branch] [--depth $n] $repo $dst | version tracked git checkout, can use a supplied ssh key to access the repository. The specified branch can also be a tag, but then we can notify on new versions. Depth is only considered when deploy --dev is used
run $cmd $args.. | run arbitrary process in $PATH
install $src $dst | copy file 
append $file $text | append $text to $file
put $file $text | create/replace $file with $text
replace $file $find $replace | find all occurences of $find and replaces with $replace in $file
insert $file $find $insert | like replace but inserts after occurance instead of replacing
rinsert $file $find $insert | like insert but searches from end

# Software version tracking

An important feature in `jsc` is that when your recipe uses the `package` and `gd` commands it tracks the versions installed. That way we can contact you when there are updates available, relieving you of the stress to keep yourself up to date with all your dependencies.

Read more about software lists and tracking [here](Software-Lists).

<a name="ssh-keys"></a>
#SSH Keys

SSH keys are one way of authenticating logins without using a password. This is extremely convenient when you have multiple Jumpstarter projects that you need to access frequently and want to avoid the pain of entering a password each time.

###Howto generate ssh keys
**Mac/Linux**
* Open the terminal
* Type the following command to generate an SSH key 

`ssh-keygen -t rsa`

* Keep pressing enter until the key is generated
* Type the following command to view the newly generated SSH key

`cat  ~/.ssh/id_rsa.pub`

It should look something like this:

```
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQ(lots of text)5U52RJLpuIkL user@host
```

* Copy the entire contents of the file
* Go to SSH Keys in Jumpstarter and paste the contents of your key, then click Add Key
* Start jsc to verify that the key works

**Windows**

* Fire up cmd
* Issue `mkdir C:\Users\<username>\.ssh`
* Download [PuTTygen](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)
* (Parameters Panel) At the bottom panel you are able to choose what type of key to generate. Select SSH2 RSA
* (Actions Panel) Click the **Generate** button
* (Key Panel) Move the mouse around in order to generate the key until the progress bar is full
* (Conversions Menu) Click `Export OpenSSH key`, ignore warning about passphrase. Save the file as `id_rsa` in `C:\Users\<username>\.ssh\`
* (Actions Panel) Click `Save public key`. Save the file as `id_rsa.pub` in `C:\Users\<username>\.ssh\`
* (Key Panel) Right click in the field **Public key for pasting into…** and choose Select All
* (Key Panel) Right click again in the same text field and choose **Copy**
* Go to SSH Keys and paste the contents of your key, then click **Add Key**
* Start jsc to verify that the key works