# Git Notes

## Incoming

https://www.blossom.io/

read all these:

    remote.<name>.*

    status.submodulesummary

    submodule.*

## Node

git log --all --grep='...'
git branch --contains SHA

http://chimera.labs.oreilly.com/books/1230000000561/ch06.html#refrep

script to gmail mute unread?
- http://lyzidiamond.com/posts/github-notifications-google-script


## Git books

- [Peepcode GIT](https://github.com/pluralsight/git-internals-pdf): excellent description of git, short, dense, and technical
- [Pro GIT](http://git-scm.com/book): I skimmed it, it reads more like a more user-friendly
  form of the man pages, intermixed with a lot of practical advice about specific situations.
  Probably better as a reference or second resource after reading the Peepcode book.
  [pdf](pro-git.en.pdf), [epub](pro-git.epub), [mobi](pro-git.en.mobi).


## Git Practices

- [commit messages](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html), mandatory!
- [pull requests](http://codeinthehole.com/writing/pull-requests-and-other-good-practices-for-teams-using-github/)
- [when to rebase](http://justinhileman.info/article/changing-history/)

## Git branching models

There are no end to the ways in which git can be used, here's two git-based
work flows.

- [overview](https://www.atlassian.com/git/workflows#!workflow-forking) of svn-like,
  feature-branch, and git-flow
- [git-flow](http://nvie.com/posts/a-successful-git-branching-model/), a common 
  model for professional development, more description [here](http://datasift.github.io/gitflow/),
  with particular focus on good practices, and using github and some cli helpers to
  implement it.
- [github-flow](http://scottchacon.com/2011/08/31/github-flow.html), the 
  workflow supported by github, which is simpler, but results in lots of merge commit 
  messages, and always merges to master.
  - [cli](https://github.com/github-flow/github-flow) for gh flow... note it supports
    rebasing feature branches off of master, `git hub-feature update`.


## CLI reminders

- git grep -p/git diff -W: show surrounding function context
- switch vs restore vs checkout: https://github.blog/2019-08-16-highlights-from-git-2-23/

## Github Specifics

- Manipulating the repo purely in the
  [browser](https://github.com/blog/1557-github-flow-in-the-browser), useful for
  things like doc changes.

- [search syntax](https://help.github.com/articles/searching-issues#commenter)

- [github pages workflow](http://oli.jp/2011/github-pages-workflow/)

### pull requests are all in branches

git setup utils:
  - pr pulling: https://gist.github.com/piscisaureus/3342247

Fetch stanza in .git/config is:
    
    [remote "origin"]
        # Multiple fetch are OK
        fetch = +refs/pull/*/head:refs/remotes/origin/pr/*

### hub

- http://defunkt.io/hub/

### API

- http://developer.github.com/v3/repos/
- http://stackoverflow.com/questions/18210429/get-all-open-pull-requests-from-an-organisation-using-the-github-api-ruby-gem

## Git GUIs

- gitg
- git-cola
- qgit
- tig

## Tips and Tricks

- [name-rev](http://mislav.uniqpath.com/2010/07/git-tips/) and `branch
  --contains`

### Prompt

- currently using the one from git.git/extras/
- zsh, could try this one https://github.com/olivierverdier/zsh-git-prompt

### Merging repositories

Links:

- addon command: [git subtree](http://apenwarr.ca/log/?m=200904#30)
- subtree merges:
  - http://nuclearsquid.com/writings/subtree-merging-and-you/
  - http://stackoverflow.com/questions/13040958/merge-two-git-repositories-without-breaking-file-history/14470212#14470212
  - http://stackoverflow.com/questions/1425892/how-do-you-merge-two-git-repositories

### Gitk

Much of UI is undocumented and obscure, good info [here](http://sitaramc.github.com/1-basic-usage/gitk.html)

### Repository synchronization

    git clone --bare SRC
    git push --mirror DST

No!

    git clone --mirror SRC
    git push --all DST

If I can mirror/bare-fetch from SRC and DST, then I can push --mirror
 back to DST

### Upstream setup

Set upstream (repos that I cannot push to) so that their push URL is
my repo, 'origin':

    git remote add upstream git@github.com:joyent/node.git
    git remote set-url --push upstream git@github.com:sam-github/node.git
    # ?? git branch --set-upstream-to upstream


### Log

Use --decorate and --stats.

### Cherry-picking into a sub-tree

    cd ../libuv
    git format-patch -1 b38c9c1004993ca4f642629f5af1b7b09bbc6887
    cd ../node
    git am --directory=deps/uv < ../libuv/PATCH

### Submodules

git notes about alternative to submodules:

  http://google-opensource.blogspot.ca/2008/11/gerrit-and-repo-android-source.html


## Importing thirdparty sources into git

### Beep4j

- Use an svn.authors file, there is one [here](), and add any authors you need 
  to it for the opensource repo (git-svn will complain if unknown committers are
  present if you use an authors file).

- clone command:

    git svn --authors-file=svn.authors clone --stdlayout https://beep4j.svn.sourceforge.net/svnroot/beep4j upstream-beep4j

- Log file will show the svn commit ID, after the "@" sign:

    git-svn-id: https://beep4j.svn.sourceforge.net/svnroot/beep4j/trunk@95 d7438593-4222-0410-ba80-f9f40b83a4aa

There may be missing commit IDs for svn commits which aren't meaningful in git, 
such as adding and removing empty directories.

### Pull from both locations

git svn clone can't follow across svn move's within a repository.

You need to git svn clone two repos, first:

    git svn clone svn://svn/wt/some/location git-one

then from the new location after the repo was reorganized

    git svn clone svn://svn/wt/thirdparty/some/location

This give you two wurldtech repos and an upstream source repot, you'll now have 
to graft them together, using git graft, or cherry-picking.

## Pull from CVS

    git cvsimport -C git-beepy -k -A ~/w/git.authors -v -d:pserver:anonymous@beepy.cvs.sourceforge.net:/cvsroot/beepy beepy

## Strip things from git that shouldn't be public

    git filter-branch -f --prune-empty --tree-filter 'find . -name CVS | xargs rm -rf debian ChangeLog ChangeLog.cvs ChangeLog.svn cvs.patch' HEAD

## Stick development histories together

See <http://newartisans.com/2008/04/diving-into-git/#unique-entry-id-65>

http://gitolite.com/archived/grafting.html

## git replace

Can be used to graft histories together.

Decent description is at <http://progit.org/2010/03/17/replace.html>, though 
most of the post is actually about how to split histories apart and manipulate 
them, useful in itself.

## git mercurial interop

Install hg-git from <http://hg-git.github.com/>

Pull mercurial history:

    hg clone https://bitbucket.org/liamdevine/luasocket_ipv6_lua_51_52 luasocket-hg

Name branch:

    hg branch mercurial-tracking-branch
    hg update mercurial-tracking-branch
    hg branch

Create a ~/.hgrc file:

    [extensions]
    bookmarks =
    git =

    [ui]
    username = Sam Roberts <vieuxtech@gmail.com>

cat .hgtags, if it has tags with spaces, remove them, or remot .hgtags, and 
recommit:

    hg commit

Push to github:

    hg push git+ssh://git@github.com/sam-github/luasocket.git



Tutorial: <http://mercurial.selenic.com/wiki/GitConcepts>

- add remote to .hg/hgrc
- hg update <remotename>
- hg heads
- hg update <branchname>
- hg log
- hg push git+ssh://git@github.com/schacon/hg-git.git


http://mercurial.selenic.com/wiki/GitConcepts

    git fetch repo refs/replace/*:refs/replace/*

### Or, using hg-fast-export

Clone this: <http://repo.or.cz/w/fast-export.git>

    git clone git://repo.or.cz/fast-export.git hg-fast-export

