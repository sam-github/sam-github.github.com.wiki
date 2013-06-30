Mailing list archive:

  http://www.zsh.org/mla/


bindkey '^i' expand-or-complete-prefix

Case-insensitive:

  zstyle ':completion:*' matcher-list 'm:{a-zA-Z}={A-Za-z}'

For:
 echo t.p<TAB> -> testpage.ps

try:
  zstyle ':completion:*' matcher-list 'r:|[._-]=* r:|=*'

http://zshwiki.org/CompletionExamples

http://www.adamspiers.org/computing/zsh/

  vared PATH


setopt nobeep

setopt autocd

setopt extendedglob

typeset -U path
path=(~/bin ~/progs/bin $path)

HIST_IGNORE_DUPS
HIST_FIND_NO_DUPS
HIST_IGNORE_ALL_DUPS



From:
  http://www-106.ibm.com/developerworks/linux/library/l-z.html?dwzone=linux

ESC-?  type command, then this, it is like "which cmd"

Limit completetion by relevance:

  compctl -g '*.gz' + -g '*(-/)' gunzip gzcat
  compctl -g '*(-*)' + -g '*(-/)' strip
  compctl -g '*.ps *.eps' + -g '*(-/)' gs ghostview psnup psduplex ps2ascii
  compctl -g '*.dvi' + -g '*(-/)' xdvi dvips
  compctl -g '*.xpm *.xpm.gz' + -g '*(-/)' xpmroot sxpm pixmap xpmtoppm
  compctl -g '*.fig' + -g '*(-/)' xfig
  compctl -g '*(-/) .*(-/)' cd
  compctl -g '(^(*.o|*.class|*.jar|*.gz|*.gif|*.a|*.Z))' more less vi
  compctl -g '*.html' + -g '*(-/)' appletviewer

PROMPT=%~ %#

Could be
  "%m:%~ %# "


chpwd() {
    [[ -t 1 ]] || return
    case $TERM in
      sun-cmd) print -Pn "\e]l%~\e\\"
        ;;
      *xterm*|rxvt|(dt|k|E)term) print -Pn "\e]2;%~\a"
        ;;
    esac
  }

    *   with NO_BEEP set, that annoying beep goes away
    * with NO_LIST_BEEP, beeping is only turned off for ambiguous completions
    * with AUTO_LIST set, when the completion is ambiguous you get a list without having to type \C-D
    * with BASH_AUTO_LIST set, the list only happens the second time you hit tab on an ambiguous completion
    * with LIST_AMBIGUOUS, this is modified so that nothing is listed if there is an unambiguous prefix or suffix to be inserted --- this can be combined with BASH_AUTO_LIST, so that where both are applicable you need to hit tab three times for a listing.
    * with MENU_COMPLETE set, one completion is always inserted completely, then when you hit TAB it changes to the next, and so on until you get back to where you started
    * with AUTO_MENU, you only get the menu behaviour when you hit TAB again on the ambiguous completion.
    * Finally, although it affects all completion lists, including those explicitly requested, note also ALWAYS_LAST_PROMPT, which causes the cursor to return to the line you were editing after printing the list, provided that is short enough. 

Combinations of these are possible; for example, AUTO_LIST and AUTO_MENU together give an intuitive combination. Note that from version 3.1 LIST_AMBIGUOUS is set by default; if you use autolist, you may well want to `unsetopt listambiguous'.

