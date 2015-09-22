### Here are the projects for the Open Source workshop at UMM, Saturday Sept 26th, 2015:

### [GNU Robots](http://www.gnu.org/software/gnurobots/)
   * Language: Scheme (back-end written in C)
   * Mentors: Jim Hall
   * Description: GNU Robots is a simulation game where you write a program for a little robot, then let him loose inside a game grid. Your robot will need to pick up as many prizes as possible, while collecting energy and avoiding baddies. The robot program in written in Scheme.
   * Project ideas:
1. **LISP or Scheme programming.** When I wrote GNU Robots, I provided only a few simple demo robot programs, and they weren't very smart. Another developer (Kyle) contributed two other demo robot programs: greedy.scm and mapper.scm. Let's write some better demo robot programs, robots that better demonstrate how to explore the space. Requires knowing Scheme, although a beginner knowledge should be sufficient.
2. **Some graphics experience, no programming.** The game graphics are implemented as separate 16x16 XPM graphic images. These were very basic images that Eric, Tom, and I quickly put together, and always meant to fix later, but never did. If you know the GIMP or Photoshop, let's create some new XPM graphics.
3. **Documentation; programming experience helpful but not required.** The Robots-HOWTO documentation is not very easy to read. I wrote it over lunch one day when I was getting ready to make a new release. Let's improve the Robots-HOWTO so it is more helpful to people who want to built GNU Robots, and those who want to write robot programs for it.

### [Atomic Tanks](http://atanks.sourceforge.net/)
   * Language: C
   * Mentors: Jim Hall
   * Description: Atomic Tanks is a tank battle game where you use a variety of odd weapons to annihilate your opponents.
   * Project ideas:
1. **Little or no programming required.** The game has some typos and misspellings in the in-game text. These should be fixed and patches submitted. (For example: when selecting "Fuel" in the in-game "shop," the description is "Allows the tank to move across level terran." — should be "terrain.")
2. **Some programming experience helpful.** I submitted some color palettes several years ago, and one (which I think of as the "clown" color scheme) is very hard on the eyes. Let's update the color palettes to use better-looking colors.
3. **Moderate programming experience necessary.** The color scheme in the game for menus and other interface elements is not great. Yellow on blue for an info box, with black on a green gradient for the in-game "shop"? Let's pick some different colors. At the same time, can we update some of the icons and buttons and spacing around menus and info boxes so things are easier to read?
4. **Advanced programming experience helpful.** The game uses a very basic in-game font. It would be nice to modify the game to use a nicer-looking font. Can we find something on Google Fonts that we can re-use here? Or some other "fun" free font that's suitable for a game?

### [Hubstats](https://github.com/emmasax1/hubstats)
   * Language: Ruby (on Rails)
   * Mentors: Emma Sax
   * Description: Hubstats is a [Ruby on Rails engine](http://guides.rubyonrails.org/engines.html) that can be used to track GitHub pull requests, comments, merges, teams, users, and repositories. It connects to GitHub via [GitHub webhooks](https://developer.github.com/webhooks/). The company [Sport Ngin](http://www.sportngin.com/) is currently maintaining and using [Hubstats](https://github.com/sportngin/hubstats) to track their development workflow.
   * To Do: When we change a user's team on GitHub, the data on Hubstats (number of pull requests, comments, developers, etc) is also changed; we want old data counts to stay the same (since the user's team isn't changed in the past, only the present and future). Only new data should reflect the user's team change. A more detailed reflection of the work to be done can be seen [here](https://github.com/emmasax1/hubstats/issues). It's okay if some of the terminology in the issues are unfamiliar, we will explain as we go!

### Looking for more projects? Not sure where to start? Here are some more resources:

[Finding A Project](https://openhatch.org/wiki/Open_Source_Comes_to_Campus/Curriculum/Finding_a_Project)

Here are some tasks well suited to newcomers:
* [Testing Setup Instructions](http://openhatch.github.io/open-source-comes-to-campus/lessons/newcomer-tasks/setup/#/) 
* [Improving Accessibility](http://openhatch.github.io/open-source-comes-to-campus/lessons/newcomer-tasks/accessibility/#/) 
* [Issue Tracker Cleaning](https://openhatch.org/w/index.php?title=Open_Source_Comes_to_Campus/Newcomer_Tasks/Issue_Tracker_Cleaning)