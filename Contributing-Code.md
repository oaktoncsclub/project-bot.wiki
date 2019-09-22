## Contributing Code

You should have a basic understanding of how Git works.
I'll go over it briefly here, but there are lots of sources online that will be much better written, ablate longer.

### Git

Git is a version control system.
It's used to allow parallelized development between developers on the same project.

Git works on a fundamental system of commits. Commits are *changes* in the code.
very git repo starts with nothing, and then has base commits that adds the first files.

If you have every change since the beginning of the project,
you can figure out what the entire codebase was at every single commit.

Commits are generally ordered under branches.
The master branch, called `master`, is always the most official branch.
That is the production-ready version of the software. **It should always compile**

Here is simple branch
```
master: [ commit a ] ---> [ commit b ] ---> [ commit c ]
```
Let's actually simulate the adding of a feature. 
First, you want to make another branch off of `commit c`.
You then make a few commits as you work on the feature.
```
master : ... [ commit b ] ---> [ commit c ]
feature:                               \--> [ commit d ] -> [ commit e ]
```
Now you want to merge your changes back into master, because you think they are done.
You make a new pull request.
The maintainer of the project, ie me, can either merge it, close it, or ask you to fix some things up.

Let's say I like it any I merge it in. Now, the commit tree looks like this:
 ```
master : ...  [ commit c ]  -------------------------> [ merge commit f ]
feature:              \--> [ commit d ] -> [ commit e ]  --/\
```
Now your code is running on the actual bot! You might have to ask an admin to redeploy, but soon you'll be able to use your feature on the actual CSCS bot. That's pretty cool.

### Getting started
First, you need to install Git. 
You should probably use the CLI version of git, but there are GUI's avalible. 
Just don't use sourcetree.
Many IDE's allow you to open a project from a remote git repo and then use the IDE's tools.

This tutorial will assume you are using the CLI (command line interface)
and have basic (`ls`,`cd`,etc) knowledge of how command prompts work.

To start, clone the git repo down to your hard drive
```
~ $ git clone https://github.com/oaktoncsclub/project-bot/
~ $ cd project-bot
~/project-bot $
```
Then, make a new branch off of master to start working on
```
~/project-bot $ git checkout --branch my-branch-name
```
You can then make any changes you would like.
Every time you finish a logical step, commit.
You can commit by doing
```
~/project-bot $ git add -A .
~/project-bot $ git commit -m "this is the commit message"
```
You can always push to github to show other people what you've been working on.
To do this, run
```
~/project-bot $ git push origin my-branch-name
```
This will update github's version of your branch with your new commits.
You will not be able to push new commits to master as a general rule. Don't try

But wait, you say, what do I write? How do I test?

You can register a bot under the [discord dev portal](https://discordapp.com/developers/applications/).
DM me (arson#5069) the ID of your bot and I can add it to the testing channel.

You should put your bot token under a `key.txt` file in the main directory.
You can run the code with a good IDE like intellj,
or you can try and use eclipse,
or you can run it using the cmd command `./gradlew run` (`.\gradlew.bat run` on windows) and use any old text editor.

When sharing code, you should use hastebin, or link files in github.
**Pastebin links will be asked to be changed to something better**

As for how to write code, take a look at the [how-to-write-code](How-to-write-code) page.
That will cover how to use the bot's Command API.
### Pull Requests

You can create a new pull request by pushing your branch up and creating it under the pull requests tab on GitHub.

Only an admin (me) can merge your pull request.
I will read through your code and tell you what you can improve.
Don't take it personally, take criticism and *learn from it*.
I don't just want functional code, I want good code, and I want you to learn how to write good code.
CS A and Advanced is very different the real world.