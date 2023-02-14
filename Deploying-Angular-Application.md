Continuing the last post:

I got errors while trying to get the angular application to reflect in the page we have deployed in GitHub. While analysis I came across this below article

https://medium.com/swlh/how-to-deploy-an-angular-app-to-github-pages-without-using-any-libraries-step-by-step-guide-cfe96fb0c879

But while doing the above steps and checking in the code, the build failed with the below error:

Conversion error: Jekyll::Converters::Scss encountered an error while converting 'assets/css/style.scss': No such file or directory @ dir_chdir - /github/workspace/docs

Introducing the Jekyll!!



Found this in a site:
This article does not cover deployment of Jekyll through a web server. Nevertheless, that Jekyll is also the engine behind GitHub's "pages" feature is worth mentioning; naming a GitHub project "example.github.io" is enough to have your static site generated and published at http://example.github.io/. In this case, however, you will lose the ability to customize your website with non-standard plugins.


**All the above was a grand waste of time. Deploying an angular application does not require Jekyll.** 

I followed all the steps listed in the below link and except for one error I will detail below that I again analysed to fix, it worked superb

https://www.makeuseof.com/angular-app-github-deploy-using-angular-cli/

Looks like we need to configure the repo to angular-cli and that should deploy our app to the GitHub pages. 

I came across this error:
 An error occurred when trying to deploy:
Failed to get remote.origin.url (task must either be run in a git repository with a configured origin remote or must be configured with the "repo" option).

Issue resolved using the comment in below link
https://github.com/tschaub/gh-pages/issues/192

The resolution:
I just had the same issue and was able to resolve it. Here's what I did:
In my terminal, when I ran git remote -v, I did not see any remote's withe the name 'origin'. So, I added one with git remote add origin <url>, with the URL of my repository on Github.
My other remote pointed to the same url, it just wasn't called 'origin'.
Then, when I ran 'npm run deploy' everything worked. I hope this helps, though it's a year after you last posting.

And thus FINALLY the app-root aka app-component.html is displayed in the github page URL

<img width="960" alt="image" src="https://user-images.githubusercontent.com/124903063/218792835-8a9b4dfa-c3fb-4b86-ac90-cdc6460c0f4d.png">


