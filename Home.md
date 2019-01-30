## Idealized User / What I Care About

As a highly technical computer user (likely of multiple operating systems), I have config files (rc, dotfiles), helper scripts, etc that I have curated over many years that let me customize my computer environment and help me be productive and feel 'at home'. I like adding new things to my dotfiles/environment when I discover a cool new trick but I don't particularly like going out and digging through other people's files to do so (especially since this is often complicated by bad/incomplete/undocumented/os-specific files, not to mention outright dangerous) - well written dotfile 'line by line' articles are my absolute favorite resource, especially because I NEVER want someone's ENTIRE configuration wholesale and everyone has their own layout/conventions. I love my environment and want it to be very easy both to use and to share effectively.

> Face it: you’re proud of that 204-line .bashrc, and you should be! You’ve fine-tuned your prompt, carefully planned your aliases, and written some pretty time-saving functions over the years.
- Zach Holman

> Don't put any lines in your vimrc that you don't understand.
- Doug Black

[My Dotfiles as a simple, underpowered example](https://github.com/collingreen/dotfiles)


## Pain Points This Could/Should Solve

- dead simple deployment
- discover new, well-documented, maintained snippets that 'just work' for my OS
- share my tidbits in an effective, cool way without huge overhead of putting together a blog or long post
- manage my files, one snippet at a time, using my own layout & conventions
- have full history of past configurations so I can go back if I need to


## First Tasks
- are any of these other projects already good enough? a new solution should be MUCH better than the existing ones to be worth doing
- does anyone else think this is cool?


## Posts to Read/Consider/Learn From

- [A Good .vimrc - Doug Black -- The original that inspired this idea for me years ago - I want a site that feels like this the whole time that you can simply click to add/fork each snippet](https://dougblack.io/words/a-good-vimrc.html)
- [Dotfiles are Meant to be Forked - zach holman](https://zachholman.com/2010/08/dotfiles-are-meant-to-be-forked/)
- [Getting Started With Dotfiles](https://medium.com/@webprolific/getting-started-with-dotfiles-43c3602fd789)
- [Dive into dotfiles part 1](https://medium.freecodecamp.org/dive-into-dotfiles-part-1-e4eb1003cff6)
- [Dive into dotfiles part 2](https://medium.freecodecamp.org/dive-into-dotfiles-part-2-6321b4a73608)
- [Thoughtbot's intro to dotfiles](https://thoughtbot.com/upcase/videos/intro-to-dotfiles)
- [Thoughtbot's dotfiles repo](https://github.com/thoughtbot/dotfiles)


## Other Projects
- [dotfiles.org (dead?)](http://dotfiles.org)
- [Github's dotfiles repo](https://dotfiles.github.io/)
- [Awesome Dotfiles List](https://github.com/webpro/awesome-dotfiles)
- [Ellipsis - package manager for dotfiles](https://github.com/ellipsis/ellipsis)
- [Pearl - discover and package manager](https://github.com/pearl-core/pearl) and https://github.com/pearl-hub
- [DotDrop - dotfile syncing and management](https://github.com/deadc0de6/dotdrop)
- [DotBot - dropfile installation script](https://github.com/anishathalye/dotbot)
- [Chezmoi - secure dotfile syncing](https://github.com/twpayne/chezmoi)
- [Curator - dotfile installer from config](https://github.com/rxrc/curator)
- [DotGit - dotfile manager and sync](https://github.com/kobus-v-schoor/dotgit)
- [Dotty - dotfile installer from config](https://github.com/vibhavp/dotty)
- [Fresh - package manager "bundler for your dotfiles"](https://github.com/freshshell/fresh)
- [Homely - dotfile installer in python](https://homely.readthedocs.io/)
- [Homemaker - dotfile installer](https://github.com/FooSoft/homemaker)
- And many others


## Domains Being Considered

- dotfiles.pro
- dotfiles.win
- dotfiles.life
- dotfiles.studio
- myenvironment.io
- agoodrc.com

## Rough Project Layout

- frontend
  - beautifully display snippets and their descriptions and forks (and conversations?) including variants by OS
    - support embedding - like a gist but with the description + OS selection
  - discover snippets - this needs to be easy and clear -- dont underestimate getting this right!
  - search - getting this right is very important
  - add/remove snippets from your files
  - view your own files in their entirety

- backend
  - web api
  - manage git (github?) - modifications should be commits in each user's repository
  - serve git or use github/other service

- cli
  - can we get away with just git? probably not but that would be great
  - installer (npm?)
  - how to manage updates
  - get your dotfiles (apply for just the current OS), install/remove/manage as necessary, keep everything in sync

