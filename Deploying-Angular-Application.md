Continuing the last post:

I got errors while trying to get the angular application to reflect in the page we have deployed in GitHub. While analysis I came across this below article

https://medium.com/swlh/how-to-deploy-an-angular-app-to-github-pages-without-using-any-libraries-step-by-step-guide-cfe96fb0c879

But while doing the above steps and checking in the code, the build failed with the below error:

Conversion error: Jekyll::Converters::Scss encountered an error while converting 'assets/css/style.scss': No such file or directory @ dir_chdir - /github/workspace/docs

Introducing the Jekyll!!



Found this in a site:
This article does not cover deployment of Jekyll through a web server. Nevertheless, that Jekyll is also the engine behind GitHub's "pages" feature is worth mentioning; naming a GitHub project "example.github.io" is enough to have your static site generated and published at http://example.github.io/. In this case, however, you will lose the ability to customize your website with non-standard plugins.

