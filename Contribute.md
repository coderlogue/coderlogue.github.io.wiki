Welcome to the coderlogue.github.io wiki!<br/>
Coder Logue a blog for developers is built using Jekyll and every post we create is a markdown file. <br/><br/>
Here are the docs to know more about Jekyll and to install Jekyll in your Desktop/Laptop:<br/>
[Installing Jekyll in windows](http://yizeng.me/2013/05/10/setup-jekyll-on-windows/) <br/>
[Installing Jekyll in mac](http://treehouse.github.io/installation-guides/mac/jekyll-mac.html) <br/>

Installing Jekyll in Desktop/Laptop  help you to make changes in your local copy of the repository before pushing it to you remote repository.<br/>

Writing posts in Jekyll is quite simple.  (Assuming you have successfully Installed Jekyll)[optional]
You can even contribute directly from the your forked copy of Coder Logue repository in your GitHub too.<br/> <br/> We recommend to install Jekyll as you can check out the layout, alignments and other changes and to get more familiar with the Jekyll. <br/>

## Here are the Steps to contribute your post to Coder Logue:
* Fork the Repository. Then clone the repository to your Desktop/Laptop to make changes.
* To create a new post, all you need to do is create a new file in the _posts directory.
   Jekyll requires blog post files to be named according to the following format: <br/>
                          YEAR-MONTH-DAY-title.MARKUP <br/>
<br/>
ex:2015-08-12-new-post-on-webworkers.md

* The front matter must be the first thing in the file and must take the form of valid YAML set between triple-  dashed lines. Here is a basic example:<br/>
        --- <br/>
        layout: post <br/>
        title: A decade for the Web <br/>
        --- <br/>
Between these triple-dashed lines, you can set predefined variables or even create custom ones of your own 

* Front Matter is followed by the content for the posts. Checkout other posts that are published for further reference.

* Once you are done with the post. Follow these steps:

  1. Open Git Bash (Git Command Prompt) in root folder.(Easiest way to do this is go to the root folder right-click and select Git Bash)

  2. Here are the Git commands to push your post to your Repository.
  git init <br/>
  git status <br/>
  git add * <br/>
  git status <br/>
  git checkout -m "commit message" <br/>
  git remote add origin "https://github.com/username/coderlogue.github.io.git" <br/>
  git pull origin master (This is optional but recommended not to encounter the problems) <br/>
  git push origin master <br/> 
   
  3. Checkout the changes in your copy of repository in GitHub and create the pull requests with the description explaining the changes you made.

   4. That's it you are done. These are verified and then merged to the central repository.  

## Note:
 Read out all the messages after each git command to know what you are doing. Origin can be replaced by anyname. <br/>

## More References to Git, Jekyll & Markdown:
[Git Commands Explanantion](https://www.atlassian.com/git/tutorials/setting-up-a-repository) <br/>
[Trick to upload Images in Github](http://solutionoptimist.com/2013/12/28/awesome-github-tricks/) <br/>
[MarkDown Syntax Guide](http://sourceforge.net/p/jekyllc/bugs/markdown_syntax) <br/>
[Jekyll Official Documentation](https://jekyllrb.com/)






