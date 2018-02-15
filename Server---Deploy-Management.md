So you want to update the Levelup Site... **DO NOT EDIT ON THE SERVER DIRECTLY**

## fork it and fix it -- at github

* Fork the repository into your own account
* Check it out and make the changes
* test them locally
* commit and push them to your repository.
* When you're sure you're ready, submit a pull request to level-up.

### Some useful links:

* Contributing in other ways: https://level-up.cc/community/contribute/
* The Level Up repo: https://github.com/levelupcc/level-up
* Editing Markdown: https://daringfireball.net/projects/markdown/
* Getting Started with Github: https://guides.github.com/
* https://help.github.com/articles/fork-a-repo/
* https://gist.github.com/Chaser324/ce0505fbed06b947d962
* Working with Jekyll (how the site goes from markdown text files to
pretty webpages): https://jekyllrb.com/docs/usage/
* Super basic git guidance for documentation work: https://gist.github.com/joncamfield/9249d2442c5849335c9811b8b70e0bc6

## Review and Merge

* Merge in the pull requests you want to gh-pages
* Test for basic functionality at https://levelupcc.github.io/level-up/ -
 internal links won't work most likely.

## Test and deploy -- on the linode (current -- this will change to eclips.is soon)

NOTE: dev is currently pointing to GH, but if you hack your /etc/hosts with: 
`139.162.208.87 dev.level-up.cc`
you can access the dev on linode.

* SSH in to the Level Up Linode server
* Go into /var/www/dev and pull updates: 
`cd /var/www/dev`
`git pull`
* jekyll build: this can take 5 minutes or so!!
`jekyll build`
* Test https://dev.level-up.cc ; run it through a link-checker - we should build a stronger buy easy test suite here; but http://www.deadlinkchecker.com/ is at least a decent start.
* When dev is solid, move over to /var/www/level-up, pull, build, test again, have a beer or whatever.