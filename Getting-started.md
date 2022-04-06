## The basic template

If you give a look at the (source code of this repo)[https://github.com/mijorus/GTK-get-started-guide], that is default template that, as of April 2022, is generated if you create a new GTK app using (Builder)[https://flathub.org/apps/details/org.gnome.Builder].

It is a simple application which is ready to be distributed as a Flatpak. 

Now, some people may not like Flatpak, or Snap, or whatever. I say: I don't want to spend the next three months debugging my app, adding rules over rules to fix the behavior of that distro or that other one. I made an [emoji picker](https://github.com/mijorus/smile) (an emoji picker guys!) and outside the flatpak, it simply wouldn't run properly (problems with the python version, dependencies, compatibility with the latest emoji fonts). Even a simple app like this would require additional work; not even considering the fact that Flathub (a store for Flatpaks) acts like a real app store and helps me distributing my app and making it more popular.


## Setting up the development environment
Builder is "official" IDE of for GNOME, which tbh is actually pretty nice. It is very well integrated with the GNOME desktop and it even has a big ▶️ button on top to quickly run and debug your project: nice!

However, I am sorry with the developers of Builder, but it is not for me.

As a good web developer, my IDE of choice is VS Code. The benefits of using Builder are, other than the giant ▶️ button, lots of dev tools for gtk, but also some useful auto-complete snippets.

On Code, there is nothing like this. The problem (apparently) is that GTK is using dynamic imports which prevents code from indexing the documentation (but I might be wrong).

There is this package which, however, injects some `stubs` and helps a little bit:

```
pip install PyGObject-stubs
```
I am not really that good with Python so I don't know if there is other way to get around this (but given the existence of the library, my guess is no)


