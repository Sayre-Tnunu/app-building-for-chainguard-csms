# 🐧 Chainguard Account Manager Lab: Intro to Linux & Bash

Welcome to your first hands-on lab in Linux and Bash! This guide is tailored for Chainguard account managers who are getting started with the command line. No prior knowledge required. You'll see these concepts repeated in other higher level technology like containers, CI scripts, package managers, etc.

This is a light lesson. It focuses on three things, because almost every "why doesn't this work?" moment in the later labs comes back to one of them:

1. Navigate the Linux file system and always know what directory you are in.
2. Create the working directory you will use for the rest of these labs, and know how to get back to it.
3. Make sure `chainctl` is installed and authenticated, and that `docker` can pull Chainguard images.

Everything else (file permissions, environment variables, how `$PATH` works) is still here, but moved to Extra Credit at the bottom.

---

## Module 1: Filesystem Navigation

### Concept Overview
Linux systems organize data in hierarchical directories. Mastering navigation is essential. Every command you run in the later labs (docker, git, chainctl) runs *from somewhere* in this hierarchy and expects certain files to be there. If you don't know where you are, the command doesn't either.

### Key Terms
- **Directory/LFHS**: Folder on a system (`/etc`, `/home`)  - common name for the Linux FileSystem Hierarchy Structure
- **Path**: Location of a file or directory
- **Home (`~`)**: Your personal directory
- **Working directory**: The directory you are currently "standing in". `pwd` tells you what it is.

---

[The Linux File Hierarchy Structure (LFHS) A.K.A. the Linux directory :](https://www.linuxtrainingacademy.com/linux-directory-structure-and-file-system-hierarchy/)


![image](linuxdir2.png?)

| Directory | Purpose                                         |
| --------- | ----------------------------------------------- |
| `/`       | Root 
| `/bin`    | Essential command binaries                      |
| `/sbin`   | System administration binaries                  |
| `/etc`    | Configuration files                             |
| `/home or /Users`   | User home directories                           |
| `/var`    | Variable data like logs                         |
| `/usr`    | Secondary hierarchy for user-installed software |

---

Open your terminal:

![image](zshell.png?)


### Commands: Navigate and Explore
```bash
pwd                # Print working directory - where am I right now?
cd ~               # Change directory - Ensure you are in your home directory
pwd                # Verify location
cd ../..           # Move up two levels
pwd                # Where am I now?
ls                 # List contents - this is the root of the tree in the picture above
cd ~               # Go back to home
cd ../../etc       # Navigate to /etc using relative path
pwd                # Verify location
ls
cat passwd         # View file contents
cd /etc            # Same place, but using an absolute path this time
ls -l              # Detailed listing
cd ~               # Return home
pwd                # Verify where you are once more
```
**Tip:** Use `<Tab>` for path autocompletion.

Q: How could you read the passwd file in the /etc directory without having to navigate to the /etc directory?

> **The one habit to take away from this module:** when a command fails and you don't know why, run `pwd` first. Nine times out of ten you are not in the directory you think you are in.

> End of module when `pwd` prints your home directory

---

## Module 2: Make Your Working Directory (and Learn to Get Back to It)

### Concept Overview
Everything in Linux is a file, and files live in directories. For the rest of these labs you will work out of one directory. Your Dockerfile goes there, your application files go there, anything you clone down from GitHub goes there. The commands in those labs expect you to be standing in that directory when you run them.

It's the same/similar file directory everywhere:

![image](filesystems-allthewaydown2.png?)

> Note: A CI pipeline is a Linux server, running a CI program/service. A firewall is a Linux server, running a firewall program/service. A Mac laptop is a Linux"ish" server, running many programs/services. A production k8s cluster manages containers, most of which are mini-Linux servers, ideally running only one program each (micro-services).

### Commands: Create the directory
```bash
cd ~                          # Start from home
mkdir chainguard-app-building # Make a new directory
ls -l chainguard-app-building # Verify your new folder is created
cd chainguard-app-building    # Step into it
pwd                           # Confirm you are in it
```

### Commands: Lose your place, then find it again
Here is what will happen to you at some point: you'll stop midway through a lab, come back later, open a fresh terminal, and the commands won't work. Lets do that on purpose.

```bash
# Close this terminal window completely, then open a new one.

pwd                           # Notice: a new terminal always drops you in your home directory
ls                            # Your folder is still there, you're just not in it

cd ~/chainguard-app-building  # This is the command that gets you back. Memorize it.
pwd                           # Confirm you are back in your working directory
```

> Note: Every lab that follows this one starts with that same `cd ~/chainguard-app-building` line. It's not filler. Run it.

### Commands: Pick your MacGuffin
One more thing before we move on. The later labs name things after you: a cluster, a DNS name, a CI project. They all read that name from a variable called `MACGUFFIN`. Pick a short, lowercase, letters-only nickname (your first name, your dog, whatever) and lets make it permanent right now so you never have to think about it again.

```bash
# Set it for this terminal window only, and prove it's there
export MACGUFFIN=linky      # <-- change linky to your own MacGuffin (could be your name or anything)
echo $MACGUFFIN

# Now make it permanent. Your shell runs a hidden file called ~/.zshrc every time a new terminal opens.
# First, back it up. You'll thank yourself later.
cp ~/.zshrc ~/.zshrc.bak

# Add your variable to the end of the file
echo 'export MACGUFFIN=linky' >> ~/.zshrc      # <-- same MacGuffin as above

# Load the change into this terminal
source ~/.zshrc

# Prove it stuck
echo $MACGUFFIN
```

> Note: `export` by itself only lasts until you close the terminal. The line in `~/.zshrc` is what makes it survive. If you ever open a new terminal and `echo $MACGUFFIN` prints nothing, that line is missing.

> End of module when `pwd` prints `/Users/<your_user_name>/chainguard-app-building` AND `echo $MACGUFFIN` prints your MacGuffin

---

## Module 3: Make sure chainctl is installed and authenticated (and Docker is too)

### Concept Overview

`chainctl` is Chainguard's CLI. It's how you (and your customers) log in to the Chainguard platform from the command line, and the later labs need you to already be logged in. Lets make sure that's true before we go any further.

You probably already installed chainctl on your work laptop using `brew`. If not, this installs it. If so, it makes sure you're on the latest version.

> **Prerequisite 1:** `brew` (Homebrew) does not come with macOS. A fresh Mac doesn't have it. Most Chainguard laptops already do, so the check below is quick, but if `brew` says `command not found` you install Homebrew first. It's a one-time thing.

> **Prerequisite 2:** The last part of this module pulls a container image, so you need OrbStack installed and running. It's in your Okta tiles. OrbStack replaces Docker Desktop and understands the same `docker` commands, so everything below (and in the later labs) just says `docker`.

### Commands: Install
```bash
# Make sure you are in your working directory (see Module 2)
cd ~/chainguard-app-building
pwd

# Check that Homebrew is there at all
brew --version

# Only if that said "command not found": install Homebrew (one time).
# It asks for your Mac password (sudo), then for RETURN to confirm, then takes a minute.
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
# When it says "Installation successful!", open a NEW terminal window and try `brew --version` again.

# Install chainctl (or upgrade it if it's already there)
brew install chainctl

# Confirm it's installed and the terminal can find it
chainctl version
```

Q: You ran `chainctl` from your working directory, but the binary wasn't downloaded there. How did the terminal know where to find it? (Hint: `echo $PATH`. Extra Credit 3 is all about this.)

Q: If you had to install Homebrew, why did you need a new terminal window before `brew` would work? (Same hint. Same extra credit.)

### Commands: Authenticate chainctl
```bash
# Log in to the Chainguard platform. This opens a browser window, sign in with your Chainguard account.
chainctl auth login

# Verify you are logged in. This shows who you are and when your token expires.
chainctl auth status

# See which Chainguard organizations you belong to. You'll need one of these names in a second
chainctl iam organizations list
```

> Note: If `chainctl auth login` looks like it's hanging, check for a browser tab that opened in the background, or look in the terminal for a URL to click.

### Commands: Authenticate Docker
Logging in to chainctl is only half of it. `docker` has no idea chainctl exists. If you tried to `docker pull` a private Chainguard image right now, it would fail with an auth error. This next command fixes that by adding one entry to Docker's config file (`~/.docker/config.json`) that says "for anything at cgr.dev, ask chainctl for the credentials."

```bash
# Tell Docker to use chainctl as its credential helper for cgr.dev
chainctl auth configure-docker

# Look at what it actually changed. You should see "cgr.dev": "cgr" under credHelpers
cat ~/.docker/config.json

# Prove it works end to end. Replace <your-org> with one of the names from 'chainctl iam organizations list'
# First, see what images that org has access to
chainctl images repos list --parent <your-org>

# Then pull one of them. Pick any repo name from that list
docker pull cgr.dev/<your-org>/<repo-name>:latest

# Confirm it's on your laptop now
docker images
```

> Note: That pull only worked because of the credential helper. A customer who installs chainctl, logs in, and skips `configure-docker` gets an `unauthorized` error on their very first `docker pull` from cgr.dev. It's one of the most common first-day tickets. Good thing to recognize on sight.

> Note: If you can't get authenticated, don't burn an hour on it. Post what you see in the Guardians channel and we'll troubleshoot it async.

> End of module (and end of the lab!) when `chainctl auth status` shows you are logged in AND `docker pull` of a Chainguard image succeeds

---

## Shortcuts & Command History

### Terminal Tips & Tricks

```bash
cd ~/chai<Tab>     # Tab to autocomplete
Ctrl + R           # Search command history by keyword
history            # list out all previous commands I've run
sudo               # Raise privileges of User before executing command 
```

---

### Extra Credit: Make a script, turn it into a binary, then a command, then package it for scale and distribution


Optional. Worth doing if you have the time, none of it is required for the next lab.

<details>
<summary><strong>Extra Credit 1 - Write the script, make it executable, run it</strong></summary>

### Concept Overview
Being able to create, view, modify, and run files is a core part of working in a Linux environment. This section combines file operations with file permissions and environment variables to keep things practical and task-based.

### Commands: Creating and Managing Files
```bash
# Change your user location to your directory
cd ~/chainguard-app-building 

# Try the 'echo' command
echo Hello world

# Create a simple script file with a bash command inside
echo '#!/bin/bash' > greet.sh

# Verify the existence of the new file you just created
ls

# Verify its contents
cat greet.sh

# now add more
echo 'echo "Hello world"' >> greet.sh

# Verify the new addition
# NOTE: Try the Up Arrow at the terminal prompt to bring up the previos 'cat' command
cat greet.sh

# If you want to see the file you just created and modified in an interactive (user-friendly) text editor:
open -a TextEdit greet.sh     # <--- (Mac only) You might have to enter this command twice, close it when done reviewing

# View and modify permissions
ls -l greet.sh
chmod +x greet.sh
# View permissions again, do you see 'Xs' next to the greet.sh file?
ls -l

# Run the script
./greet.sh

# Environment variables. The OS sets some of these for you...
echo $USER

# ...and you set one yourself back in Module 2
echo $MACGUFFIN

# Review all current environment variables in your OS:
env
# Is your custom variable listed there?

# Put a variable in your greet.sh script
echo 'echo " And also hello $MACGUFFIN", aka $USER' >> greet.sh

# Run the greet.sh script again
./greet.sh
# Did the message change?


# Where did MACGUFFIN come from? List the contents of ~, this time lets include hidden files
ls -a ~
# There should be a file called .zshrc (hidden files start with "."), and the .zshrc.bak you made in Module 2

# View contents of .zshrc. Your MACGUFFIN line should be at the bottom
cat ~/.zshrc
```

> Note: Your terminal should have printed a message like this:

> "Hello world"
> "And hello $MACGUFFIN, aka $USER"

> If so you are done with this section

</details>

<details>
<summary><strong>Extra Credit 2 - Turn your script into a binary</strong></summary>

Requires Extra Credit 1.


Q: What is a 'binary'? How is it different from a script?


A: A script is plain text that needs a runtime installed on the machine to read it and run it line by line (bash for shell scripts, Python for Python scripts, Java for Java apps). You'll also hear a runtime called an interpreter, same thing. A binary is a file the computer runs directly, and it can be built from many source files at once, so a whole program (chainctl is hundreds of Go files) ships as one self-contained thing with all the raw code files now blended into it. This allows you to hand it to a user, copy onto a path, or package it, abstracting away a lot of complexity.

NOTE: Some languages (Go, Rust, C) compile binaries all the way to machine code, which means they need no runtime installed at all. But we're making a bash binary, so the bash runtime is still needed to run it. Knowing which kind a customer's app is tells you what their image has to carry.

```bash
# Make sure you are in your working directory
cd ~/chainguard-app-building
pwd

# Install a program that turns .sh text files into binaries
brew install shc

# Turn greet.sh into a binary
shc -f greet.sh

# Compare details of the text file vs the binary
# Review the binary contents. This will look like garbage, and that's the point. shc scrambled your
# script and wrapped it inside a small compiled program. When you run greet.sh.x, it unscrambles the
# script itself and hands it to bash. shc is not needed after this step, but bash still is
cat greet.sh.x 

# Compare to the shell file contents. Still plain text, exactly what you typed
cat greet.sh

# Run the binary (runs just the same as the script version)
./greet.sh.x

# Compare file metadata (including file size). You'll see three files. greet.sh is your script,
# greet.sh.x is the binary you just ran, and greet.sh.x.c is the C source code shc generated and then
# compiled to make the binary. The .c file is a leftover from the build and you can ignore or delete it
ls -lh greet*
```

> Notes: 

- Leave `greet.sh.x` right where it is. We need it for Extra Credit 3.

#### [Notes on other terms: Machine Code, Compiling]: 

- The CPU of any computer only ever runs machine code. Machine code is the CPU's native language: instructions stored as binary (1's and 0's) that the processor is wired to carry out directly, like 'add these two values' or 'copy this to memory'. A compiler program (like `sch` for bash) is part of the process for getting the 1's and 0's into the CPU.

- Compiling translates source code into a binary the CPU can run directly, making it fast and self-contained. Shipping only the binary also keeps the source private, which is why commercial software ships that way. shc tries to do the same for shell scripts by encrypting them, but it's easy to get around.

- Each CPU family (Intel and AMD x86, Apple and ARM) has its own set, which is why a binary built for one won't run on the other. The only difference is how and when your human-readable code ends up as machine code inside the CPU. Compiled languages (C, Go, Rust) produce the entire application binary in advance (build time) <-- big performance gain over interpreted languages! 

- Everything else waits until run time, carrying a runtime (interpreter) that produces or supplies the machine code while the program runs. 

- Here is how that plays out across the languages you'll run into at customers:

| Language | What you normally get | How (and when) does your code reach the CPU? | Tool that makes it | Runtime still needed? | Faster than the script? | Hides your source? | Why bother making the binary |
|---|---|---|---|---|---|---|---|
| Bash | A wrapper binary with the script scrambled inside | At run time, line by line. The runtime reads each line and runs its own machine code for it | `shc` | Yes, bash | No | Weakly | Ship one file, deter casual programmers from stealing your super awesome valuable code |
| Python | A bundle: your scripts plus a copy of Python in one file | At run time, line by line. The runtime reads each line and runs its own machine code for it | PyInstaller | No, packed inside | No | Weakly | Ship one file to people without Python, same small deterrant value as Bash |
| JavaScript (Node) | A bundle: your code plus a copy of Node in one file | At run time. The runtime compiles your code to machine code as it runs | `pkg`, Node single-executable builds | No, packed inside | No | Weakly | Same as Python |
| Java | Bytecode (`.class` files zipped into a `.jar`) | At run time. The runtime compiles your code to machine code as it runs | `javac`, Maven, Gradle | Yes, the JVM | Yes, the JVM compiles hot code as it runs | Barely (decompiles easily) | Run the same `.jar` on any OS with a JVM |
| C# / .NET | Bytecode (IL in a `.dll` or `.exe`) | At run time. The runtime compiles your code to machine code as it runs | `dotnet build` | Yes, the .NET runtime | Yes, same idea as Java | Barely (decompiles easily) | Same as Java |
| Go | Machine code | At build time. The compiler turned it into machine code, and the binary is that machine code | `go build` | No | Yes | Well, (strings and names can still be read, all else is 'gobbledy-gook') | One self-contained file, nothing to install, tiny images |
| Rust | Machine code | At build time. The compiler turned it into machine code, and the binary is that machine code | `cargo build` | No | Yes | Well, (strings and names can still be read, all else is 'gobbledy-gook') | Same as Go, plus memory safety checked at compile time |
| C | Machine code | At build time. The compiler turned it into machine code, and the binary is that machine code | `gcc`, `clang` | Mostly no, needs the OS's C library | Yes | Well, (strings and names can still be read, all else is 'gobbledy-gook') | Same as Go, oldest and most widespread |

NOTES: 

- Most software is compiled to binaries because that's how it runs efficiently on the target machine. Commercial vendors also benefit because shipping only binaries keeps their source code private. 
  - Tools like shc try to get that privacy for shell scripts by encrypting and wrapping them, though the protection is easy to get around.

- Treat it as a deterrent, not protection: a determined person can recover a scrambled script or decompile bytecode, which is why commercial Java vendors run "obfuscators" that rename everything to gibberish first. 
  - Many companies protect code by running it as a service rather than shipping it at all (SAAS).

- Java and .NET can also be compiled all the way to machine code with newer tools (GraalVM native-image, .NET Native AOT). Those are the exception, not the default, so you'll rarely see them at a customer.

</details>

<details>
<summary><strong>Extra Credit 3 - Turn your binary into a command (with $PATH variable)</strong></summary>

Requires Extra Credit 2.

### Concept Overview

Here is a question that comes up sometimes:

> "I installed yarn in the node image and the binary is sitting right there in `/usr/bin`, but when I run `yarn` the terminal says `command not found`. Why?"

The tool is installed. The file is on disk. The terminal still can't find it. Often its becasue of this variable: `$PATH`.

When you type a command, the shell does not search your whole computer for the corresponding program to run. It only looks in a short list of directories. That list is inside the `$PATH` variable. If the binary is in one of those directories, you can run it by name from anywhere. If it isn't, you have to tell the shell exactly where the file is (that's what the `./` in `./greet.sh.x` does: "run the file that's right here, in this directory").

That's why `brew install chainctl` works from any directory. `brew` drops the binary into a directory that is already on your `$PATH`. But our `greet` program is not set up to do that (yet). 

### Commands: See the list
```bash
# Print the list. Directories are separated by colons
echo $PATH

# Same list, one directory per line, easier to read
echo $PATH | tr ':' '\n'

# Ask the shell where it found chainctl. It will be one of the directories above
which chainctl
```

Q: Do you recognize any of those directories from the LFHS table in Module 1?

### Two ways to make a command findable

Now that you know `$PATH` is just a list, there are exactly two ways to get the shell to find a new command:

1. **Move the binary into a directory that is already on the list.** This is what `brew` does for you. You don't touch `$PATH` at all.
2. **Add the binary's directory to the list.** The binary stays where it is, `$PATH` gets one entry longer.

Both work. Way 1 is what package managers do, Way 2 is what you do when you can't (or don't want to) move the file. We'll focus on Way 1 for the next exercise.

### Commands: Way 1 - move the binary into a directory already on $PATH
```bash
# Back to your working directory
cd ~/chainguard-app-building
pwd

# This works, because you told the shell exactly where the file is
./greet.sh.x

# This does not. Why not?
greet.sh.x

# Prove it: the shell can't find it
which greet.sh.x

# Move the binary into a directory that IS on the path, and give it a friendlier name while we're at it
# (sudo is needed because /usr/local/bin is owned by the system, not by you)
sudo mv greet.sh.x /usr/local/bin/greet

# Now the shell can find it
which greet

# Run it by name, from your working directory
greet

# Run it by name from somewhere completely different
cd ~
greet

# Head back
cd ~/chainguard-app-building

# Notice: $PATH did not change. Same list as before. You moved the file to the list, not the list to the file
echo $PATH | tr ':' '\n'
```

> Note: `./greet.sh.x` is also gone from your working directory now. Run `ls` to confirm. The file moved, it was not copied.

<details>
<summary><strong>Way 2 - OPTIONAL (if you just want to see how to do it) - add a directory to the path</strong></summary>

```bash
# Make a bin folder inside your working directory. This is a common convention for "binaries live here"
mkdir -p ~/chainguard-app-building/bin

# Put a copy of the greet binary in it, under a new name so we can tell them apart
cp /usr/local/bin/greet ~/chainguard-app-building/bin/hello

# Not found, because ~/chainguard-app-building/bin is not on the list
hello
which hello

# Add it to the list. We're appending to the existing $PATH, not replacing it
export PATH="$PATH:$HOME/chainguard-app-building/bin"

# Look at the list again. Your folder should be the last line
echo $PATH | tr ':' '\n'

# Now the shell can find it
which hello
hello

# From somewhere else too
cd ~
hello
cd ~/chainguard-app-building
```

Q: Why did we write `"$PATH:$HOME/..."` instead of just `"$HOME/..."`? What would have happened to `chainctl` and `greet` if we had left `$PATH` out?

That `export` only lives as long as this terminal window. Same problem as `MACGUFFIN` in Module 2, same fix:

```bash
# Make it persistent
echo 'export PATH="$PATH:$HOME/chainguard-app-building/bin"' >> ~/.zshrc

# Activate the change
source ~/.zshrc

# Close this terminal window completely, open a new one, and run:
hello
# If it still works, the change stuck
```

> Note: That line in `~/.zshrc` is permanent until you remove it. It's harmless, but if you ever want it gone, open `~/.zshrc` in a text editor (`open -a TextEdit ~/.zshrc`), delete the `export PATH=...` line, and `source ~/.zshrc`. Don't just copy `~/.zshrc.bak` back over it. That backup was taken before you added `MACGUFFIN` in Module 2, and the later labs need `MACGUFFIN`. The `.bak` is your safety net if you ever mangle the file, not your undo button for one line.

</details>

### What this means for clients

When a customer says "I installed it but the command isn't found", three questions to ask:

1. Where did the install actually put the binary? (`ls -l` on the directory, or the install tool's output)
2. Is that directory on their `$PATH`? (`echo $PATH`)
3. If not: Move the binary into a directory that is on the path (Way 1)

> End of section
</details>

<details>
<summary><strong>Extra Credit 4 - Package your binary, for portability and automated installation</strong></summary>

Requires Extra Credit 3.

### Concept Overview

Three words that get mixed up constantly:

- A **binary** is one file of compiled code that you run. `greet` is a binary. So is `chainctl`. Compiled here just means a build tool produced it. It might be machine code (`chainctl`) or a wrapped script (`greet`).
- A **library** is compiled code that other programs call. You never run it directly. glibc is the famous one.
- A **package** is the box the binary (or library) ships in. It holds the files plus a label: name, version, what it needs. A package manager reads the label so it can install, upgrade, and remove the contents cleanly.

In Module 3, `brew install chainctl` downloaded a package and dropped a binary onto your `$PATH`. In this section you build the other side of that: your own tiny package for `greet`, installed and uninstalled with `brew`.

Why bother, when `greet` already runs? Because a loose binary has no label. Nothing knows its version, nothing knows it needs bash, nothing can uninstall it except you remembering where you put it. And a CVE scanner looking at a container image reads the package database, not loose files. A binary somebody copied in by hand is invisible to it. "Was it installed as a package or copied in?" is one of the most useful questions you can ask a customer who is confused by a scan result.

A Homebrew package is two things: an archive of the files, and a short recipe called a **formula** that says where the archive is, what its checksum should be, and where the files go.

### Commands: Pack the binary into an archive
```bash
# Make sure you are in your working directory
cd ~/chainguard-app-building
pwd

# A package starts as an archive of the files to install. Ours is one file, the greet binary from Way 1
tar -czf greet-1.0.0.tar.gz -C /usr/local/bin greet

# Look inside without unpacking it
tar -tzf greet-1.0.0.tar.gz

# Every package carries a checksum so the installer can prove the download wasn't tampered with
shasum -a 256 greet-1.0.0.tar.gz

# Last question before writing the recipe: what does greet need to run? Remember what's inside the
# binary: your script, scrambled. The script's first line names the program that has to run it
head -1 greet.sh
```

So `greet` needs `bash`. That is a **dependency**: anything that has to be on the machine already for your program to work. You can't see it by looking at the binary, since shc scrambled the script, which is exactly why a package writes its dependencies on the label. The package manager reads the label and installs them first. macOS ships bash, but you'll declare it in the recipe anyway so you can watch Homebrew act on it.

### Commands: Write the recipe (a Homebrew formula)

A formula is a short Ruby file. You don't need to know Ruby, just read it top to bottom: description, where the archive is, what its checksum is, what it depends on, and one line saying "put `greet` in the bin folder."

The `cat > greet.rb <<EOF` trick writes everything up to the closing `EOF` into the file. `$HOME` and the `$(shasum ...)` part get filled in with real values as the file is written.

```bash
cat > greet.rb <<EOF
class Greet < Formula
  desc "Says hello to your MacGuffin"
  homepage "https://github.com/Sayre-Tnunu/app-building-for-chainguard-csms"
  url "file://$HOME/chainguard-app-building/greet-1.0.0.tar.gz"
  version "1.0.0"
  sha256 "$(shasum -a 256 greet-1.0.0.tar.gz | cut -d' ' -f1)"

  # What greet needs to run. This is the dependency you found with head -1
  depends_on "bash"

  def install
    # "Put greet in the bin folder." Homebrew decides where that folder is, not you
    bin.install "greet"
  end
end
EOF

# Read it back. The url line should show your real home directory and the sha256 line the real checksum
cat greet.rb
```

### Commands: Give Homebrew a place to find it (a tap)

Homebrew only installs from a **tap**, which is a folder of formulas. `brew install chainctl` used the main one. You'll make an empty local one.

```bash
# Make a local tap. It prints a lot about pull requests and CI. Ignore all of it
brew tap-new --no-git lab00/tools

# Homebrew refuses to read recipes from a tap it doesn't know. Vouch for yours. You wrote it, so it's safe
brew trust lab00/tools

# Put the recipe in the tap's Formula folder
mkdir -p "$(brew --repository lab00/tools)/Formula"
cp greet.rb "$(brew --repository lab00/tools)/Formula/greet.rb"

# This is where the recipe lives now. On an Apple Silicon Mac it's /opt/homebrew/Library/Taps/lab00/homebrew-tools/Formula/greet.rb
ls "$(brew --repository lab00/tools)/Formula"

# Ask Homebrew what greet needs, before installing anything. bash is on the list, and so is everything
# bash itself needs. Dependencies have dependencies
brew deps lab00/tools/greet
```

### Commands: Remove the hand-placed copy, then install the package
```bash
# In Way 1 you moved greet into /usr/local/bin by hand. Nothing tracks that file, so nothing can
# uninstall it except you. Remove it now so the packaged one is the only greet
sudo rm /usr/local/bin/greet

# Gone
which greet

# Install your package, exactly the way you installed chainctl in Module 3.
# (Homebrew may pause to update itself first. That's normal.)
# Watch the output: it installs the dependencies first (bash, and what bash needs), then greet
brew install lab00/tools/greet

# Homebrew put it on your $PATH for you. That's Way 1 from Extra Credit 3, done by the package manager.
# Notice it is NOT /usr/local/bin this time. Homebrew's bin folder is /opt/homebrew/bin on Apple Silicon
which greet

# And that file is only a shortcut (a symlink). The real binary is in Homebrew's "Cellar", one folder per package and version
ls -l /opt/homebrew/bin/greet

greet

# The package manager knows exactly what it installed, where, and which version.
# In the brew info output, find the Dependencies section. It says Required: bash
brew list greet
brew info greet
```

Q: One of the files `brew list greet` printed is `sbom.spdx.json`. Homebrew wrote a software bill of materials for your one-file package without being asked. Open it with `cat`. Can you find the checksum you computed earlier? Every Chainguard image ships with SBOMs like this one, and this is how scanners know what's inside without guessing.

### Commands: Uninstall, the clean way
```bash
# Ask first. Homebrew lists exactly what it would remove
brew uninstall --dry-run greet

# Do it
brew uninstall greet

# Gone again, and nothing else on your machine was touched
which greet

# Clean up the tap too
brew untap lab00/tools
```

> Note: The dry run also lists `bash` (and `ncurses`, which bash needs) under "Would autoremove". Homebrew installed those only because `greet` asked for them, nothing else uses them, so it tidies them up when `greet` goes. That's the Homebrew copy of bash, not the one macOS ships at `/bin/bash`, which stays put. If the list ever names something you installed on purpose, `brew install <name>` brings it back and marks it as wanted so it stays.

### What this means for your customers

Chainguard images are built this exact way, with different tools. melange reads a YAML recipe (the formula), builds the files, and produces an apk package with a name, a version, a checksum, and an SBOM. apko then assembles images out of those packages. When a scanner reports a CVE in an image, it's reporting on a package, and the fix is a new package version. When a customer says "the scanner missed something" or "it flagged a file I never run", the first question is the one from this section: was it installed as a package, or copied in?

### The same three pieces, everywhere

Every ecosystem you'll meet at a customer has the same shape as what you just built: a package manager, a manifest file that names the thing and lists its dependencies (think of it as the 'label' you write to go with the binary), and a package file that the manager downloads and unpacks. Only the names change. OS-level managers install things for the whole machine (or the whole container image). Language-level managers install things for one program. A manifest is not an SBOM. The manifest says what the author asked for, an SBOM is generated afterward and says what actually ended up inside, which is why scanners read SBOMs instead.

| Package manager | Level | Used with | Manifest file (list out all the libraries you need for your app) | The package file |
|---|---|---|---|---|
| `brew` (Homebrew) | OS | macOS | formula (`greet.rb`) | `.tar.gz` (a prebuilt one is a "bottle", `.bottle.tar.gz`) |
| `apk` | OS | Alpine, Wolfi, Chainguard images | melange YAML | `.apk` |
| `apt` / `dpkg` | OS | Debian, Ubuntu | `debian/control` | `.deb` |
| `dnf` / `yum` / `rpm` | OS | Fedora, RHEL, Amazon Linux | `.spec` file | `.rpm` |
| `pip` | Language | Python | `pyproject.toml` (or `requirements.txt`) | wheel (`.whl`) |
| `mvn` (Maven) | Language | Java | `pom.xml` | `.jar` |
| `gradle` | Language | Java, Kotlin, Android | `build.gradle` | `.jar` |
| `npm` | Language | JavaScript, Node | `package.json` | `.tgz` tarball |
| `dotnet` / NuGet | Language | .NET, C# | `.csproj` | `.nupkg` |
| `go` | Language | Go | `go.mod` | module zip |
| `cargo` | Language | Rust | `Cargo.toml` | `.crate` |
| `gem` / `bundler` | Language | Ruby | `Gemfile` | `.gem` |

A container image is one level up from all of these. A Dockerfile is the label, the registry is where the package lives, and `docker pull` is the install. Inside a Chainguard image you'll find the OS level done with `apk`, and whatever language level the application needs sitting on top of it.

Q: A customer's Java app runs in a Chainguard image. Which two rows of this table does the scanner have to understand to tell them what's inside?

> End of section
</details>

---

## Appendix: Key Linux Terms

- **Terminal**: Interface for typing commands
- **Shell**: Command interpreter (e.g., Bash, Zsh)
- **Prompt**: Where you type
- **Working directory**: Where you are. `pwd` prints it, `cd` changes it
- **$PATH**: The list of directories the shell searches when you type a command
- **Binary**: One file of compiled code that you run, like `chainctl`
- **Library**: Compiled code that programs call but you never run directly, like glibc
- **Package**: The box a binary or library ships in, with a name, version, and dependencies, so a package manager can install and remove it cleanly
- **Dependency**: Something that must already be on the machine for a program to run, like `bash` for `greet`. Packages list theirs so the package manager can install them first
- **Root**: Admin user and/or top-level directory
- **Service (daemon)**: Background process
- **Package manager (OS)**: `apt`, `apk`
- **Package manager (app)**: `npm`, `pip`

<details>
<summary><strong>(Open Me) Suggested Questions for Further Study</strong></summary>

Context: I am a technical client facing Chainguard rep who is new to Linux, answer the below questions with this in mind
- What's the difference between OS-level and app-level package managers?
- How does Chainguard address application dependencies vs OS dependencies?
- What does the `$PATH` variable do?
- What is a binary file and how is it different from a normal text file?
- What is the difference between a relative path and an absolute path?

</details>

---

| Next Lab: [GitHub](/labs/01_github) |
|:-----------------------------------:|
