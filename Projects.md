### Here are the projects for the Open Source workshop at UMM, Saturday Sept 26th, 2015:

### [FreeDOS Wiki](http://www.freedos.org/wiki/) cleanup
   * Language: no specific language required. 
   * Mentor: Jim Hall
   * Description: The FreeDOS website has a bunch of Technical Notes that were originally saved from emails directly into text files. I prefer to move these into the FreeDOS Wiki where they can be more useful. The Technical Notes will need to be wiki-ized (i.e. editing, so they are short articles instead of long emails). There are 327 Technical Notes, but not all of them will make it into the FreeDOS Wiki. For each Technical Note, we'll need to read through the note, see if there's a topic about it already in the wiki - if not, we might create one based on the Technical Note. 
   * See [http://www.freedos.org/wiki/index.php/Technotes](http://www.freedos.org/wiki/index.php/Technotes)

### FreeDOS News page
   * Language: PHP
   * Mentor: Jim Hall, Alex Jarvis
   * Description: moving off the old code, and promoting the new News code as the basis of the front page news feed. This will require some refactoring of the existing News code, since it's a little kludgy. It's not very big code (it just displays a news feed, using MagpieRSS as the RSS aggregator) and should be do-able within an hour. The FreeDOS News page should display a feed of all news items from the SourceForge project news RSS, at [http://sourceforge.net/p/freedos/news/feed](http://sourceforge.net/p/freedos/news/feed). The SourceForge RSS links back to items in the SourceForge news system (no surprise there) but I prefer to have the FreeDOS News page link back to items on the FreeDOS News page. For example, rather than having a FreeDOS News item link to [http://sourceforge.net/p/freedos/news/2014/09/carbonos-based-on-freedos](http://sourceforge.net/p/freedos/news/2014/09/carbonos-based-on-freedos) it should link to something like [http://www.freedos.org/news/?item=2014/09/carbonos-based-on-freedos](http://www.freedos.org/news/?item=2014/09/carbonos-based-on-freedos)
I wrote code to munge the SourceForge RSS to do this [http://www.freedos.org/news/rss.php](http://www.freedos.org/news/rss.php) but it was a quick effort, and I never went back to completely update the FreeDOS News page to use the new code. I'm still using a kludge mix of old and new code, so FreeDOS News items aren't actually linking back to the FreeDOS News page.
   * See [http://www.freedos.org/wiki/index.php/Newsitems](http://www.freedos.org/wiki/index.php/Newsitems)

### [Senetgame](http://sourceforge.net/projects/senetgame/) (GNU GPL).
   * Language: Java (but item 4 is a possible artistic contribution; no language required)
   * Mentor: Elena Machkasova (suggested by Jim Hall), Alex Jarvis
   * Description: some known bugs/enhancements include: 

1. [Fix the build.](https://github.com/OH-UMM/OH-UMM/issues/2)

2. [Remove the dependency to switch between menu and game.](https://github.com/OH-UMM/OH-UMM/issues/3)

3. [Update the program to use completely Free audio files.](https://github.com/OH-UMM/OH-UMM/issues/4)

4. [Update images.](https://github.com/OH-UMM/OH-UMM/issues/5)

5. [Add different themes.](https://github.com/OH-UMM/OH-UMM/issues/6)

6. [Add achievements.](https://github.com/OH-UMM/OH-UMM/issues/7)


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