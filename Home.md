Templ8tor is a minimalistic template processing program. It can be used for generating build files, source code or generic text file you have template for. If you want to use it efficiently, you need to understand some key concepts of it. 

## Writing templates

Templ8tor uses Apache FreeMarker(http://freemarker.incubator.apache.org/docs/dgui_template_overallstructure.html) in its core, so the templating language is exactly the same.

## Templates folder

Templ8tor fetches all templates from a templates folder. This folder is located in `~/.templ8` on unix systems. On windows, I believe it's `C:\Users\[user]\.templ8` (pls correct me if I'm wrong).

## Usage

Generic usage of templ8tor is as follows: `java -jar templ8tor-1.0.jar [template] [variable values] > [dest file]`, where:
+ `[template]` is filename of template **without `.templ` extension**
+ `[variable values]` is list of variables used in template. for example: `project=exercise01 version=0.1`
+ `[dest file]` is target file - where the processed template will be saved(templ8tor writes the template text to stdout, so you need to use `>` or equivalent of your shell to redirect it to file)

Note 1: Variable name and variable value can't contain spaces - it could potentionally break argument parsing

## Public templates repository

I'm also maintaining a repository of public templates, which you might want to check out: [tomsik68/templ8tor-templates](https://github.com/tomsik68/templ8tor-templates)