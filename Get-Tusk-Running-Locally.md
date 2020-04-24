Below is a step by step guide on getting your working local [walrus plugin](https://gitlab.com/WalrusNetwork/minecraft/walrus) installation.  The guide is oriented towards devs looking to set up a workspace, with a running local walrus server and locally-live plugin changes.

Alternative: if you just want to run the server locally without worrying about testing or local editing, then you can `docker run` this [Dockerfile](https://gitlab.com/WalrusNetwork/infrastructure/data/-/blob/master/Dockerfile) that Rafi compiled (warning: not tested / tried). However, it fetches code from the pushed repos / master branches, meaning you couldn't use it to do development work / locally test your code.

----------------------------

### Automatic Installation

If you're on a Debian or RHEL -based machine, you can simply run [this script](https://github.com/WalrusNetwork/Tusk/blob/master/newdev.sh) (WARNING: it needs updating since we migrated everything onto the GitHub -- some links will not be working) as root and it'll perform everything you'd have to manually do below, creating an environment through a "walrus" user.

`chmod +x newdev.sh && ./newdev.sh`

Take note of any errors you get and adjust the script as necessary.

----------------------------

### Manual Installation

1. Get Maven access

You'll need access to the Walrus remote maven repository (Nexus), hosted at https://maven.walrus.gg, in order to build the sportpaper and various walrus plugin jars. Ask Pica/Seth/someone to make your Nexus account.

Once you've received your credentials, to 'enter' them locally, you'll need to make a maven `settings.xml` under your home directory's `.m2` folder (at `/home/{your_user}/.m2`).

Here is my `settings.xml`, which you can use / copy:
```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                        https://maven.apache.org/xsd/settings-1.0.0.xsd">
    <localRepository>${user.home}/.m2/repository</localRepository>
    <interactiveMode>true</interactiveMode>
    <offline>false</offline>
    <servers>
      <server>
        <id>walrus-private</id>
        <username>YOUR_MAVEN_USERNAME</username>
        <password>YOUR_MAVEN_PASSWORD</password>
      </server>
    </servers>
</settings>
```

The server `<id>` is `walrus-private`.  See the [Maven Settings Reference page](https://maven.apache.org/settings.html) for more help/info about the `settings.xml` file.

2. Compartmentalize

Make yourself a walrus dev directory somewhere.  It's important that we think about cleanly compartmentalizing everything. You'll be cloning multiple repositories, and it's important that those repo directories in particular remain clean and with no excess files.

Strategy: keep all of the minecraft generated folders/files (e.g. `ops.json`, `plugins` etc.) in one single overhead directory (we'll call it `Dev`).

We'll begenerating jars using the `mvn clean install` command within certain directories -- this will place the jars in various `target` folders.  We'll create symlinks of these jars in `Dev/plugins`.

3. Clone and Build Sportpaper

[Sportpaper](https://gitlab.com/WalrusNetwork/minecraft/sportpaper) is an optimized spigot-based server client / API that we use as the server runner / jar.

Clone the repository, navigate into it and run `./sportpaper build` -- you'll find the sportpaper jar in `Sportpaper-Server/target`.

Make a symlink to it in `Dev` (Linux/OSX: `ln -s sportpaper/Sportpaper-Server/target/sportpaper.jar sportpaper.jar` or whatever the sportpaper jar in `target` is called).

If thisdoesn't work for you (probably because you don't have your maven credentials set up right), you can curl [this link](https://maven.walrus.gg/#browse/browse:walrus-public:network%2Fwalrus%2Fsportpaper%2F1.8.8-R0.1-SNAPSHOT%2F1.8.8-R0.1-20200125.215044-1%2Fsportpaper-1.8.8-R0.1-20200125.215044-1.jar) directly to get the `sportpaper.jar` off of the Walrus Maven Nexus.

4. Run the server!

Run it with `java -jar sportpaper.jar`.  This will create all of the Minecraft folders/files. Again, make sure you're doing this from your overhead `Dev` repo, to avoid cluttering other important folders.

Stop the server.

5. Clone and Build Walrus

Clone the [Minecraft Walrus repo](https://gitlab.com/WalrusNetwork/minecraft/walrus).

Run `mvn clean install` to build the four plugin jars.  These jars are:
- `games-core` located in `Games/core/target`
- `games-octc` located in `Games/bukkit/target`
- `nerve-bukkit` located in `Nerve/bukkit/target`
- `ubiquitous-bukkit` located in `Ubiquitous/bukkit/target/`

Now create symlinks in your `Dev/plugins` folder for:
- `games-core`
- `nerve-bukkit`
- `ubiquitous-bukkit`

Next, create a symlink for your `games-octc` jar in `Dev/plugins/GameManager/components`. The `GameManager` and `components` sub-folders won't exist yet, so create them.

Once you've correctly sym-linked (or copied) the jars, run the server once, then stop it, to generate the plugin folders and files. These new folders will be in your `plugins` folder.

You could also just copy the jars and put them in their respective needed locations, but might as well make a symlink which will prevent you from needing to move all your jars again the next time you `mvn clean install`.

6. Download ViaVersion, ViaRewind & ProtocolLib

You can find them off of the internet, or get them directly from our [infrastructure/config repo](https://gitlab.com/WalrusNetwork/infrastructure/config).
Throw those jars in your `plugins` folder.

7. Get UX-UI & Translations

Clone the [UX-UI](https://gitlab.com/WalrusNetwork/ux-ui/minecraft-ui) and [Translations](https://github.com/WalrusNetwork/translations) repositories (put them in `Dev` for instance, at the same level your sportpaper jar [symlink] is).

Then, go into the `config.yml` under `plugins/Ubiquitous` and edit the `locales-path` (translations) and `ui-path` to point to those repos.

8. Configure the API/Redis [OPTIONAL]

You don't need to do this if you aren't doing work on the API / Redis.
However, you can point the paths to your local API/Redis instances in the `config.yml` in `plugins/Nerve`.

These are by default enabled and set to localhost.

9. Configure Maps

You'll need to point the plugin to your local maps folder.  Mitch is currently working on creating a maps Repo for development containing a few sample maps you can use, and he'll update this post once that repo is up, which you can then clone and use.

You'll find the `config.yml` to do so under `/plugins/GameManager` -- set the path for `project-ares: maps: libraries: -path:` to your maps folder.

If you aren't finding the configs you're looking for, it's because you need to run and stop the server once, after step 5 (building your walrus jars and moving them to the appropriate locations).

----------------------------

That's all, now start your server and profit :pray: