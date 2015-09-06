## Setting Up The Build Environment (for the first time!)
### On Mac OSX w/ Yosemite:
   - Follow the instructions [here](https://gorails.com/setup/osx/10.10-yosemite) to set up Homebrew, Ruby, and Rails if you don't already have these. Skip the instructions for Git and don't go past the Rails section to start setting up databases or creating a new app.
   - If you have the GitHub desktop app, go to the main repo for this project [here] (https://github.com/CatherineWong/BacklineTNT) and clone this project in your desktop.
   - Change into the backlinetnt directory (inside the main BacklineTNT folder) from the command line.  
   - Run ``bundle update`` and ``bundle install`` again: we can run this whenever we make changes to the Gemfile (which manages the imported libraries)

### Running the app:
- In the command line, from the BacklineTNT/backlinetnt directory, you can run ``rails server``, and then go to "http://localhost:3000/" and see the application page.

### JetBrains RubyMine IDE:
  - While you can use SublimeText or any other text editor, it can be nice to use a dedicated, Ruby on Rails specific IDE. [RubyMine] (https://www.jetbrains.com/ruby/download/) is free with a student account, which you can create [here] (https://www.jetbrains.com/shop/eform/students). Make sure to download the correct RubyMine version if you have Yosemite.
  - If using RubyMine: take 30 seconds to read over [these keyboard shortcuts] (https://www.jetbrains.com/ruby/help/keyboard-shortcuts-you-cannot-miss.html) and life will become infinitely faster.
